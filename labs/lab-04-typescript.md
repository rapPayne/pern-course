# Lab 4: TypeScript
**Duration:** 40 minutes

## Starting Point

`movie-api/` from Lab 3 — `data.js`, `index.js`, `pipeline.js`, `demo.js`, `test.js`, and `json-test.js`. All plain JavaScript. `package.json` has `"type": "module"`.

## Objective

`movie-api/` gains TypeScript: installed, configured, all files renamed, `Movie` and `Genre` types defined, all function signatures annotated, and `strict: true` with no remaining errors.

## Exercises

### 1. Install and configure

From inside `movie-api/`:

```
npm install --save-dev typescript @types/node
```

Add `tsconfig.json` to the root of `movie-api/`:

```json
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": false,
    "types": ["node"]
  }
}
```

`strict: false` for now — you flip it in Exercise 4.

VSCode may show a "No inputs were found" error on `tsconfig.json` at this point — that's expected. TypeScript can't find any `.ts` files yet because you haven't renamed them. It clears automatically in the next step.

### 2. Rename all files

Rename every `.js` file in `movie-api/` to `.ts`:

- `data.js` → `data.ts`
- `index.js` → `index.ts`
- `pipeline.js` → `pipeline.ts`
- `demo.js` → `demo.ts`
- `test.js` → `test.ts`
- `json-test.js` → `json-test.ts`

Update any import paths that referenced `.js` files to use `.ts` instead — e.g. `'./data.js'` becomes `'./data.ts'`.

Confirm nothing broke:

```
node pipeline.ts
```

### 3. Add type aliases

At the top of `data.ts`, before the `movies` array, add two type aliases:

1. A `Movie` type with all six fields and their types: `id`, `title`, `genre`, `year`, `rating`, `watched`.

2. A `Genre` literal union type built from the genre strings actually present in the dataset.

### 4. Annotate function signatures

Add parameter types and return types to all four functions in `data.ts`. The function bodies do not change — only the signatures.

- `filterMovies` — takes `Movie[]` and two optional params; returns `Movie[]`. Mark `genre` and `watched` as optional with `?`.
- `sortByRating` — takes `Movie[]`; returns `Movie[]`.
- `addLabel` — takes `Movie[]`; returns `Movie[]`.
- `fetchMovies` — takes nothing; returns `Promise<Movie[]>`.

Check that the editor shows no red squigglies in `data.ts` before moving on.

### 5. Enable strict mode and fix all errors

Flip `"strict"` to `true` in `tsconfig.json`. The editor re-checks immediately — no command needed.

Work through every red squiggly in every `.ts` file and fix it. The main error you will see: **`noImplicitAny`** — any unannotated parameter is now an error. Add the missing annotation.

The lab is complete when no red squigglies remain in any `.ts` file. There is no compile step and no command to run — the editor is the type checker.

## Verification

No red squigglies anywhere in `movie-api/`. The pipeline still runs and produces the same output as Lab 3:

```
node pipeline.ts
```

```
Death Blow
Sack Lunch
Prognosis Negative
Cry, Cry Again
The Other Side of Darkness
```

## A note on the remaining labs

The labs from here on are written in plain JavaScript. If you'd like to keep working in TypeScript, that's worth doing — converting each new file as you go is good practice for exactly the skills you just built. The instructions will still make sense; you'll just be writing `.ts` instead of `.js` and adding types as you go.
