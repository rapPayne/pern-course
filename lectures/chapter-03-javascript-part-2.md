# Chapter 3: JavaScript, Part 2

## Overview

This lecture covers the two things that trip up developers from synchronous languages the longest: the module system and async programming. ES modules are straightforward syntax. The async model requires a mental shift — `async`/`await` looks like synchronous code but it isn't. The goal is for `await` to feel like syntax, not magic. Take questions here. This is the right place to slow down.

---

## ES Modules

Every file in this course is an ES module. Use `export` to expose things, `import` to consume them.

**Named exports and imports**

```js
// movies/data.js — export at declaration
export const movies = [...]

export function filterMovies(movies, genre) { ... }
export function sortByRating(movies) { ... }
```

```js
// main.js — named import
import { movies, filterMovies } from './movies/data.js'
```

Relative imports must include a file extension — `'./data'` (no extension) throws `ERR_MODULE_NOT_FOUND` at runtime. Always write `'./data.js'` even when the source file is `data.ts`. Node 23+ resolves `./data.js` to `./data.ts` automatically at runtime. Using `'./data.ts'` also works at runtime, but TypeScript's `NodeNext` resolver flags it as a type error in the editor — so `.js` is the one form that satisfies both.

**Default exports**

```js
// utils.js
export default function formatTitle(movie) {
  return `${movie.title} (${movie.year})`
}
```

```js
import formatTitle from './utils.js'       // no braces for default
import myName from './utils.js'            // can rename freely
```

**Re-exporting from an index file**

Collect related exports behind a single entry point:

```js
// movies/index.js
export { movies } from './data.js'
export { filterMovies, sortByRating } from './filter.js'
export { addLabel } from './transform.js'
```

```js
// Callers import from the folder, not individual files
import { movies, filterMovies } from './movies/index.js'
```

**Dynamic import** — returns a Promise that resolves to the module. You will see this in generated code; it is not used in the labs directly.

```js
const { filterMovies } = await import('./movies/index.js')
```

---

## The Event Loop

Node is **single-threaded** — only one piece of JavaScript runs at a time. Yet it handles thousands of concurrent requests. Understanding why is the key to understanding `await`.

When Node starts I/O (reading a file, querying a database, making an HTTP request), it hands the work off to the operating system and moves on. The OS signals completion later; Node queues the callback and runs it when the call stack is empty.

```
┌─────────────────────────────────────────────────────┐
│                     Your Code                        │
│                                                      │
│  Call Stack          Task Queue      Microtask Queue │
│  ┌──────────┐        ┌──────────┐    ┌────────────┐  │
│  │ fn3()    │        │ cb from  │    │ .then()    │  │
│  │ fn2()    │  ───▶  │ setTimeout│   │ callbacks  │  │
│  │ fn1()    │        │ fs.read  │    │            │  │
│  └──────────┘        └──────────┘    └────────────┘  │
│         ▲                 │                │          │
│         └─────────────────┴────────────────┘          │
│              (event loop moves items here             │
│               when the call stack is empty)           │
└─────────────────────────────────────────────────────┘
```

Think of it like a chef. When the oven needs 30 minutes, the chef doesn't stand there watching — they prep the next dish. When the timer goes off, they come back to it. The kitchen never stops moving.

**What this means for your code:** `await` doesn't freeze the server. It suspends the current function and lets other callbacks run. The event loop keeps moving.

Microtask queue (Promise callbacks) drains completely before the next task queue item runs — Promises resolve before the next I/O callback fires.

---

## Promises

A `Promise` represents a value that doesn't exist yet. It is either pending, fulfilled (resolved), or rejected.

```js
const p = new Promise((resolve, reject) => {
  // do async work
  setTimeout(() => {
    resolve([{ id: 1, title: 'Chunnel' }])  // success — pass the value
    // reject(new Error('something went wrong'))  // failure
  }, 500)
})
```

**Consuming a Promise with `.then()` / `.catch()`**

```js
p
  .then(movies => {
    console.log(movies)       // runs when resolved
    return movies.length      // return value becomes the next .then's argument
  })
  .then(count => console.log(`${count} movies`))
  .catch(err => console.error(err.message))  // catches any rejection in the chain
  .finally(() => console.log('done'))        // runs whether resolved or rejected
```

