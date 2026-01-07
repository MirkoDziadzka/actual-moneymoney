# Development Guide

This guide provides information for developers who want to contribute to or modify `actual-moneymoney`.

## Project Structure

```
actual-moneymoney/
├── src/
│   ├── commands/          # CLI commands
│   │   ├── import.command.ts
│   │   └── validate.command.ts
│   ├── types/             # TypeScript type definitions
│   │   └── actual-app__api.d.ts
│   ├── utils/             # Core utilities
│   │   ├── AccountMap.ts
│   │   ├── ActualApi.ts
│   │   ├── config.ts
│   │   ├── Importer.ts
│   │   ├── Logger.ts
│   │   ├── PayeeTransformer.ts
│   │   └── shared.ts
│   └── index.ts           # Entry point
├── assets/                # Assets (images, etc.)
├── docs/                  # Documentation
├── dist/                  # Compiled JavaScript (generated)
├── package.json
├── tsconfig.json
├── eslint.config.mjs
└── commitlint.config.js
```

## Prerequisites

- **Node.js**: >= 16
- **npm**: Latest version
- **TypeScript**: 5.9.3 (installed as dev dependency)
- **macOS**: Required for MoneyMoney integration (AppleScript)

## Setup

### 1. Clone Repository
```bash
git clone <repository-url>
cd actual-moneymoney
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Build Project
```bash
npm run build
```

This compiles TypeScript to JavaScript in the `dist/` directory.

### 4. Link for Local Development
```bash
npm link
```

This makes `actual-monmon` available globally for testing.

## Build Process

### TypeScript Compilation
```bash
npm run build
```

**Configuration**: `tsconfig.json`
- Target: ES2016
- Module: node16 (ESM)
- Output: `dist/`
- Strict mode enabled

### Development Workflow
1. Make changes to TypeScript files in `src/`
2. Run `npm run build` to compile
3. Test with `actual-monmon` command
4. Or use `npm start` to run compiled code

### Watch Mode (Manual)
For automatic rebuilding, you can use `tsc --watch`:
```bash
npx tsc --watch
```

## Code Style

### Linting
```bash
npm run lint:eslint
```

**Configuration**: `eslint.config.mjs`
- Uses ESLint 9
- TypeScript ESLint plugin
- Node.js globals

### Formatting
```bash
npm run lint:prettier
```

**Configuration**: Prettier (implicit)
- Check-only mode in lint script
- Format with: `npx prettier --write 'src/**/*.ts'`

### TypeScript
- **Strict mode**: Enabled
- **Module system**: ES Modules (ESM)
- **File extensions**: Use `.js` in imports (TypeScript requirement for ESM)

### Code Style Guidelines
1. **Imports**: Use ES module syntax (`import`/`export`)
2. **File extensions**: Use `.js` in import paths (even for `.ts` files)
3. **Types**: Use TypeScript types, avoid `any`
4. **Error handling**: Use try/catch, provide descriptive errors
5. **Logging**: Use Logger class, appropriate log levels
6. **Async/await**: Prefer over promises
7. **Naming**: camelCase for variables/functions, PascalCase for classes

## Testing

### Manual Testing
The project doesn't currently have automated tests. Testing is done manually:

1. **Configuration Validation**:
   ```bash
   npm run build
   actual-monmon validate
   ```

2. **Import Testing**:
   ```bash
   actual-monmon import --dry-run
   ```

3. **Specific Account Testing**:
   ```bash
   actual-monmon import --account "Account Name" --dry-run
   ```

### Test Environment Setup
1. Install MoneyMoney (macOS)
2. Set up Actual Budget server (local or remote)
3. Create test configuration file
4. Ensure MoneyMoney database is unlocked
5. Run import commands

## Adding New Features

### 1. Adding a New Command

Create a new file in `src/commands/`:

```typescript
// src/commands/mycommand.command.ts
import { ArgumentsCamelCase, CommandModule } from 'yargs';
import Logger from '../utils/Logger.js';

const handleCommand = async (argv: ArgumentsCamelCase) => {
  const logger = new Logger();
  // Command logic here
};

export default {
  command: 'mycommand',
  describe: 'Description of my command',
  builder: (yargs) => {
    return yargs
      .option('myoption', {
        type: 'string',
        describe: 'My option description'
      });
  },
  handler: handleCommand,
} as CommandModule;
```

Register in `src/index.ts`:
```typescript
import myCommand from './commands/mycommand.command.js';

// In yargs setup:
.command(myCommand)
```

### 2. Adding Configuration Options

1. **Update Schema** (`src/utils/config.ts`):
   ```typescript
   const myConfigSchema = z.object({
     myField: z.string(),
   });

   export const configSchema = z.object({
     // ... existing fields
     myConfig: myConfigSchema.optional(),
   });
   ```

2. **Update Type**:
   ```typescript
   export type MyConfig = z.infer<typeof myConfigSchema>;
   ```

3. **Use in Code**:
   ```typescript
   const config = await getConfig(argv);
   const myValue = config.myConfig?.myField;
   ```

### 3. Adding a New Utility

Create a new file in `src/utils/`:

```typescript
// src/utils/MyUtility.ts
import Logger from './Logger.js';

