# Component Documentation

This document provides detailed documentation for each component in the `actual-moneymoney` codebase.

## Commands

### `src/commands/import.command.ts`

**Purpose**: Orchestrates the transaction import process from MoneyMoney to Actual Budget.

**Key Responsibilities**:
- Validates MoneyMoney database is unlocked
- Iterates through configured servers and budgets
- Initializes Actual API connections
- Loads account mappings
- Executes transaction import with filtering options

**Key Methods**:
- `handleCommand(argv)`: Main command handler
  - Loads configuration
  - Validates date parameters
  - Processes each server/budget combination
  - Handles account filtering

**Command Options**:
- `--dry-run`: Preview import without actually importing
- `--account`: Filter by specific MoneyMoney account (can be specified multiple times)
- `--from`: Start date for import (YYYY-MM-DD format)
- `--to`: End date for import (YYYY-MM-DD format)
- `--budget`: Filter by specific Actual budget (not fully implemented)

**Dependencies**:
- `config.ts`: Configuration loading
- `Importer.ts`: Core import logic
- `ActualApi.ts`: Actual API wrapper
- `AccountMap.ts`: Account mapping
- `PayeeTransformer.ts`: Payee transformation
- `Logger.ts`: Logging

**Example Usage**:
```typescript
// Import last month's transactions
actual-monmon import

// Import specific date range
actual-monmon import --from=2024-01-01 --to=2024-01-31

// Import specific account only
actual-monmon import --account "My Checking Account"
```

### `src/commands/validate.command.ts`

**Purpose**: Validates the TOML configuration file.

**Key Responsibilities**:
- Checks if configuration file exists
- Creates example configuration if missing
- Validates TOML syntax
- Validates configuration against Zod schema
- Provides detailed error messages

**Key Methods**:
- `handleValidate(argv)`: Main validation handler
  - Resolves configuration file path
  - Creates example if missing
  - Parses and validates configuration
  - Reports errors with context

**Dependencies**:
- `config.ts`: Configuration schema and loading
- `Logger.ts`: Logging
- `shared.ts`: Example configuration template

**Example Usage**:
```bash
# Validate default configuration
actual-monmon validate

# Validate custom configuration
actual-monmon validate --config /path/to/config.toml
```

## Core Utilities

### `src/utils/Importer.ts`

**Purpose**: Core transaction import logic and processing.

**Key Responsibilities**:
- Fetches transactions from MoneyMoney
- Filters transactions (date range, booked status, ignore patterns)
- Converts MoneyMoney transactions to Actual format
- Handles deduplication
- Calculates and imports starting balances
- Coordinates payee transformation

**Key Methods**:
- `importTransactions(options)`: Main import method
  - `accountRefs`: Optional account filter
  - `from`: Optional start date
  - `to`: Optional end date
  - `isDryRun`: Preview mode flag

- `convertToActualTransaction(transaction)`: Converts MoneyMoney transaction format to Actual format
  - Maps date, amount, payee, notes
  - Generates `imported_id` for deduplication
  - Handles cleared status synchronization

- `getIdForMoneyMoneyTransaction(transaction)`: Generates unique ID
  - Format: `{accountUuid}-{transactionId}`

- `getStartingBalanceForAccount(account, transactions)`: Calculates starting balance
  - Used when account has no existing transactions
  - Formula: `(accountBalance - totalExpenses) * 100`

**Transaction Filtering**:
1. Date range filter (from/to dates, earliest import date)
2. Booked status filter (if `importUncheckedTransactions` is false)
3. Ignore patterns (comment, payee, purpose patterns)

**Dependencies**:
- `moneymoney` package: Transaction fetching
- `ActualApi.ts`: Transaction import and retrieval
- `AccountMap.ts`: Account resolution
- `PayeeTransformer.ts`: Payee name cleaning
- `config.ts`: Configuration access
- `Logger.ts`: Logging

**Example Transaction Conversion**:
```typescript
// MoneyMoney transaction
{
  id: "123",
  accountUuid: "abc-123",
  valueDate: new Date("2024-01-15"),
  amount: 50.99,
  name: "AMAZON.COM",
  booked: true,
  purpose: "Purchase"
}

// Converted to Actual format
{
  date: "2024-01-15",
  amount: 5099,  // cents
  imported_id: "abc-123-123",
  imported_payee: "AMAZON.COM",
  cleared: true,
  notes: "Purchase"
}
```

### `src/utils/ActualApi.ts`

