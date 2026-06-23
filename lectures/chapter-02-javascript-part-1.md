# Chapter 2: JavaScript, Part 1

## Overview

This is a syntax bootcamp. Every topic maps directly to something you will write in Lab 2. The ratio of code to prose is intentionally high — if a pattern is clear from the example, the explanation is one sentence. Node is the runtime for all demos and labs starting now; a dedicated Node chapter follows. For the moment, focus on the language.

---

## Familiar Territory

The basics work like every other language. No need to dwell — these are shown for orientation.

```js
// Arithmetic
const x = 10 + 3   // 13
const y = 10 / 3   // 3.3333... (no integer division)
const z = 10 % 3   // 1

// Conditionals
if (rating > 8) {
  console.log('great')
} else if (rating > 5) {
  console.log('decent')
} else {
  console.log('skip')
}
```

The JS-specific iteration forms are the ones to know — `for`/`while` work identically to other languages and need no introduction:

```js
const movies = ['Chunnel', 'Sack Lunch', 'Blimp']

// for...of — iterates values (use this for arrays)
for (const title of movies) {
  console.log(title)
}

// for...in — iterates keys (use this for objects)
const movie = { title: 'Chunnel', year: 1994 }
for (const key in movie) {
  console.log(key, movie[key])  // 'title' 'Chunnel', then 'year' 1994
}
```

---

## How JavaScript Differs

**Dynamically typed.** No type declarations. A variable can hold any value.

```js
let x = 42
x = 'now a string'  // fine
x = { title: 'Blimp' }  // also fine
```

**Type coercion shortcuts.** JavaScript coerces types implicitly. Use the unary operators deliberately rather than fighting them:

```js
// String to number
const id = +req.params.id    // preferred — fast, obvious
const id = Number(id)        // equivalent
const id = parseInt(id, 10)  // stops at first non-numeric char: '42px' → 42

// Any value to boolean
const ok = !!value   // false for null, undefined, 0, '', NaN; true for everything else

// Any value to string
const s = '' + value
const s = String(value)  // equivalent
```

**Hoisting.** `var` declarations and function statements are hoisted to the top of their scope. `const` and `let` are not. Avoid `var` — use `const` by default, `let` when reassignment is needed.

**Objects without classes.** You can create an object literal anywhere without a class definition:

```js
const movie = { id: 1, title: 'Chunnel', genre: 'drama', year: 1994, rating: 7.2, watched: false }
```

---

## Null and Undefined

Both mean "no value." Both are falsy. `null == undefined` is `true` (but `null === undefined` is `false`).

```js
let x          // undefined — declared but not assigned
let y = null   // null — explicitly set to nothing

// Check for either using truthiness
if (!x) { /* x is null, undefined, 0, '', false, or NaN */ }
if (x == null) { /* x is null OR undefined — nothing else */ }
if (x === null) { /* x is exactly null */ }
```

The `== null` pattern is the one place where `==` is intentionally useful: it matches both `null` and `undefined` in a single check.

---

## Functions and Arrow Functions

```js
// Function statement — hoisted, has its own `this`
function add(a, b) {
  return a + b
}

// Arrow function — not hoisted, no `this` binding
const add = (a, b) => a + b
```

Use arrow functions everywhere in this course. Arrow function syntax forms:

```js
const double = x => x * 2                 // single param, implicit return
const add    = (x, y) => x + y            // multiple params
const greet  = () => 'hello'              // no params
const wrap   = x => ({ result: x })       // returning an object — parens required
const block  = x => { const y = x * 2; return y }  // block body needs explicit return
```

Functions are first-class values — assign them, pass them, return them:

```js
const movies = [...]
const titles = movies.map(movie => movie.title)  // arrow function as argument
```

JavaScript is not an object-oriented language. Think functionally: data flows through functions, not objects with methods.

---

## Template Literals

```js
const title = 'Chunnel'
const year = 1994

// Old
const label = title + ' (' + year + ')'

// Template literal — backticks, ${expression}
const label = `${title} (${year})`

// Multiline — newlines are literal
const sql = `
  SELECT *
  FROM movies
  WHERE genre = $1
`
```

Any expression works inside `${}`: function calls, ternaries, arithmetic.

---

## Shorthand Object Notation

When a property name matches its variable name, you can omit the value:

```js
const title = 'Chunnel'
const year = 1994

// Verbose
const movie = { title: title, year: year }

// Shorthand
const movie = { title, year }
```

---

## Destructuring

**Object destructuring**

```js
const movie = { id: 1, title: 'Chunnel', genre: 'drama', year: 1994 }

// Verbose
const title = movie.title
const genre = movie.genre

// Destructuring
const { title, genre } = movie

// Rename while destructuring
const { id: movieId } = movie   // movieId = 1, not id

// In function parameters
function formatTitle({ title, year }) {
  return `${title} (${year})`
}
```

**Array destructuring**

```js
const scores = [98, 85, 72]

const [first, second] = scores          // first = 98, second = 85
const [top, ...rest] = scores           // top = 98, rest = [85, 72]
```

---

## Spread and Rest

**Object spread — merge objects**

```js
const movie = { id: 1, title: 'Chunnel', genre: 'drama' }
const updates = { genre: 'thriller', watched: true }

const updated = { ...movie, ...updates }
// { id: 1, title: 'Chunnel', genre: 'thriller', watched: true }
// Right side wins on key conflicts
```

