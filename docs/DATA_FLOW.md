# Data Flow Documentation

This document describes the flow of data through the `actual-moneymoney` system, from user command execution to transaction import completion.

## Import Command Flow

```mermaid
sequenceDiagram
    participant User
    participant CLI as index.ts
    participant ImportCmd as import.command.ts
    participant Config as config.ts
    participant Logger as Logger.ts
    participant MoneyMoney as moneymoney package
    participant ActualAPI as ActualApi.ts
    participant AccountMap as AccountMap.ts
    participant Importer as Importer.ts
    participant PayeeTransformer as PayeeTransformer.ts
    participant ActualServer as Actual Budget Server

    User->>CLI: actual-monmon import [options]
    CLI->>ImportCmd: Execute import command
    ImportCmd->>Config: Load configuration
    Config-->>ImportCmd: Config object
    ImportCmd->>Logger: Initialize logger
    ImportCmd->>MoneyMoney: Check database unlocked
    MoneyMoney-->>ImportCmd: Unlocked status
    
    loop For each server
        ImportCmd->>ActualAPI: Initialize API
        ActualAPI->>ActualServer: Connect to server
        ActualServer-->>ActualAPI: Connection established
        
        loop For each budget
            ImportCmd->>ActualAPI: Load budget
            ActualAPI->>ActualServer: Download budget
            ActualServer-->>ActualAPI: Budget loaded
            
            ImportCmd->>AccountMap: Load account mapping
            AccountMap->>MoneyMoney: Get MoneyMoney accounts
            MoneyMoney-->>AccountMap: Account list
            AccountMap->>ActualAPI: Get Actual accounts
            ActualAPI->>ActualServer: Fetch accounts
            ActualServer-->>ActualAPI: Account list
            AccountMap-->>ImportCmd: Account mapping
            
            ImportCmd->>Importer: Import transactions
            Importer->>MoneyMoney: Get transactions
            MoneyMoney-->>Importer: Transaction list
            Importer->>Importer: Filter transactions
            Importer->>Importer: Convert to Actual format
            Importer->>ActualAPI: Get existing transactions
            ActualAPI->>ActualServer: Fetch transactions
            ActualServer-->>ActualAPI: Transaction list
            Importer->>Importer: Deduplicate
            
            alt Payee transformation enabled
                Importer->>PayeeTransformer: Transform payees
                PayeeTransformer->>OpenAI: API call
                OpenAI-->>PayeeTransformer: Transformed payees
                PayeeTransformer-->>Importer: Payee mapping
            end
            
            Importer->>ActualAPI: Import transactions
            ActualAPI->>ActualServer: Send transactions
            ActualServer-->>ActualAPI: Import result
            ActualAPI-->>Importer: Result (added/updated/errors)
            
            ImportCmd->>ActualAPI: Shutdown
        end
    end
    
    ImportCmd-->>User: Import complete
```

## Transaction Processing Pipeline

```mermaid
flowchart TD
    Start[Start Import] --> Fetch[Fetch Transactions from MoneyMoney]
    Fetch --> DateFilter{Date Range Filter}
    DateFilter -->|Before range| Skip1[Skip Transaction]
    DateFilter -->|In range| BookedFilter{Booked Status}
    
    BookedFilter -->|Unchecked & importUncheckedTransactions=false| Skip2[Skip Transaction]
    BookedFilter -->|Booked or importUncheckedTransactions=true| IgnoreFilter{Ignore Patterns}
    
    IgnoreFilter -->|Matches pattern| Skip3[Skip Transaction]
    IgnoreFilter -->|No match| GroupByAccount[Group by Account UUID]
    
    GroupByAccount --> MapAccounts[Map to Actual Account]
    MapAccounts -->|No mapping| Skip4[Skip Account]
    MapAccounts -->|Mapping exists| Convert[Convert to Actual Format]
    
    Convert --> GetExisting[Get Existing Transactions]
    GetExisting --> Dedupe{Duplicate Check}
    
    Dedupe -->|Duplicate| Skip5[Skip Transaction]
    Dedupe -->|New| CheckEmpty{Account Empty?}
    
    CheckEmpty -->|Yes| AddStartBalance[Add Starting Balance Transaction]
    CheckEmpty -->|No| PayeeTransform{Payee Transform Enabled?}
    AddStartBalance --> PayeeTransform
    
    PayeeTransform -->|Yes| TransformPayees[Transform Payee Names via OpenAI]
    PayeeTransform -->|No| UseOriginal[Use Original Payee Names]
    TransformPayees --> Import[Import to Actual]
    UseOriginal --> Import
    
    Import --> Result[Return Result]
    Skip1 --> End
    Skip2 --> End
    Skip3 --> End
    Skip4 --> End
    Skip5 --> End
    Result --> End[End]
    
    style Start fill:#e1f5ff
    style Import fill:#c8e6c9
    style Result fill:#c8e6c9
    style End fill:#ffcdd2
```

## Account Mapping Resolution

The account mapping process resolves MoneyMoney accounts to Actual accounts using multiple strategies:

