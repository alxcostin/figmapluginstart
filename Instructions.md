# Using esbuild for Your Figma Plugin

This guide explains how to use `esbuild` to bundle your Figma plugin, allowing you to split your code into multiple files for better organization.

## Why Use a Bundler?

Figma plugins require a single `code.js` file and do not natively support ES modules. A bundler like `esbuild` takes your multiple TypeScript/JavaScript files and combines them into a single file that Figma can execute. `esbuild` is extremely fast and requires minimal configuration.

## Setup Instructions

### 1. Install esbuild

First, add `esbuild` to your project as a development dependency. Open your terminal and run:

```bash
npm install esbuild --save-dev
```

### 2. Update `package.json`

Next, update the `scripts` section of your `package.json` file to use `esbuild` for building and watching your code. This replaces the `tsc` command for building. We also add a `typecheck` script to continue leveraging TypeScript's static type checking.

```json
// ...
"scripts": {
  "build": "esbuild code.ts --bundle --outfile=code.js --target=es6",
  "lint": "eslint --ext .ts,.tsx --ignore-pattern node_modules .",
  "lint:fix": "eslint --ext .ts,.tsx --ignore-pattern node_modules --fix .",
  "watch": "esbuild code.ts --bundle --outfile=code.js --target=es6 --watch",
  "typecheck": "tsc --noEmit"
},
// ...
```

### 3. Update `tsconfig.json`

Finally, adjust your `tsconfig.json` to work with `esbuild`. We'll set the module system to `esnext` and tell the TypeScript compiler not to emit any files (`noEmit: true`), as `esbuild` will handle the bundling and file creation.

```json
{
  "compilerOptions": {
    "target": "es6",
    "lib": ["es6"],
    "strict": true,
    "module": "esnext",
    "moduleResolution": "node",
    "typeRoots": [
      "./node_modules/@types",
      "./node_modules/@figma"
    ],
    "noEmit": true
  }
}
```

## Splitting Your Code

With this setup, you can now split your code into multiple files.

**Example:**

Create a new file `logic.ts`:

```typescript:logic.ts
export function sayHello() {
  console.log("Hello from another file!");
}
```

Then, import it into your main `code.ts` file:

```typescript:code.ts
import { sayHello } from './logic';

// Your Figma plugin logic here
figma.showUI(__html__);

sayHello();
```

Now, when you run `npm run build`, `esbuild` will process `code.ts` and all its imported modules, and output a single `code.js` file that is ready to be used by your Figma plugin. For development, you can use `npm run watch` to automatically rebuild on any file change.
