# Chapter 4: TypeScript

## Overview

You already know what types are. This lecture is purely syntax. TypeScript adds a type layer on top of JavaScript — it is erased completely at runtime; Node never sees it. There is no compile step in this course. The editor type-checks live as you type. Get in, annotate, move on.

---

## Setup

Add TypeScript to an existing Node project:

```bash
npm install --save-dev typescript @types/node
```

Rename `.js` files to `.ts`. Add this `tsconfig.json` to the project root:

```json
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": false
  }
}
```

That is the entire config. No `outDir`, no `target`, no `build` script — nothing is compiled. The two `NodeNext` options make TypeScript's import resolution match Node's ESM rules. `strict: false` to start; you'll flip it in the lab.

---

## No Compile Step

Node 23+ runs `.ts` files directly by stripping type annotations at runtime:

```bash
node data.ts       # works — types are stripped, plain JS runs
node seed.ts       # same
```

Type-checking happens in the editor. VSCode's language server reads `tsconfig.json` and surfaces errors as red squigglies as you type — no command needed. There is no `tsc`, no `dist/` folder, and no build step anywhere in this course.

---

## Type Annotations

The colon syntax. Works on variables, parameters, and return types.

```ts
// Variables
const port: number = 3001
const title: string = 'Chunnel'
const watched: boolean = false

// Function parameters and return type
function formatTitle(title: string, year: number): string {
  return `${title} (${year})`
}

// Arrow functions
const formatTitle = (title: string, year: number): string => `${title} (${year})`

// Arrays
const movies: Movie[] = []
const ids: number[] = [1, 2, 3]

// Promises
async function fetchMovies(): Promise<Movie[]> {
  ...
}
```

TypeScript infers types from assignments — you do not need to annotate everything. Annotate function signatures; let inference handle the rest.

---

## Type Aliases

Use the `type` keyword to define named types. Not `interface` — `type` for everything in this course.

```ts
type Movie = {
  id: number
  title: string
  genre: string
  year: number
  rating: number
  watched: boolean
}

// Optional property — value may be missing entirely
type Movie = {
  id: number
  title: string
  resolution?: string   // string | undefined
}
```

Once defined, use it anywhere:

```ts
const movie: Movie = { id: 1, title: 'Chunnel', genre: 'drama', year: 1994, rating: 7.2, watched: false }
const movies: Movie[] = []

function findById(movies: Movie[], id: number): Movie {
  return movies.find(m => m.id === id)
}
```

---

## Union Types

A value that can be one of several types:

```ts
// Primitive union
type Id = number | string

// Nullable
type MaybeMovie = Movie | null
type MaybeMovie = Movie | undefined

// Literal union — the value must be exactly one of these strings
type Genre = 'drama' | 'comedy' | 'thriller' | 'action'
type Status = 'open' | 'in_progress' | 'resolved' | 'closed'
type Priority = 'low' | 'medium' | 'high' | 'critical'
```

Literal unions are more useful than plain `string` — the editor autocompletes valid values and flags typos.

---

## Strict Mode

Flip `"strict"` to `true` in `tsconfig.json`. The editor immediately highlights errors — no command needed.

Two errors you will see:

**`noImplicitAny` — unannotated parameters become errors**

```ts
// strict: false — silently typed as `any`
function filterMovies(movies, genre) { ... }

// strict: true — error: Parameter 'movies' implicitly has an 'any' type
function filterMovies(movies: Movie[], genre: string): Movie[] { ... }
```

**`strictNullChecks` — `T | undefined` is not `T`**

```ts
// strict: false — find() returns Movie
function findById(movies: Movie[], id: number): Movie {
  return movies.find(m => m.id === id)  // fine
}

// strict: true — find() returns Movie | undefined; return type must reflect reality
function findById(movies: Movie[], id: number): Movie | undefined {
  return movies.find(m => m.id === id)  // correct — it genuinely might find nothing
}
```

`Array.find()` returning `T | undefined` under strict mode is not TypeScript being pedantic — it is TypeScript being correct. The caller must handle the case where nothing was found. You will see this pattern throughout the Express and PostgreSQL labs.

---

## Gotchas

- **TypeScript uses structural typing, not nominal.** Two `type` aliases with identical shapes are interchangeable — TypeScript does not care what they are named, only what they contain. Java and C# developers expect a type mismatch and will not get one:
  ```ts
  type Movie = { id: number; title: string }
  type Book  = { id: number; title: string }

  function printTitle(item: Movie) { console.log(item.title) }

  const book: Book = { id: 1, title: 'Dune' }
  printTitle(book)  // no error — same shape
  ```

- **`tsconfig.json` must have both `"module": "NodeNext"` and `"moduleResolution": "NodeNext"`** — one without the other produces mismatched behavior between import resolution and module output.

- **Enable `strict: true` before writing more code, not after.** Turning it on mid-project surfaces errors that were silently accumulating. The lab does this in two phases deliberately — types first, then strict.

- **Type assertions silence the editor but add no runtime protection.** `value as Movie` tells TypeScript to trust you. If you are wrong, the runtime error is the same as if you had used plain JavaScript.
  ```ts
  const movie = JSON.parse(data) as Movie  // TypeScript believes you; Node does not check
  ```

---

## Quick Reference

**Annotation syntax**
```ts
const x: number = 5
function f(a: string, b: number): boolean { ... }
const f = (a: string): string => a.toUpperCase()
const items: Movie[] = []
async function load(): Promise<Movie[]> { ... }
```

**`type` alias**
```ts
type Movie = {
  id: number
  title: string
  genre: string
  year: number
  rating: number
  watched: boolean
  resolution?: string   // optional
}
```

**Union types**
```ts
type Genre    = 'drama' | 'comedy' | 'thriller'
type Nullable = Movie | null
type MaybeId  = number | string
```

**`tsconfig.json` — the only options that matter for this course**
```json
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": false
  }
}
```

**Workflow**
- `node file.ts` — runs the file; types are stripped at runtime
- Red squiggly in VSCode — type error; no command needed to find it
- No `tsc`, no `dist/`, no build step

---

## Coming Up

Lab 4 adds `Movie` and `Genre` type aliases to the movie module, annotates every function signature from Labs 2–3, then flips `strict: true` and fixes every error the editor surfaces.
