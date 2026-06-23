# Chapter 7: Express.js, Part 2

## Overview

Two topics that separate toy APIs from production ones: query parameters and error handling. Query params are straightforward once you accept that Express gives you strings for everything. Error handling is where most Express tutorials stop short — consistent response shapes and correct status codes matter more than the mechanics of `try/catch`.

---

## Query Parameters

Query parameters appear after the `?` in a URL: `/movies?genre=thriller&watched=false`. Express parses them into `req.query`:

```js
app.get('/movies', (req, res) => {
  console.log(req.query)
  // { genre: 'thriller', watched: 'false' }
})
```

**Every value in `req.query` is a string** — always. `?watched=false` is the string `'false'`, not the boolean `false`. `?limit=10` is `'10'`, not `10`.

**Boolean coercion:** compare against the string, do not cast:

```js
const watched = req.query.watched === 'true'   // reliable
const watched = Boolean(req.query.watched)     // wrong — 'false' is truthy, gives true
```

**Multiple optional params — build up a filter:**

```js
// GET /movies?genre=thriller&watched=false
app.get('/movies', async (req, res) => {
  let results = await readMovies()

  if (req.query.genre) {
    results = results.filter(m => m.genre === req.query.genre)
  }

  if (req.query.watched !== undefined) {
    const watched = req.query.watched === 'true'
    results = results.filter(m => m.watched === watched)
  }

  res.json(results)
})
```

Both params are optional and combinable — providing neither returns all movies; providing both filters by both.

---

## Error Handling

Wrap every async controller body in `try/catch`. In the catch block, always return a consistent JSON shape:

```js
app.get('/movies/:id', async (req, res) => {
  try {
    const movies = await readMovies()
    const movie = movies.find(m => m.id === +req.params.id)

    if (!movie) {
      return res.status(404).json({ error: 'Movie not found' })
    }

    res.json(movie)
  } catch (err) {
    res.status(500).json({ error: err.message })
  }
})
```

**Every error response in this course uses `{ error: message }`** — one consistent shape across all routes. A client that knows the error shape can handle failures generically; a client that gets different shapes for different errors has to guess.

Status codes are not decoration — use the right one:

| Situation | Code |
|-----------|------|
| Record not found | 404 |
| Malformed or invalid input | 400 |
| Unexpected server failure | 500 |

The `return` before `res.status(404)` matters — without it, execution continues into `res.json(movie)` after the not-found response and Express throws a "headers already sent" error.

---

## HTTP Status Codes

A working vocabulary for every code used in this course:

| Code | Name | When to use |
|------|------|-------------|
| 200 | OK | Successful GET, PATCH |
| 201 | Created | Successful POST — resource was created |
| 204 | No Content | Successful DELETE — no body to return |
| 400 | Bad Request | Client sent malformed or invalid input |
| 401 | Unauthorized | Not authenticated |
| 403 | Forbidden | Authenticated but not allowed |
| 404 | Not Found | Resource does not exist |
| 422 | Unprocessable Entity | Input is valid JSON but fails business rules |
| 500 | Internal Server Error | Unexpected failure — something broke on the server |

200 is the default when you call `res.json()` without `res.status()`. Always set the status explicitly for anything other than a straightforward success.

---

## Catch-All 404 Handler

Express returns a 404 for unmatched routes automatically, but the default response is an HTML string (`Cannot GET /path`). In a JSON API that breaks the consistent error shape every client depends on. Add a catch-all to take over the format:

```js
// app.js — after all app.use() and route registrations
app.use((req, res) => {
  res.status(404).json({ error: `Cannot ${req.method} ${req.path}` })
})
```

Registration order matters. This must be the last `app.use()` in the file — anything registered after it will never run.

---

## Gotchas

- **`req.query` values are always strings.** `?watched=false` is `'false'`, not `false`. `Boolean('false')` is `true` — coerce with `=== 'true'` instead. `?limit=10` is `'10'`, not `10` — coerce with `+req.query.limit`.

- **Express's default 404 response is HTML, not JSON.** `Cannot GET /path` as a plain string breaks any client expecting `{ error: ... }`. The catch-all must be registered last to override it.

---

## Quick Reference

**`req.query`**
```js
req.query.genre              // string | undefined
req.query.watched === 'true' // boolean coercion — not Boolean(req.query.watched)
+req.query.limit             // number coercion
```

**`try/catch` in an async controller**
```js
async (req, res) => {
  try {
    // ...
    if (!record) return res.status(404).json({ error: 'Not found' })
    res.json(record)
  } catch (err) {
    res.status(500).json({ error: err.message })
  }
}
```

**Catch-all 404 — registered last in `app.js`**
```js
app.use((req, res) => {
  res.status(404).json({ error: `Cannot ${req.method} ${req.path}` })
})
```

**Status code reference**
```
200 OK · 201 Created · 204 No Content
400 Bad Request · 401 Unauthorized · 403 Forbidden
404 Not Found · 422 Unprocessable Entity · 500 Internal Server Error
```

---

## Coming Up

Lab 7 adds `?genre` and `?watched` query-param filtering to `GET /movies`, then wraps every async controller in `try/catch` with consistent `{ error: message }` responses and the correct status code for each failure case.
