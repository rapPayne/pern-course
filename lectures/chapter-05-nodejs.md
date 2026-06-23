# Chapter 5: Node.js

## Overview

Node is a runtime, not a framework. It takes V8 — the JavaScript engine inside Chrome — adds file system access, networking, and OS integration, and removes the browser-specific APIs (no DOM, no `window`). Everything built in Labs 2–4 ran in Node already; this lecture makes that explicit and introduces the toolchain around it: `package.json`, npm scripts, file I/O, and environment variables.

---

## Node vs Browser JavaScript

| | Browser | Node |
|---|---|---|
| Global object | `window` | `globalThis` |
| DOM | ✅ | ❌ |
| `document`, `fetch` | ✅ | ❌ (`fetch` added in Node 18+) |
| File system | ❌ | ✅ (`fs`) |
| `process` | ❌ | ✅ |

The `process` global is Node's equivalent of the browser's `window` for runtime information:

```js
process.argv       // array of command-line arguments; [0] is node, [1] is the script
process.env        // object of environment variables
process.exit(1)    // terminate with exit code
process.cwd()      // current working directory
```

---

## npm and `package.json`

`package.json` is the manifest for a Node project. Every project has one.

```json
{
  "name": "movie-api",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node app.js",
    "seed":  "node seed.ts"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "typescript": "^5.4.0",
    "@types/node": "^20.0.0"
  }
}
```

**Installing packages**

```bash
npm install express           # adds to "dependencies"
npm install --save-dev typescript   # adds to "devDependencies"
```

`dependencies` are required at runtime. `devDependencies` are only needed during development — production deployments typically skip them. TypeScript and type definitions always go in `devDependencies`.

**Running scripts**

```bash
npm run seed      # runs whatever "seed" maps to
npm run start     # same as npm start — start and test are shortcuts
npm start         # equivalent shortcut
```

`node_modules/` is never committed — it can be hundreds of megabytes and is fully reproducible from `package.json` with `npm install`. Add it to `.gitignore`.

---

## `npx`

Runs a package binary without installing it globally:

```bash
npx create-react-app movie-watchlist   # scaffolds a project without a global install
npx tsc --version                      # runs tsc from the local node_modules
```

Useful for one-off tools and scaffolding utilities. Packages run via `npx` are not added to `package.json`.

---

## `"type": "module"`

This single field in `package.json` tells Node to treat every `.js` file in the project as an ES module:

```json
{ "type": "module" }
```

Without it, Node defaults to CommonJS and `import`/`export` syntax throws a `SyntaxError`. Always set this. The alternative — using `.mjs` extensions — is more work for no benefit.

---

## Node's Native TypeScript Support

Node 23+ runs `.ts` files directly. No `tsx`, no `ts-node`, no compile step:

```bash
node seed.ts     # strips types at runtime and runs the result
node app.ts      # same
```

Type-checking is handled separately by VSCode's language server reading `tsconfig.json`. The two are independent — Node strips and runs; VSCode checks and squiggles. Neither knows about the other.

---

## File I/O with `fs.promises`

`fs.promises` provides the async file API. Both methods return Promises — always `await` them.

```ts
import { readFile, writeFile } from 'fs/promises'

// Read — 'utf-8' encoding returns a string; without it you get a Buffer
const raw = await readFile('movies.json', 'utf-8')
const movies = JSON.parse(raw)

// Write — second argument is the content string
await writeFile('movies.json', JSON.stringify(movies, null, 2))
```

The `JSON.stringify(data, null, 2)` pattern produces pretty-printed JSON — readable in the editor and in version control diffs. The `null` is the replacer (unused); `2` is the indent.

**Seed script pattern** — the shape Lab 5 uses:

```ts
import { writeFile } from 'fs/promises'
import { movies } from './data.js'

await writeFile('movies.json', JSON.stringify(movies, null, 2))
console.log(`Seeded ${movies.length} movies`)
```

---

## Environment Variables

Environment variables carry configuration that changes between environments (dev, staging, production) and secrets that must not be committed to source control.

```ts
const port = process.env.PORT          // '3001' — always a string
const dbUrl = process.env.DATABASE_URL // 'postgres://...'
```

`process.env` values are **always strings**. Coerce before use:

```ts
const port = +process.env.PORT                    // number
const debug = process.env.DEBUG === 'true'        // boolean
```

**The `.env` file** — local key-value pairs, one per line:

```
PORT=3001
DATABASE_URL=postgres://rap@localhost:5432/movies
```

Node's built-in `--env-file` flag loads it at startup — no `dotenv` package needed:

```json
{
  "scripts": {
    "start": "node --env-file=.env app.js",
    "seed":  "node --env-file=.env seed.ts"
  }
}
```

Add `.env` to `.gitignore` immediately. Credentials committed to a repository are compromised, even if later deleted — they live in git history.

```
# .gitignore
node_modules/
.env
```

---

## Gotchas

- **`fs.readFile` without `'utf-8'` returns a `Buffer`, not a string.** `JSON.parse(buffer)` throws a confusing type error. Always pass the encoding:
  ```ts
  const raw = await readFile('movies.json')          // Buffer — JSON.parse throws
  const raw = await readFile('movies.json', 'utf-8') // string — correct
  ```

- **`process.env` values are always strings.** A `.env` file containing `PORT=3001` gives you the string `'3001'`, not the number `3001`. Comparisons like `process.env.PORT === 3001` are always `false`:
  ```ts
  +process.env.PORT                   // 3001 (number)
  process.env.FLAG === 'true'         // boolean check
  ```

- **`npm install` without `--save-dev` adds to `dependencies`.** Production deploys skip `devDependencies` — putting TypeScript in `dependencies` bloats the production install unnecessarily.

---

## Quick Reference

**`package.json` scripts**
```json
{
  "scripts": {
    "start":   "node --env-file=.env app.js",
    "seed":    "node --env-file=.env seed.ts",
    "migrate": "node --env-file=.env migrate.ts"
  }
}
```
```bash
npm start          # shortcut for npm run start
npm run seed       # all others need run
```

**npm install**
```bash
npm install <pkg>             # → dependencies
npm install --save-dev <pkg>  # → devDependencies
npm install                   # install everything from package.json
```

**`fs.promises`**
```ts
import { readFile, writeFile } from 'fs/promises'

const text = await readFile('file.json', 'utf-8')    // → string
const data = JSON.parse(text)

await writeFile('file.json', JSON.stringify(data, null, 2))
```

**`process.env`**
```ts
process.env.PORT           // string | undefined
+process.env.PORT          // number
process.env.FLAG === 'true' // boolean
```

**`--env-file` in scripts**
```json
"start": "node --env-file=.env app.js"
```

---

## Coming Up

Lab 5 adds `start` and `seed` scripts to `package.json`, then implements the seed script: it imports the hardcoded movie array from `data.ts` and writes it to `movies.json` using `fs.promises.writeFile` with pretty-print formatting.