**Purpose**: Wrapper around `@actual-app/api` providing a cleaner interface.

**Key Responsibilities**:
- Manages Actual server connections
- Handles budget loading and synchronization
- Provides transaction import/retrieval methods
- Manages local data directory
- Suppresses console output from Actual API

**Key Methods**:
- `init()`: Initialize Actual API connection
  - Creates data directory if needed
  - Connects to Actual server
  - Sets up authentication

- `loadBudget(budgetId)`: Load a specific budget
  - Downloads budget from server
  - Handles E2E encryption if enabled
  - Validates budget configuration exists

- `getAccounts()`: Retrieve all accounts from loaded budget

- `getTransactions(accountId)`: Retrieve transactions for an account
  - Date range: 2000-01-01 to today
  - Returns all transactions for deduplication

- `importTransactions(accountId, transactions)`: Import transactions
  - Returns result with added/updated/errors arrays
  - Handles duplicate detection internally

- `shutdown()`: Clean shutdown of API connection

- `suppressConsoleLog(callback)`: Suppresses Actual API console output
  - Redirects to Logger.actual() method
  - Restores original console.log after execution

**Data Directory**:
- Default: `~/.actually/actual-data`
- Stores budget data locally for each budget file
- Created automatically if missing

**Dependencies**:
- `@actual-app/api`: Actual Budget API client
- `node-fetch`: HTTP requests for token/auth
- `config.ts`: Server configuration
- `Logger.ts`: Logging

**Error Handling**:
- Connection failures throw errors
- Budget not found throws descriptive error
- Invalid password throws authentication error

### `src/utils/AccountMap.ts`

**Purpose**: Maps MoneyMoney accounts to Actual accounts based on configuration.

**Key Responsibilities**:
- Loads accounts from both MoneyMoney and Actual
- Resolves account references (UUID, account number, name)
- Creates bidirectional mapping
- Supports filtering by account references

**Key Methods**:
- `loadFromConfig()`: Loads and creates account mapping
  - Fetches accounts from both systems
  - Resolves each mapping entry
  - Creates Map<MonMonAccount, Account>

- `getMap(moneyMoneyAccountRefs?)`: Returns account mapping
  - If no refs provided, returns full mapping
  - If refs provided, returns filtered mapping

- `getMoneyMoneyAccountByRef(ref)`: Resolves MoneyMoney account
  - Priority: UUID → Account Number → Name
  - Returns null if not found
  - Warns on multiple matches

- `getActualAccountByRef(ref)`: Resolves Actual account
  - Priority: UUID → Name
  - Returns null if not found
  - Warns on multiple matches

- `checkMoneyMoneyAccountRef(account, ref)`: Checks if account matches reference
- `checkActualAccountRef(account, ref)`: Checks if account matches reference

**Account Resolution Priority**:

**MoneyMoney Accounts**:
1. UUID (exact match)
2. Account Number (IBAN, credit card number, etc.)
3. Name (exact match)

**Actual Accounts**:
1. UUID (exact match)
2. Name (exact match, first occurrence if duplicates)

**Dependencies**:
- `moneymoney` package: MoneyMoney account access
- `ActualApi.ts`: Actual account access
- `config.ts`: Budget configuration
- `Logger.ts`: Logging

### `src/utils/PayeeTransformer.ts`

**Purpose**: Transforms payee names to human-readable format using OpenAI.

**Key Responsibilities**:
- Validates OpenAI model availability
- Transforms payee names in batch
- Handles errors gracefully with fallback
- Caches available models

**Key Methods**:
- `transformPayees(payeeList)`: Main transformation method
  - Takes array of payee names
  - Returns mapping object: `{ [originalPayee]: transformedPayee }`
  - Returns null on error (triggers fallback)

- `getConfiguredModel()`: Validates and returns configured model
  - Caches available models list
  - Validates model exists
  - Throws error if invalid

- `generatePrompt()`: Generates OpenAI prompt
  - Uses custom prompt if provided in config
  - Otherwise uses default prompt
  - Instructs model to return JSON object

**OpenAI Integration**:
- Model: Configurable (default: `gpt-3.5-turbo`)
- Format: JSON object
- Temperature: 0 (deterministic)
- Response: `{ "originalPayee": "transformedPayee" }`

**Error Handling**:
- Invalid model: Throws error with available models list
- API errors: Returns null, triggers fallback to original names
- JSON parse errors: Returns null, triggers fallback

