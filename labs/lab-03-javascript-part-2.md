# Lab 3: JavaScript, Part 2
**Duration:** 45 minutes

## Starting Point

`movie-api/data.js` from Lab 2 — the `movies` array, `filterMovies`, `sortByRating`, and `addLabel`, all exported as named ES module exports. All code is synchronous.

## Objective

`data.js` gains an async `fetchMovies` function. You call it first with `.then()`, then rewrite the call site using `async/await` so you can see the correspondence directly. All exports are then consolidated behind a single `index.js` entry point, and a pipeline script chains `fetchMovies` → filter → sort.

## Exercises

### 1. Write `fetchMovies`

Add a `fetchMovies` function to `data.js` and export it as a named export.

It takes no arguments and returns a `Promise` that resolves with the full `movies` array after a 1000ms delay. Use the explicit form — `new Promise((resolve, reject) => { ... })` — with `setTimeout` inside the executor to produce the delay.

### 2. Call it with `.then()`

Create `demo.js` in `movie-api/`. Import `fetchMovies` from `'./data.js'` and call it. Chain `.then()` to receive the resolved array and log each movie's title.

```
node demo.js
```

The titles print after a brief pause.

### 3. Rewrite the call site with `async/await`

Directly below the `.then()` call in `demo.js`, write a second version that produces identical output: an `async` function that `await`s `fetchMovies()` and logs the same titles. Call the function immediately after defining it.

Keep both versions in the file — the goal is to read the correspondence between them. The `fetchMovies` function itself does not change.

One constraint: `await` requires an `async` function. The exception is the top level of an ES module, which `demo.js` is (because `package.json` has `"type": "module"`), so top-level `await` is also valid here.

Run `node demo.js` again and confirm both produce the same output.

### 4. Create the module entry point

Create `index.js` in `movie-api/`. Use named re-exports to expose everything from `data.js` through this one file:

```js
export { ... } from './data.js'
```

Fill in all five named exports: `movies`, `fetchMovies`, `filterMovies`, `sortByRating`, `addLabel`.

### 5. Write a pipeline

Create `pipeline.js` in `movie-api/`. Import only from `'./index.js'` — not from `'./data.js'` directly.

The script should:
1. `await` `fetchMovies()` to get the full array
2. Pass the result through `filterMovies` to keep only unwatched movies
3. Pass that result through `sortByRating`
4. Log each movie's title

```
node pipeline.js
```

## Verification

`pipeline.js` prints the unwatched movies sorted by rating, highest first:

```
Death Blow
Sack Lunch
Prognosis Negative
Cry, Cry Again
The Other Side of Darkness
```
