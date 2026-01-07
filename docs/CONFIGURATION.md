# Configuration Schema Documentation

This document provides comprehensive documentation for the TOML configuration file used by `actual-moneymoney`.

## Configuration File Location

**Default Location**: `~/.actually/config.toml`

**Custom Location**: Use `--config` option to specify a different path:
```bash
actual-monmon import --config /path/to/config.toml
```

## Configuration Schema

The configuration is validated using Zod schemas. All sections are required unless marked as optional.

### Root Configuration

```toml
[payeeTransformation]
# ... payee transformation settings

[import]
# ... import settings

[[actualServers]]
# ... server configurations (array)
```

## Payee Transformation

**Section**: `[payeeTransformation]`

**Purpose**: Configure automatic payee name cleaning using OpenAI.

**Fields**:

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | boolean | Yes | - | Enable/disable payee transformation |
| `openAiApiKey` | string | Conditional | - | OpenAI API key (required if enabled) |
| `openAiModel` | string | No | `"gpt-3.5-turbo"` | OpenAI model to use |
| `prompt` | string | No | - | Custom prompt for transformation |

**Validation Rules**:
- If `enabled = true`, `openAiApiKey` must be provided
- `openAiModel` must be a valid OpenAI model name
- `prompt` is optional; if not provided, uses default prompt

**Example**:
```toml
[payeeTransformation]
enabled = true
openAiApiKey = "sk-..."
openAiModel = "gpt-3.5-turbo"
# prompt = "Custom instructions..."  # Optional
```

**Default Prompt**:
The default prompt instructs the model to:
- Clean payee names to human-readable format
- Remove unnecessary details
- Return JSON object mapping original to cleaned names
- Use "Unknown" for unrecognized payees

## Import Settings

**Section**: `[import]`

**Purpose**: Configure import behavior and filtering.

**Fields**:

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `importUncheckedTransactions` | boolean | Yes | - | Import unbooked/pending transactions |
| `synchronizeClearedStatus` | boolean | No | `true` | Sync cleared/booked status |
| `ignorePatterns` | object | No | - | Patterns to ignore transactions |

**Ignore Patterns**:

The `ignorePatterns` object contains optional arrays:

| Field | Type | Description |
|-------|------|-------------|
| `commentPatterns` | string[] | Patterns to match in transaction comments |
| `payeePatterns` | string[] | Patterns to match in payee names |
| `purposePatterns` | string[] | Patterns to match in transaction purpose |

**Pattern Matching**:
- Patterns are case-sensitive
- Matching is done via substring inclusion (not exact match)
- If any pattern matches, the transaction is ignored

**Example**:
```toml
[import]
importUncheckedTransactions = true
synchronizeClearedStatus = true

[import.ignorePatterns]
commentPatterns = ["[actual-ignore]", "[skip]"]
payeePatterns = ["INTERNAL TRANSFER"]
purposePatterns = []
```

## Actual Servers

**Section**: `[[actualServers]]` (array)

**Purpose**: Configure Actual Budget servers and budgets.

**Fields**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `serverUrl` | string | Yes | Actual server URL (e.g., `http://localhost:5006`) |
| `serverPassword` | string | Yes | Server password for authentication |
| `budgets` | array | Yes | Budget configurations (see below) |

**Example**:
```toml
[[actualServers]]
serverUrl = "http://localhost:5006"
serverPassword = "my-password"

# Budgets configured below
[[actualServers.budgets]]
# ... budget configuration
```

## Budget Configuration

**Section**: `[[actualServers.budgets]]` (array)

**Purpose**: Configure individual budgets on a server.

**Fields**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `syncId` | string | Yes | Budget sync ID (from Actual advanced settings) |
| `earliestImportDate` | string | No | Earliest date to import (YYYY-MM-DD format) |
| `e2eEncryption` | object | Yes | End-to-end encryption settings |
| `accountMapping` | object | Yes | Account mapping configuration |

**E2E Encryption**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `enabled` | boolean | Yes | Enable/disable E2E encryption |
| `password` | string | Conditional | Encryption password (required if enabled) |

**Validation Rules**:
- If `e2eEncryption.enabled = true`, `password` must be provided
- `earliestImportDate` must be in `YYYY-MM-DD` format if provided

**Example**:
```toml
[[actualServers.budgets]]
syncId = "abc123-def456-ghi789"
earliestImportDate = "2024-01-01"  # Optional

[actualServers.budgets.e2eEncryption]
enabled = false
password = ""  # Required if enabled = true

[actualServers.budgets.accountMapping]
# Account mappings (see below)
```

## Account Mapping

