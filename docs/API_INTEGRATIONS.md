# API Integration Documentation

This document describes the external API integrations used by `actual-moneymoney`.

## Overview

The tool integrates with three external systems:
1. **MoneyMoney** - macOS finance application (via `moneymoney` package)
2. **Actual Budget** - Budgeting application (via `@actual-app/api`)
3. **OpenAI** - AI service for payee transformation (via `openai` package)

## MoneyMoney Integration

### Package
- **Package**: `moneymoney` (v1.2.1)
- **Type**: Node.js package providing AppleScript bridge
- **Documentation**: [npm package](https://www.npmjs.com/package/moneymoney)

### Integration Points

#### Account Access
```typescript
import { getAccounts } from 'moneymoney';

const accounts = await getAccounts();
```

**Returns**: Array of `Account` objects with:
- `uuid`: Unique account identifier
- `name`: Account name
- `accountNumber`: Account number (IBAN, credit card, etc.)
- `balance`: Account balance array

#### Transaction Access
```typescript
import { getTransactions } from 'moneymoney';

const transactions = await getTransactions({
  from: startDate,
  to: endDate
});
```

**Parameters**:
- `from`: Optional start date (Date object)
- `to`: Optional end date (Date object)

**Returns**: Array of `Transaction` objects with:
- `id`: Transaction identifier
- `accountUuid`: Account UUID
- `valueDate`: Transaction date (Date object)
- `amount`: Transaction amount (number, can be negative)
- `name`: Payee/merchant name
- `booked`: Boolean indicating if transaction is booked/cleared
- `comment`: Optional transaction comment
- `purpose`: Optional transaction purpose/description

#### Database Lock Check
```typescript
import { checkDatabaseUnlocked } from 'moneymoney';

const isUnlocked = await checkDatabaseUnlocked();
```

**Returns**: Boolean indicating if MoneyMoney database is unlocked

**Usage**: Called before import to ensure MoneyMoney is accessible

### Implementation Details

**Location**: Used in:
- `src/commands/import.command.ts`: Database lock check
- `src/utils/Importer.ts`: Transaction fetching
- `src/utils/AccountMap.ts`: Account fetching

**Error Handling**:
- Database locked: Throws error with user-friendly message
- Transaction fetch errors: Propagated to caller
- Account fetch errors: Propagated to caller

**Limitations**:
- Requires MoneyMoney to be running
- Requires MoneyMoney database to be unlocked
- macOS only (AppleScript dependency)

## Actual Budget Integration

### Package
- **Package**: `@actual-app/api` (v25.11.0)
- **Type**: Official Actual Budget API client
- **Documentation**: [Actual Budget API](https://actualbudget.org/docs/api)

### Integration Points

#### Initialization
```typescript
import actual from '@actual-app/api';

await actual.init({
  dataDir: '/path/to/data',
  serverURL: 'http://localhost:5006',
  password: 'server-password'
});
```

**Parameters**:
- `dataDir`: Local directory for budget data cache
- `serverURL`: Actual server URL
- `password`: Server password

**Behavior**:
- Creates data directory if missing
- Connects to Actual server
- Authenticates with password
- Sets up local data cache

#### Budget Loading
```typescript
await actual.downloadBudget(syncId, {
  password: 'e2e-password'  // Optional, for E2E encrypted budgets
});
```

**Parameters**:
- `syncId`: Budget sync ID (from Actual advanced settings)
- `options.password`: Optional E2E encryption password

**Behavior**:
- Downloads budget from server
- Decrypts if E2E encrypted
- Caches locally in data directory

#### Account Operations
```typescript
// Get all accounts
const accounts = await actual.getAccounts();

// Returns: Array of Account objects
// {
//   id: string,
//   name: string,
//   type: AccountType,
//   offbudget: boolean,
//   closed: boolean
// }
```

#### Transaction Operations
```typescript
// Get transactions
const transactions = await actual.getTransactions(
  accountId,
  startDate,  // 'YYYY-MM-DD'
  endDate     // 'YYYY-MM-DD'
);

// Import transactions
const result = await actual.importTransactions(
  accountId,
  transactions,  // CreateTransaction[]
  {
    defaultCleared: false
  }
);

// Returns: { added: ID[], updated: ID[], errors?: Error[] }
```

**Transaction Format**:
```typescript
interface CreateTransaction {
  date: string;              // 'YYYY-MM-DD'
  amount: number;            // Integer in cents
  imported_id: string;       // Unique identifier for deduplication
  imported_payee: string;    // Original payee name
  payee_name?: string;       // Cleaned payee name
  cleared?: boolean;        // Cleared/booked status
  notes?: string;            // Transaction notes
}
```

#### Synchronization
```typescript
await actual.internal.send('sync');
```

**Behavior**:
- Syncs local changes with server
- Ensures data consistency

#### Shutdown
```typescript
await actual.shutdown();
```

**Behavior**:
- Closes connections
- Saves local state
- Cleans up resources

### Implementation Details

**Location**: Wrapped in `src/utils/ActualApi.ts`

**Wrapper Features**:
- Suppresses console output (redirects to Logger)
- Manages initialization state
- Provides type-safe methods
- Handles errors gracefully

**Data Directory**:
- Default: `~/.actually/actual-data`
- Structure: `{dataDir}/{budgetId}/`
- Contains: Budget database files, sync state

**Error Handling**:
- Connection failures: Thrown as errors
- Authentication failures: Thrown as errors
- Budget not found: Thrown as descriptive error
- Transaction import errors: Returned in result.errors array

**Console Suppression**:
The Actual API outputs to console.log. The wrapper redirects this to `Logger.actual()`:
```typescript
private async suppressConsoleLog<T>(callback: () => T | Promise<T>) {
  const originalConsoleLog = console.log;
  console.log = (message: string) => {
    this.logger.actual(message);
  };
  try {
    return await callback();
  } finally {
    console.log = originalConsoleLog;
  }
}
```

### Authentication Flow

```mermaid
sequenceDiagram
    participant App
    participant ActualAPI as ActualApi.ts
    participant ActualServer as Actual Server

    App->>ActualAPI: init({ serverURL, password })
    ActualAPI->>ActualServer: POST /account/login
    Note over ActualAPI,ActualServer: { password: "..." }
    ActualServer-->>ActualAPI: { data: { token: "..." } }
    ActualAPI->>ActualAPI: Store token
    ActualAPI->>ActualServer: Download budget
    ActualServer-->>ActualAPI: Budget data
    ActualAPI-->>App: Initialized
```

**Token Management**:
- Token obtained via `/account/login` endpoint
- Used for authenticated requests
- Managed internally by `@actual-app/api`

## OpenAI Integration

### Package
- **Package**: `openai` (v5.10.1)
- **Type**: Official OpenAI Node.js SDK
- **Documentation**: [OpenAI Node.js SDK](https://github.com/openai/openai-node)

### Integration Points

#### Client Initialization
```typescript
import OpenAI from 'openai';

const openai = new OpenAI({
  apiKey: 'sk-...'
});
```

**Location**: `src/utils/PayeeTransformer.ts`

#### Model Validation
```typescript
const models = await openai.models.list();
const availableModels = await Array.fromAsync(models);
```

**Purpose**: Validates configured model exists
**Caching**: Model list is cached to avoid repeated API calls

#### Payee Transformation
```typescript
const response = await openai.chat.completions.create({
  model: 'gpt-3.5-turbo',
  messages: [
    { role: 'system', content: prompt },
    { role: 'user', content: payeeList.join('\n') }
  ],
  response_format: { type: 'json_object' },
  temperature: 0
});

const output = response.choices[0].message?.content;
const payeeMapping = JSON.parse(output);
```

**Parameters**:
- `model`: OpenAI model name (default: `gpt-3.5-turbo`)
- `messages`: System prompt + user payee list
- `response_format`: JSON object format
- `temperature`: 0 (deterministic output)

**Request Format**:
- System message: Transformation instructions
- User message: Newline-separated list of payee names

**Response Format**:
```json
{
  "AMAZN S.A.R.L": "Amazon",
  "AMAZON.COM/BILLWA": "Amazon",
  "STARBUCKS STORE #1234": "Starbucks"
}
```

### Implementation Details

**Location**: `src/utils/PayeeTransformer.ts`

**Error Handling**:
- Invalid model: Throws error with available models list
- API errors: Returns null, triggers fallback
- JSON parse errors: Returns null, triggers fallback
- Network errors: Returns null, triggers fallback

**Fallback Behavior**:
When transformation fails, original payee names are used:
```typescript
if (transformedPayees === null) {
  createTransactions.forEach((t) => {
    t.payee_name = t.imported_payee;
  });
}
```

**Batch Processing**:
- All payees transformed in single API call
- More efficient than individual calls
- Reduces API costs

**Model Caching**:
```typescript
private static availableModels: Array<string> | null = null;
```
- Static cache shared across instances
- Populated on first use
- Reused for subsequent validations

### Cost Considerations

**API Usage**:
- Payees transformed in batches
- Single API call per import
- Model: `gpt-3.5-turbo` (cost-effective)

**Optimization**:
- Only transforms new transactions
- Skips transformation in dry-run mode
- Caches model list to avoid extra calls

## Integration Architecture

```mermaid
graph TB
    App[Application] --> MoneyMoney[MoneyMoney<br/>AppleScript Bridge]
    App --> ActualAPI[ActualApi Wrapper]
    App --> PayeeTransformer[PayeeTransformer]
    
    ActualAPI --> ActualSDK[@actual-app/api]
    PayeeTransformer --> OpenAISDK[openai SDK]
    
    ActualSDK --> ActualServer[Actual Budget Server<br/>HTTP API]
    OpenAISDK --> OpenAIServer[OpenAI API<br/>HTTP API]
    MoneyMoney --> MoneyMoneyApp[MoneyMoney App<br/>macOS]
    
    style App fill:#e1f5ff
    style ActualAPI fill:#fff4e1
    style PayeeTransformer fill:#e8f5e9
    style MoneyMoney fill:#fce4ec
```

## Error Handling Strategy

### MoneyMoney Errors
- **Database Locked**: User-friendly error message
- **Transaction Fetch Failure**: Propagated to caller
- **Account Fetch Failure**: Propagated to caller

### Actual API Errors
- **Connection Failure**: Thrown as error, stops import
- **Authentication Failure**: Thrown as error, stops import
- **Budget Not Found**: Thrown as descriptive error
- **Transaction Import Errors**: Collected in result.errors, non-fatal

### OpenAI Errors
- **Invalid Model**: Thrown as error with available models
- **API Errors**: Returns null, falls back to original names
- **Network Errors**: Returns null, falls back to original names

## Testing Considerations

### MoneyMoney
- Requires MoneyMoney app running
- Requires database unlocked
- macOS-only testing environment

### Actual Budget
- Requires Actual server running
- Requires valid server password
- Requires budget sync ID
- Can use local server for testing

### OpenAI
- Requires valid API key
- Costs money per API call
- Can be disabled for testing
- Network connectivity required

## Security Considerations

### API Keys
- OpenAI API key stored in configuration file
- Should be kept secure (file permissions)
- Consider environment variables (requires code changes)

### Passwords
- Actual server password in configuration file
- E2E encryption password in configuration file
- Should be kept secure (file permissions)

### Network
- Actual server communication over HTTP/HTTPS
- OpenAI API over HTTPS
- MoneyMoney via local AppleScript (no network)

## Future Enhancements

Potential improvements to API integrations:

1. **Environment Variables**: Support for API keys via environment variables
2. **OAuth**: Support for OAuth authentication for Actual
3. **Rate Limiting**: Implement rate limiting for OpenAI API
4. **Retry Logic**: Add retry logic for transient API failures
5. **Caching**: Cache transformed payees to reduce API calls
6. **Batch Optimization**: Optimize batch sizes for API calls

