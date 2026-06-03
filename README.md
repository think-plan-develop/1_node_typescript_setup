# Production-Level Node.js + TypeScript Setup Guide

https://think-plan-develop.github.io/1_node_typescript_setup/

A comprehensive guide for setting up a professional Node.js application with TypeScript.

---

## 1. Create Project

Initialize a new Node.js project:

```bash
mkdir node-ts-app
cd node-ts-app
npm init -y
```

---

## 2. Install Runtime Dependencies

Install production dependencies (example with Express):

```bash
npm install express
```

---

## 3. Install Development Dependencies

Install tools for TypeScript development:

```bash
npm install -D typescript ts-node nodemon @types/node @types/express
```

### Dependency Reference

```
✓ typescript     → Compiles TypeScript → JavaScript
✓ ts-node        → Runs .ts files directly (no build step needed)
✓ nodemon        → Auto-restarts server on file changes
✓ @types/node    → Type definitions for Node.js
✓ @types/express → Type definitions for Express
```

@types/node 
    Node.js
    │
    ├── fs
    ├── path
    ├── process
    ├── Buffer
    └── http

    TypeScript
    │
    └── "I don't know what these are."

    @types/node
    │
    └── "Here are the definitions for all Node.js APIs."


> **Note:** `-D` flag installs as **development dependency** (`devDependencies`). These won't be included in production builds.

---

## 4. Generate TypeScript Configuration

Generate the TypeScript configuration file:

```bash
npx tsc --init
```

This creates `tsconfig.json` in your project root.

---

## 5. Recommended Project Structure

```
node-ts-app/
│
├── src/
│   ├── app.ts                 # Main application entry
│   ├── routes/                # API route definitions
│   ├── controllers/           # Route handlers
│   ├── services/              # Business logic
│   ├── middleware/            # Custom middleware
│   └── utils/                 # Utility functions
│
├── dist/                      # Compiled JavaScript (generated)
│
├── package.json               # Project metadata & scripts
├── tsconfig.json              # TypeScript configuration
└── .env                       # Environment variables
```

---

## 6. Configure tsconfig.json

Recommended TypeScript compiler options:

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",

    "strict": true,
    "esModuleInterop": true,

    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

### Configuration Breakdown

- **`target: "ES2023"`** - Use modern JavaScript features
- **`module: "NodeNext"`** - ESM/CommonJS compatibility
- **`rootDir: "./src"`** - Source files location
- **`outDir: "./dist"`** - Compiled output location
- **`strict: true`** - Enable all strict type checks
- **`esModuleInterop: true`** - Better ES6 module compatibility

---

## 7. Create Express Server

Create your main application file at `src/app.ts`:

```typescript
import express from "express";

const app = express();

app.get("/", (_, res) => {
  res.send("Node TypeScript App");
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

---

## 8. Add NPM Scripts

Update `package.json` with development and build scripts:

```json
{
  "scripts": {
    "dev": "nodemon --exec ts-node src/app.ts",
    "build": "tsc",
    "start": "node dist/app.js"
  }
}
```

### Development Script Breakdown

```
npm run dev
    ↓
nodemon --exec ts-node src/app.ts
    ├─ nodemon
    │  ├─ Watches for file changes
    │  └─ Auto-restarts on save
    │
    └─ ts-node src/app.ts
       ├─ Compiles TypeScript to JavaScript
       └─ Executes in Node.js runtime
```

### Script Reference

| Script | Purpose |
|--------|---------|
| `npm run dev` | Start development server with auto-reload (file watching enabled) |
| `npm run build` | Compile TypeScript → JavaScript to `dist/` folder |
| `npm start` | Run production-ready compiled JavaScript |

---

## 9. Run Development Server

Start the development server with auto-reload:

```bash
npm run dev
```

The server will:
- Start on port 3000
- Auto-restart when files change
- Show any TypeScript compilation errors

---

## 10. Build for Production

Compile TypeScript to JavaScript:

```bash
npm run build
```

This generates optimized JavaScript files in the `dist/` directory.

Then run in production:

```bash
npm start
```

---

## Summary Checklist

- ✅ Project initialized with `npm init -y`
- ✅ Dependencies installed (runtime + dev)
- ✅ TypeScript configured via `tsconfig.json`
- ✅ Project structure created
- ✅ Express server implemented
- ✅ NPM scripts configured
- ✅ Development workflow ready

---