Spread is **shallow**. Nested objects are not copied — they share the same reference.

**Array spread — copy before mutate**

```js
const original = [1, 2, 3]
const copy = [...original]        // new array, same values
const extended = [...original, 4] // new array with extra element
```

**Rest parameters — collect remaining arguments**

```js
function log(label, ...values) {
  console.log(label, values)
}
log('scores', 98, 85, 72)  // label = 'scores', values = [98, 85, 72]
```

---

## Array Methods

Each method takes a callback. None of these mutate the original array.

```js
const movies = [
  { id: 1, title: 'Chunnel',    genre: 'drama',   rating: 7.2, watched: true  },
  { id: 2, title: 'Sack Lunch', genre: 'comedy',  rating: 8.5, watched: false },
  { id: 3, title: 'Blimp',      genre: 'drama',   rating: 6.1, watched: true  },
]

// filter — returns a new array of elements where the callback returns true
const dramas = movies.filter(m => m.genre === 'drama')
const unwatched = movies.filter(m => !m.watched)

// map — returns a new array of transformed elements
const titles = movies.map(m => m.title)
const labeled = movies.map(m => ({ ...m, label: `${m.title} (${m.genre})` }))

// toSorted — returns a new sorted array, never mutates
// Comparator: return negative to put a first, positive to put b first, 0 for equal
const byRatingDesc = movies.toSorted((a, b) => b.rating - a.rating)
const byRatingAsc  = movies.toSorted((a, b) => a.rating - b.rating)
const byTitleAsc   = movies.toSorted((a, b) => a.title.localeCompare(b.title))
```

The comparator pattern: `b.rating - a.rating` is negative when `b < a` (putting `a` first), positive when `b > a` (putting `b` first). This is the standard idiom for numeric sorts.

---

## Equality and Type Coercion

`===` checks type and value. `==` coerces types before comparing.

```js
5 === 5       // true
'5' === 5     // false — different types
5 == '5'      // true — '5' is coerced to 5 first
null == undefined  // true (the one useful case for ==)
```

**Use `===` everywhere except the `== null` pattern shown above.**

URL path parameters (`:id` in Express routes) are always strings. Comparing them with `===` to a numeric id always fails:

```js
// req.params.id is '5', not 5
movies.find(m => m.id === req.params.id)   // never matches
movies.find(m => m.id === +req.params.id)  // correct — coerce first
```

**Falsy values:** `null`, `undefined`, `0`, `''`, `false`, `NaN`. Everything else is truthy.

---

## JSON

```js
const movies = [{ id: 1, title: 'Chunnel' }]

// Serialize — third argument is indent spaces for pretty-printing
const json = JSON.stringify(movies)           // compact
const json = JSON.stringify(movies, null, 2)  // pretty-printed

// Deserialize
const parsed = JSON.parse(json)

// The round-tripped object is a new value — not the same reference
console.log(parsed === movies)       // false
console.log(parsed[0] === movies[0]) // false
```

Limitation: `JSON.stringify` throws on circular references and silently drops `undefined` values and functions.

---

## Gotchas

- **`===` checks both type and value.** `'5' === 5` is `false`. Express route params (`:id`) are always strings — coerce with `+req.params.id` before comparing to a numeric id or the comparison will silently never match.

- **Spread is shallow.** Nested objects share the same reference — modifying a nested property on the copy modifies the original:
  ```js
  const a = { meta: { watched: false } }
  const b = { ...a }
  b.meta.watched = true
  console.log(a.meta.watched)  // true — same nested object
  ```

---

## Quick Reference

**Arrow function forms**
```js
const f = x => x * 2              // single param, implicit return
const f = (x, y) => x + y         // multiple params
const f = () => 'hello'           // no params
const f = x => ({ key: x })       // object return — needs parens
const f = x => { return x * 2 }   // block body — needs explicit return
```

**Destructuring**
```js
const { title, genre } = movie           // object
const { id: movieId } = movie            // rename
function f({ title, year }) { ... }      // in params
const [first, ...rest] = arr             // array + rest
```

**Spread / rest**
```js
{ ...obj1, ...obj2 }     // merge (right wins)
[...arr]                 // copy
[...arr, newItem]        // copy + append
function f(...args) {}   // rest params
```

**Array methods**
```js
arr.filter(x => condition)              // → new array of matches
arr.map(x => transform)                 // → new array of transforms
arr.toSorted((a, b) => b.val - a.val)  // → new sorted array (desc)
arr.toSorted((a, b) => a.val - b.val)  // → new sorted array (asc)
```

**Equality and coercion**
```js
===           // always — checks type + value
== null       // only exception — matches null and undefined
+value        // string → number  ('5' → 5)
!!value       // any → boolean
'' + value    // any → string
```

**JSON**
```js
JSON.stringify(data, null, 2)  // serialize, pretty-printed
JSON.parse(json)               // deserialize → new object reference
```

---

## Coming Up

Lab 2 uses every pattern from this chapter: `filterMovies` with `Array.filter`, `sortByRating` with `toSorted` and a comparator, `addLabel` with `Array.map` and a template literal, and a JSON round-trip exercise over the hardcoded movie array.
