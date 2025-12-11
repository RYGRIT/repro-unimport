# Minimal Reproduction for `eslint-plugin-unimport` Bug

This repository demonstrates a bug in `eslint-plugin-unimport` where the `unimport/auto-insert` rule incorrectly inserts an import for a symbol that is already defined and exported in the same file on Windows.

## Issue Description

On Windows, `unimport/auto-insert` fails to recognize that a symbol is already defined in the current file if the file path casing or separators differ slightly from what `unimport` expects. This leads to duplicate identifier errors.

## Steps to Reproduce

1. Install dependencies:

    ```bash
    pnpm install
    ```

2. Run the reproduction script:

    ```bash
    pnpm repro
    ```

    This script runs `eslint . --fix`.

## Expected Behavior

ESLint should not insert an import for `MySymbol` because it is already defined in `src/index.ts`.

## Actual Behavior

ESLint inserts `import { MySymbol } from './index'` at the top of `src/index.ts`, causing a parsing error:

```text
error  Parsing error: Identifier 'MySymbol' has already been declared
```