The `fetchMovies` function in Lab 3 uses exactly this shape — `new Promise` with `setTimeout` to simulate a delayed data source.

---

## `async` / `await`

`async`/`await` is syntax for working with Promises. It is not a different model — `await` is sugar over `.then()`.

**The same operation, side by side:**

```js
// Promise chain
function loadMovies() {
  return fetch('http://localhost:3001/movies')
    .then(res => res.json())
    .then(data => {
      console.log(data)
      return data
    })
    .catch(err => console.error(err))
}

// async/await — identical behavior
async function loadMovies() {
  try {
    const res = await fetch('http://localhost:3001/movies')
    const data = await res.json()
    console.log(data)
    return data
  } catch (err) {
    console.error(err)
  }
}
```

Key rules:

- `await` can only be used inside an `async` function (or at the top level of an ES module).
- `async` functions **always return a Promise** — even if you write `return 42`, callers get `Promise<42>`.
- `await` pauses the *containing function* and yields control to the event loop. It does not pause Node.

```js
async function demo() {
  console.log('before')
  const result = await somePromise   // suspends here, other code can run
  console.log('after', result)       // resumes when somePromise resolves
}
```

---

## Error Handling

`try`/`catch` with `await` catches both synchronous throws and rejected Promises:

```js
async function loadMovies() {
  try {
    const res = await fetch('http://localhost:3001/movies')
    if (!res.ok) throw new Error(`HTTP ${res.status}`)
    const data = await res.json()
    return data
  } catch (err) {
    // caught here whether fetch() threw, the Promise rejected, or res.json() threw
    console.error('Failed to load movies:', err.message)
    throw err   // re-throw if the caller needs to handle it too
  }
}
```

**Unhandled rejections.** In modern Node, an unhandled rejected Promise emits a warning and, in recent versions, terminates the process:

```
UnhandledPromiseRejection: This error originated either by throwing inside of an async
function without a catch block, or by rejecting a promise which was not handled with .catch()
```

Never ignore a rejected Promise. Either `await` it inside a `try`/`catch`, or chain `.catch()` on it.

---

## Gotchas

- **`await` does not pause the whole program.** It yields the current async function; the event loop keeps running and other callbacks can fire while it waits. `await` is cooperative yielding, not blocking.

- **Forgetting `await` is silent — no error is thrown.** You get a `Promise` object instead of its resolved value, and downstream code operates on the wrong thing:
  ```js
  const movies = fetchMovies()       // forgot await
  console.log(movies.length)         // undefined — movies is a Promise, not an array
  ```

- **`try`/`catch` catches both throws and rejections** when using `await`. You do not need separate `.catch()` handlers alongside `await`.

- **`async` functions always return a Promise.** Callers that don't `await` them get a `Promise` object back, not the resolved value:
  ```js
  async function getCount() { return 42 }

  const n = getCount()          // Promise<42>, not 42
  const n = await getCount()    // 42
  ```

- **Top-level `await` requires `"type": "module"` in `package.json`.** Without it, Node does not allow `await` outside of a function and you must wrap it:
  ```js
  // Without "type": "module"
  (async () => {
    const movies = await fetchMovies()
    console.log(movies)
  })()
  ```

---

## Quick Reference

**`new Promise`**
```js
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve(value), delay)
  // or: reject(new Error('reason'))
})
```

**`.then` / `.catch` chain**
```js
fetchMovies()
  .then(movies => process(movies))
  .catch(err => console.error(err))
  .finally(() => cleanup())
```

**`async` / `await` — same operation**
```js
async function load() {
  try {
    const movies = await fetchMovies()
    process(movies)
  } catch (err) {
    console.error(err)
  }
}
```

**Named export / import**
```js
// exporting
export const x = 1
export function f() {}

// importing — .js extension required
import { x, f } from './file.js'
```

**Default export / import**
```js
export default function f() {}   // one per file
import f from './file.js'        // no braces, any name
```

---

## Coming Up

Lab 3 has you write `fetchMovies` using `new Promise` with `setTimeout`, call it first with `.then()`, then rewrite the call site using `async`/`await` — putting the Promise-to-await equivalence into practice. The second exercise consolidates all utility functions behind a single module entry point.