```mermaid
flowchart LR
    Config[Config Account Mapping] --> Parse[Parse Mapping Entries]
    Parse --> ForEach{For Each Entry}
    
    ForEach --> ResolveMM[Resolve MoneyMoney Account]
    ResolveMM --> CheckUUID{Match UUID?}
    CheckUUID -->|Yes| FoundMM[Found]
    CheckUUID -->|No| CheckAccountNum{Match Account Number?}
    CheckAccountNum -->|Yes| FoundMM
    CheckAccountNum -->|No| CheckName{Match Name?}
    CheckName -->|Yes| FoundMM
    CheckName -->|No| SkipMM[Skip - Not Found]
    
    FoundMM --> ResolveActual[Resolve Actual Account]
    ResolveActual --> CheckActualUUID{Match UUID?}
    CheckActualUUID -->|Yes| FoundActual[Found]
    CheckActualUUID -->|No| CheckActualName{Match Name?}
    CheckActualName -->|Yes| FoundActual
    CheckActualName -->|No| SkipActual[Skip - Not Found]
    
    FoundActual --> CreateMapping[Create Mapping Entry]
    CreateMapping --> Next{More Entries?}
    SkipMM --> Next
    SkipActual --> Next
    
    Next -->|Yes| ForEach
    Next -->|No| Complete[Mapping Complete]
    
    style Config fill:#e1f5ff
    style CreateMapping fill:#c8e6c9
    style Complete fill:#c8e6c9
    style SkipMM fill:#ffcdd2
    style SkipActual fill:#ffcdd2
```

### Account Resolution Priority

**MoneyMoney Accounts:**
1. UUID (exact match)
2. Account Number (IBAN, credit card number, etc.)
3. Name (exact match)

**Actual Accounts:**
1. UUID (exact match)
2. Name (exact match, first occurrence if duplicates)

## Payee Transformation Flow

When payee transformation is enabled, the system uses OpenAI to clean payee names:

```mermaid
sequenceDiagram
    participant Importer
    participant PayeeTransformer
    participant OpenAI
    participant Cache as Model Cache

    Importer->>PayeeTransformer: transformPayees(payeeList)
    
    alt Model not cached
        PayeeTransformer->>OpenAI: List available models
        OpenAI-->>PayeeTransformer: Model list
        PayeeTransformer->>Cache: Cache model list
    end
    
    PayeeTransformer->>PayeeTransformer: Validate configured model
    PayeeTransformer->>PayeeTransformer: Generate prompt
    
    PayeeTransformer->>OpenAI: Chat completion request
    Note over PayeeTransformer,OpenAI: Model: gpt-3.5-turbo<br/>Format: JSON<br/>Temperature: 0
    
    alt Success
        OpenAI-->>PayeeTransformer: JSON response
        PayeeTransformer->>PayeeTransformer: Parse JSON
        PayeeTransformer-->>Importer: Payee mapping object
    else Error
        OpenAI-->>PayeeTransformer: Error
        PayeeTransformer-->>Importer: null (fallback)
        Importer->>Importer: Use original payee names
    end
```

## Configuration Validation Flow

```mermaid
flowchart TD
    Start[Validate Command] --> CheckFile{Config File Exists?}
    CheckFile -->|No| CreateExample[Create Example Config]
    CreateExample --> Exit1[Exit with Path]
    
    CheckFile -->|Yes| ReadFile[Read TOML File]
    ReadFile --> ParseTOML[Parse TOML]
    
    ParseTOML -->|Syntax Error| ReportSyntax[Report Syntax Error]
    ReportSyntax --> Exit2[Exit with Error]
    
    ParseTOML -->|Success| ValidateSchema[Validate with Zod Schema]
    
    ValidateSchema -->|Invalid| ReportValidation[Report Validation Errors]
    ReportValidation --> Exit3[Exit with Error]
    
    ValidateSchema -->|Valid| Success[Configuration Valid]
    Success --> Exit4[Exit Success]
    
    style Start fill:#e1f5ff
    style Success fill:#c8e6c9
    style ReportSyntax fill:#ffcdd2
    style ReportValidation fill:#ffcdd2
```

## Error Handling Flow

The system implements multiple layers of error handling:

1. **Configuration Errors**: Caught during validation, reported with detailed messages
2. **MoneyMoney Errors**: Database lock detection, transaction fetch failures
3. **Actual API Errors**: Connection failures, budget load errors, transaction import errors
4. **OpenAI Errors**: API failures, model validation errors (with fallback)
5. **Transaction Errors**: Individual transaction import failures (non-fatal, reported)

Errors are logged at appropriate levels and the system attempts to continue processing when possible (e.g., skipping invalid transactions rather than failing the entire import).

## Deduplication Strategy

Transactions are deduplicated using the `imported_id` field, which is generated as:
```
{accountUuid}-{transactionId}
```

The deduplication process:
1. Fetches all existing transactions for the target account
2. For each new transaction, checks if `imported_id` already exists
3. Skips transactions with matching `imported_id`
4. Only imports new transactions

This ensures idempotent imports - running the import multiple times won't create duplicates.

## Starting Balance Calculation

When an Actual account has no existing transactions, the system calculates and imports a starting balance:

```typescript
startingBalance = (accountBalance - totalExpenses) * 100
```

Where:
- `accountBalance`: Current balance from MoneyMoney account
- `totalExpenses`: Sum of all booked transactions in the import range
- Multiplied by 100 to convert to cents (Actual uses integer amounts)

This ensures the account balance in Actual matches the MoneyMoney account balance after all transactions are imported.

