# Lab 5: Node.js
**Duration:** 45 minutes

## Starting Point

`movie-api/` from Lab 4 — `package.json` with `"type": "module"` and TypeScript installed, `tsconfig.json`, and `data.ts` with the fully typed movie array and utility functions. No server file exists yet.

## Objective

`package.json` gets a `start` script. `movies.json` is created by hand from the data in `data.ts` — the file the Express server reads from in Lab 6. A `verify.ts` script confirms it can be read back correctly using `fs.promises`.

## Exercises

### 1. Add the start script

Open `package.json` and replace the default `scripts` object:

```json
"scripts": {
  "start": "node app.js"
}
```

`app.js` does not exist yet — you build it in Lab 6. Adding the script now means `npm start` is the right command from day one. `start` is one of npm's built-in shortcuts: `npm start` works without `run`.

### 2. Create movies.json

Create `movies.json` in `movie-api/`. Open `data.ts`, copy the movies array, paste it into `movies.json`, and reformat it as valid JSON:

- Remove the `export const movies =` wrapper and trailing semicolon
- Wrap every property name in double quotes: `title:` → `"title":`
- Remove trailing commas — JSON does not allow them after the last item in an array or object
- String values stay double-quoted; numbers and booleans are unchanged

Your editor underlines JSON syntax errors as you type — fix any that appear before moving on.

### 3. Write a verification script

Create `verify.ts` in `movie-api/`. Import `readFile` from `'fs/promises'`, read `movies.json` as a UTF-8 string, parse it, and log the record count.

`fs/promises` is part of Node — no installation needed:

```ts
import { readFile } from 'fs/promises'
```

Pass `'utf-8'` as the second argument to `readFile`. Without it you get a `Buffer` instead of a string, and `JSON.parse` throws a confusing type error.

Run it directly — no npm script needed:

```
node verify.ts
```

## Verification

```
node verify.ts
```

```
10 movies
```

## Challenge

Extend `verify.ts` to do what an Express controller will do in Lab 6: after logging the count, import `filterMovies` and `sortByRating` from `'./index.js'`, filter the parsed array to unwatched movies only, sort by rating descending, and log each title and rating.

Expected output after the count line:

```
Unwatched, by rating:
  Death Blow — 8.7
  Sack Lunch — 8.4
  Prognosis Negative — 6.9
  Cry, Cry Again — 6.3
  The Other Side of Darkness — 4.2
```