**Dependencies**:
- `openai` package: OpenAI API client
- `config.ts`: Payee transformation configuration
- `Logger.ts`: Logging

**Example Transformation**:
```typescript
// Input
["AMAZN S.A.R.L", "AMAZON.COM/BILLWA", "STARBUCKS STORE #1234"]

// Output
{
  "AMAZN S.A.R.L": "Amazon",
  "AMAZON.COM/BILLWA": "Amazon",
  "STARBUCKS STORE #1234": "Starbucks"
}
```

### `src/utils/config.ts`

**Purpose**: Configuration management with TOML parsing and Zod validation.

**Key Responsibilities**:
- Defines Zod schema for configuration validation
- Loads and parses TOML files
- Provides type-safe configuration objects
- Handles configuration file resolution

**Key Exports**:
- `configSchema`: Zod schema for full configuration
- `getConfig(argv)`: Loads and validates configuration
- `getConfigFile(argv)`: Resolves configuration file path
- Type exports: `Config`, `ActualServerConfig`, `ActualBudgetConfig`, `PayeeTransformationConfig`

**Schema Structure**:
```typescript
Config {
  payeeTransformation: PayeeTransformationConfig
  import: ImportConfig
  actualServers: ActualServerConfig[]
}
```

**Validation Rules**:
- Payee transformation: Requires OpenAI key if enabled
- E2E encryption: Requires password if enabled
- Earliest import date: Must be YYYY-MM-DD format
- Servers: Must have at least one server
- Budgets: Each server must have at least one budget

**Dependencies**:
- `toml` package: TOML parsing
- `zod` package: Schema validation
- `yargs`: Command arguments
- `shared.ts`: Default configuration file path

**Error Handling**:
- File not found: Throws descriptive error
- TOML syntax error: Throws error with line/column
- Validation error: Throws error with detailed Zod errors

### `src/utils/Logger.ts`

**Purpose**: Logging system with multiple verbosity levels and color coding.

**Key Responsibilities**:
- Provides multiple log levels
- Color-coded output using chalk
- Supports contextual hints
- Configurable verbosity

**Log Levels**:
- `ERROR` (0): Critical errors only
- `WARN` (1): Warnings and errors
- `INFO` (2): Informational messages (default)
- `DEBUG` (3): Detailed debugging information
- `ACTUAL` (4): Actual API internal messages

**Key Methods**:
- `error(message, hint?)`: Log error message
- `warn(message, hint?)`: Log warning message
- `info(message, hint?)`: Log info message
- `debug(message, hint?)`: Log debug message
- `actual(message, hint?)`: Log Actual API message

**Hints**:
- Can be string or array of strings
- Displayed as indented sub-items
- Useful for contextual information

**Color Coding**:
- ERROR: Red
- WARN: Yellow
- INFO: Cyan
- DEBUG: Gray
- ACTUAL: Magenta

**Dependencies**:
- `chalk` package: Terminal colors

**Example Usage**:
```typescript
logger.info("Importing transactions", [
  "Budget: my-budget-id",
  "Account: Checking",
  "Transactions: 42"
]);
```

### `src/utils/shared.ts`

**Purpose**: Shared constants and utilities.

**Exports**:
- `DATE_FORMAT`: Date format string (`'yyyy-MM-dd'`)
- `APPLICATION_DIRECTORY`: Application directory path (`~/.actually`)
- `DEFAULT_DATA_DIR`: Actual data directory (`~/.actually/actual-data`)
- `DEFAULT_CONFIG_FILE`: Default config file path (`~/.actually/config.toml`)
- `EXAMPLE_CONFIG`: Example TOML configuration template

**Dependencies**:
- `os` package: Home directory resolution
- `path` package: Path manipulation

## Types

### `src/types/actual-app__api.d.ts`

**Purpose**: TypeScript type definitions for the `@actual-app/api` module.

**Key Types**:
- `CreateTransaction`: Transaction creation payload
- `ReadTransaction`: Transaction read format
- `Account`: Account type definition
- `Category`: Category type definition
- `CategoryGroup`: Category group type definition
- `ID`: UUID string type
- `DateString`: Date string format
- `Amount`: Integer amount in cents

**Module Augmentation**:
- Extends `@actual-app/api` module declarations
- Provides type safety for API methods
- Documents API structure

**Key Interfaces**:
- `InitParams`: Actual API initialization parameters
- `ImportTransactionsOpts`: Transaction import options
- `UpdateFields<T>`: Generic update fields type