**Section**: `[actualServers.budgets.accountMapping]`

**Purpose**: Map MoneyMoney accounts to Actual accounts.

**Format**: Key-value pairs where:
- **Key**: MoneyMoney account identifier (UUID, account number, or name)
- **Value**: Actual account identifier (UUID or name)

**Account Resolution Priority**:

**MoneyMoney Accounts** (checked in order):
1. UUID (exact match)
2. Account Number (IBAN, credit card number, etc.)
3. Name (exact match)

**Actual Accounts** (checked in order):
1. UUID (exact match)
2. Name (exact match, first occurrence if duplicates)

**Example**:
```toml
[actualServers.budgets.accountMapping]
# Using account names
"My Checking Account" = "Checking"
"My Savings Account" = "Savings"

# Using account numbers (IBAN)
"DE89370400440532013000" = "Checking"

# Using UUIDs
"550e8400-e29b-41d4-a716-446655440000" = "a1b2c3d4-e5f6-..."
```

**Notes**:
- Invalid mappings are silently skipped
- If multiple accounts match a name, the first one is used
- Accounts not in the mapping are ignored during import

## Complete Example Configuration

```toml
# Payee transformation
[payeeTransformation]
enabled = false
openAiApiKey = "<openAiKey>"  # Required if enabled = true
openAiModel = "gpt-3.5-turbo"  # Optional, defaults to gpt-3.5-turbo
# prompt = "<custom prompt>"  # Optional, overrides default prompt

# Import settings
[import]
importUncheckedTransactions = true
synchronizeClearedStatus = true

# Optional: Ignore patterns
# [import.ignorePatterns]
# commentPatterns = ["[actual-ignore]"]
# payeePatterns = []
# purposePatterns = []

# Actual servers (can have multiple)
[[actualServers]]
serverUrl = "http://localhost:5006"
serverPassword = "<password>"

# Budgets for the server (can have multiple)
[[actualServers.budgets]]
syncId = "<syncId>"  # Get from Actual advanced settings
# earliestImportDate = "2024-01-01"  # Optional, YYYY-MM-DD format

# E2E encryption for the budget
[actualServers.budgets.e2eEncryption]
enabled = false
password = ""  # Required if enabled = true

# Account mapping for the budget
[actualServers.budgets.accountMapping]
# Key: MoneyMoney account (UUID, account number, or name)
# Value: Actual account (UUID or name)
"<monMonAcc>" = "<actualAcc>"
```

## Configuration Validation

The configuration is validated using the `validate` command:

```bash
# Validate default configuration
actual-monmon validate

# Validate custom configuration
actual-monmon validate --config /path/to/config.toml
```

**Validation Checks**:
1. File existence
2. TOML syntax validity
3. Schema validation (Zod)
4. Cross-field validation (e.g., OpenAI key required if enabled)

**Error Reporting**:
- TOML syntax errors include line and column numbers
- Schema validation errors include field paths and messages
- Example configuration is created if file doesn't exist

## Configuration Best Practices

1. **Security**:
   - Store configuration file with appropriate permissions
   - Consider using environment variables for sensitive values (requires code changes)
   - Don't commit configuration files to version control

2. **Account Mapping**:
   - Use account names for readability
   - Use UUIDs for reliability (names can change)
   - Use account numbers (IBAN) for international accounts

3. **Payee Transformation**:
   - Start with `enabled = false` to test imports
   - Enable after verifying basic import works
   - Monitor OpenAI API usage and costs

4. **Ignore Patterns**:
   - Use comment patterns for manual exclusions: `[actual-ignore]`
   - Use payee patterns for recurring transactions to skip
   - Test patterns carefully (case-sensitive substring matching)

5. **Earliest Import Date**:
   - Set when starting with existing budgets
   - Prevents importing old duplicate transactions
   - Can be removed after initial import

6. **Multiple Servers/Budgets**:
   - Use separate server entries for different environments
   - Use separate budget entries for different budget files
   - Each budget can have its own account mappings

## Troubleshooting

**Configuration Not Found**:
- Run `actual-monmon validate` to create example configuration
- Check file path: `~/.actually/config.toml`
- Use `--config` option to specify custom path

**Validation Errors**:
- Check TOML syntax (commas, brackets, quotes)
- Verify all required fields are present
- Check field types match expected types
- Review error messages for specific field issues

**Account Mapping Issues**:
- Verify account names match exactly (case-sensitive)
- Check account UUIDs are correct
- Ensure accounts exist in both systems
- Review logs for mapping resolution details

**Payee Transformation Errors**:
- Verify OpenAI API key is valid
- Check model name is available
- Review API usage limits
- Check network connectivity

