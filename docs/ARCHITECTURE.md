# Architecture Overview

## System Architecture

`actual-moneymoney` is a TypeScript-based CLI tool that synchronizes financial transactions from MoneyMoney (a macOS finance application) to Actual Budget. The tool follows a modular architecture with clear separation of concerns.

```mermaid
graph TB
    CLI[index.ts<br/>CLI Entry Point] -->|yargs| Commands[Commands Module]
    Commands -->|import| ImportCmd[import.command.ts]
    Commands -->|validate| ValidateCmd[validate.command.ts]
    
    ImportCmd --> Config[config.ts<br/>Configuration Loader]
    ImportCmd --> Importer[Importer.ts<br/>Core Import Logic]
    ImportCmd --> ActualAPI[ActualApi.ts<br/>Actual API Wrapper]
    ImportCmd --> AccountMap[AccountMap.ts<br/>Account Mapping]
    ImportCmd --> PayeeTransformer[PayeeTransformer.ts<br/>Payee Cleaning]
    ImportCmd --> Logger[Logger.ts<br/>Logging]
    
    ValidateCmd --> Config
    
    Importer --> ActualAPI
    Importer --> AccountMap
    Importer --> PayeeTransformer
    Importer --> Logger
    
    AccountMap --> ActualAPI
    AccountMap --> MoneyMoney[moneymoney package]
    
    ActualAPI --> ActualServer[Actual Budget Server<br/>@actual-app/api]
    PayeeTransformer --> OpenAI[OpenAI API]
    Importer --> MoneyMoney
    
    Config --> TOML[TOML Config File]
    
    style CLI fill:#e1f5ff
    style Commands fill:#fff4e1
    style Importer fill:#e8f5e9
    style ActualAPI fill:#fce4ec
    style Config fill:#f3e5f5
```

## Technology Stack

- **Runtime**: Node.js (>=16)
- **Language**: TypeScript 5.9.3
- **Module System**: ES Modules (ESM)
- **CLI Framework**: yargs 18.0.0
- **Configuration**: TOML format with Zod validation
- **External APIs**:
  - `@actual-app/api` (v25.11.0) - Actual Budget API client
  - `moneymoney` (v1.2.1) - MoneyMoney integration
  - `openai` (v5.10.1) - OpenAI API for payee transformation
- **Utilities**:
  - `date-fns` (v4.1.0) - Date manipulation
  - `chalk` (v5.6.2) - Terminal colors
  - `zod` (v3.23.8) - Schema validation

## Component Overview

### Entry Point (`src/index.ts`)

The entry point initializes the CLI using `yargs` and sets up:
- Global options (`--config`, `--logLevel`)
- Command registration (`import`, `validate`)
- Error handling
- Application directory creation (`~/.actually`)

### Commands (`src/commands/`)

#### `import.command.ts`
Orchestrates the import process:
- Validates MoneyMoney database is unlocked
- Iterates through configured servers and budgets
- Initializes Actual API connections
- Loads account mappings
- Executes transaction import

#### `validate.command.ts`
Validates configuration files:
- Checks TOML syntax
- Validates against Zod schema
- Creates example config if missing
- Provides detailed error messages

### Core Utilities (`src/utils/`)

#### `Importer.ts`
Core import logic:
- Fetches transactions from MoneyMoney
- Filters transactions (date range, ignore patterns, booked status)
- Converts MoneyMoney transactions to Actual format
- Handles deduplication
- Manages starting balance calculation
- Coordinates payee transformation

#### `ActualApi.ts`
Wrapper around `@actual-app/api`:
- Manages Actual server connections
- Handles budget loading and synchronization
- Provides transaction import/retrieval methods
- Manages data directory
- Suppresses console output from Actual API

#### `AccountMap.ts`
Account mapping resolution:
- Loads accounts from both MoneyMoney and Actual
- Resolves account references (UUID, account number, name)
- Creates bidirectional mapping
- Supports filtering by account references

#### `PayeeTransformer.ts`
OpenAI-powered payee name cleaning:
- Transforms payee names to human-readable format
- Validates OpenAI model availability
- Handles batch transformation
- Falls back gracefully on errors

#### `config.ts`
Configuration management:
- Defines Zod schema for validation
- Loads and parses TOML files
- Provides type-safe configuration objects
- Handles configuration file resolution

#### `Logger.ts`
Logging system:
- Multiple log levels (ERROR, WARN, INFO, DEBUG, ACTUAL)
- Color-coded output using chalk
- Supports hints/context messages
- Configurable verbosity

#### `shared.ts`
Shared constants and utilities:
- Date format definitions
- Application directory paths
- Default configuration template
- Common constants

### Types (`src/types/`)

#### `actual-app__api.d.ts`
TypeScript definitions for the Actual API:
- Extends `@actual-app/api` module
- Defines transaction, account, category types
- Provides type safety for API interactions

## Configuration System

The tool uses TOML configuration files stored in `~/.actually/config.toml` by default. The configuration schema is validated using Zod, ensuring type safety and runtime validation.

Key configuration sections:
- `payeeTransformation`: OpenAI integration settings
- `import`: Import behavior settings
- `actualServers`: Server and budget configurations
- `accountMapping`: MoneyMoney to Actual account mappings

See [CONFIGURATION.md](./CONFIGURATION.md) for detailed schema documentation.

## Data Flow

1. **CLI Parsing**: User invokes command with arguments
2. **Configuration Loading**: TOML file is loaded and validated
3. **Initialization**: Actual API connections are established
4. **Account Mapping**: Accounts are loaded and mapped
5. **Transaction Fetching**: Transactions are retrieved from MoneyMoney
6. **Transaction Processing**: Transactions are filtered, transformed, and deduplicated
7. **Payee Transformation**: Payee names are cleaned (if enabled)
8. **Import**: Transactions are imported to Actual Budget

See [DATA_FLOW.md](./DATA_FLOW.md) for detailed flow documentation.

## Error Handling

The tool implements comprehensive error handling:
- Configuration validation errors with detailed messages
- MoneyMoney database lock detection
- Actual API connection failures
- OpenAI API errors (with fallback)
- Transaction import errors (reported but non-fatal)

## Logging

The logging system provides multiple verbosity levels:
- **ERROR** (0): Critical errors only
- **WARN** (1): Warnings and errors
- **INFO** (2): Informational messages (default)
- **DEBUG** (3): Detailed debugging information
- **ACTUAL** (4): Actual API internal messages

Logs are color-coded and can include contextual hints for better debugging.

