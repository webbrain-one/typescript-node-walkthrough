

# TypeScript Node Walkthrough

A walkthrough project demonstrating a Node.js development setup using TypeScript, Express, Jest, and debugging tools. This repository serves as a boilerplate for building typed Node applications with hot-reloading and integrated testing.

## Features

- **TypeScript**: Full TypeScript support with ES5 targeting and source maps.
- **Express**: Lightweight HTTP server framework.
- **Jest**: Testing framework with TypeScript preprocessor.
- **Nodemon**: Auto-restart server on file changes during development.
- **VS Code Debugging**: Pre-configured launch settings for attaching the debugger.

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/Aleksion/typescript-node-walkthrough.git
cd typescript-node-walkthrough
npm install
```

## Usage

### Development Mode

Start the server with automatic restart on file changes:

```bash
npm run dev
```

The server will listen on port `8000`.

### Production / Debug Mode

Start the server with the debug inspector enabled:

```bash
npm start
```

This command runs `ts-node --inspect=5858 src/server.ts`.

### Testing

Run the test suite:

```bash
npm test
```

Run tests in watch mode:

```bash
npm run test:watch
```

## Debugging with VS Code

This repository includes a `.vscode/launch.json` configuration. To debug the application:

1. Run the server using `npm start`.
2. In VS Code, open the "Run and Debug" view.
3. Select the **"Attach to Process"** configuration.
4. Set breakpoints in your TypeScript source files.

## Project Structure

- `src/`: Contains the application source code.
  - `src/server.ts`: Entry point for the Express server.
  - `src/*.test.ts`: Test files for Jest.
- `tsconfig.json`: TypeScript compiler configuration.
- `nodemon.json`: Nodemon configuration for watching `src` and ignoring tests.
- `package.json`: Project metadata and scripts.

## Available Scripts

| Script | Description |
| :--- | :--- |
| `npm start` | Runs the server with debug inspector on port 5858. |
| `npm run dev` | Runs Nodemon for hot-reloading development workflow. |
| `npm test` | Runs Jest tests. |
| `npm run test:watch` | Runs Jest tests in watch mode. |