class MyUtility {
  constructor(
    private logger: Logger
  ) {}

  public async doSomething() {
    this.logger.info('Doing something...');
    // Implementation
  }
}

export default MyUtility;
```

### 4. Extending Existing Functionality

**Example: Adding a new filter to Importer**

1. **Update Configuration Schema**:
   ```typescript
   // In config.ts
   import: z.object({
     // ... existing fields
     myNewFilter: z.boolean().default(false),
   })
   ```

2. **Update Importer Logic**:
   ```typescript
   // In Importer.ts
   if (this.config.import.myNewFilter) {
     monMonTransactions = monMonTransactions.filter(/* filter logic */);
   }
   ```

## Common Patterns

### Error Handling
```typescript
try {
  await someOperation();
} catch (error) {
  if (error instanceof Error) {
    this.logger.error(`Operation failed: ${error.message}`);
    throw error;
  }
}
```

### Logging
```typescript
this.logger.debug('Debug message', [
  'Context line 1',
  'Context line 2'
]);

this.logger.info('Info message');
this.logger.warn('Warning message');
this.logger.error('Error message');
```

### Async Operations
```typescript
const result = await this.someAsyncOperation();
if (!result) {
  this.logger.warn('Operation returned no result');
  return;
}
```

### Configuration Access
```typescript
const config = await getConfig(argv);
const value = config.someSection.someField;
```

## Debugging

### Enable Debug Logging
```bash
actual-monmon import --logLevel=3
```

Log levels:
- `0`: ERROR only
- `1`: WARN and ERROR
- `2`: INFO, WARN, ERROR (default)
- `3`: DEBUG, INFO, WARN, ERROR
- `4`: All messages including Actual API

### Debugging Tips
1. **Use dry-run mode**: Test without importing
   ```bash
   actual-monmon import --dry-run --logLevel=3
   ```

2. **Check configuration**: Validate config first
   ```bash
   actual-monmon validate --logLevel=3
   ```

3. **Test specific accounts**: Narrow scope for debugging
   ```bash
   actual-monmon import --account "Account Name" --logLevel=3
   ```

4. **Check logs**: Review log output for detailed information

## Commit Guidelines

The project uses commitlint for commit message validation.

**Configuration**: `commitlint.config.js`
- Uses conventional commits format
- Format: `<type>(<scope>): <subject>`

**Examples**:
```
feat(importer): add new transaction filter
fix(config): correct validation error message
docs(readme): update installation instructions
refactor(api): simplify error handling
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `refactor`: Code refactoring
- `test`: Tests
- `chore`: Maintenance

## Release Process

The project uses semantic-release for automated releases.

**Configuration**: `package.json` (semantic-release)
- Automated version bumping
- Automated changelog generation
- Automated npm publishing (if configured)

**Trigger**: Pushes to main branch with conventional commits

## Dependencies

### Production Dependencies
- `@actual-app/api`: Actual Budget API client
- `chalk`: Terminal colors
- `date-fns`: Date manipulation
- `moneymoney`: MoneyMoney integration
- `node-fetch`: HTTP client
- `openai`: OpenAI API client
- `toml`: TOML parser
- `yargs`: CLI framework
- `zod`: Schema validation

### Development Dependencies
- `@commitlint/cli`: Commit message linting
- `@commitlint/config-conventional`: Conventional commits
- `@eslint/js`: ESLint core
- `@types/yargs`: TypeScript types for yargs
- `eslint`: Linting
- `globals`: ESLint globals
- `prettier`: Code formatting
- `semantic-release`: Automated releases
- `ts-node`: TypeScript execution
- `typescript`: TypeScript compiler
- `typescript-eslint`: TypeScript ESLint plugin

## Troubleshooting

### Build Issues
- **Type errors**: Check TypeScript configuration
- **Module errors**: Ensure `.js` extensions in imports
- **Import errors**: Verify ES module syntax

### Runtime Issues
- **MoneyMoney errors**: Ensure app is running and unlocked
- **Actual API errors**: Check server URL and password
- **OpenAI errors**: Verify API key and model name

### Development Issues
- **Linting errors**: Run `npm run lint:eslint` to see issues
- **Formatting issues**: Run Prettier to format code
- **Type errors**: Check TypeScript compilation output

## Contributing

1. **Fork the repository**
2. **Create a feature branch**
3. **Make changes**
4. **Test thoroughly**
5. **Follow code style guidelines**
6. **Write clear commit messages**
7. **Submit a pull request**

## Resources

- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [yargs Documentation](https://yargs.js.org/)
- [Zod Documentation](https://zod.dev/)
- [Actual Budget API](https://actualbudget.org/docs/api)
- [OpenAI Node.js SDK](https://github.com/openai/openai-node)

