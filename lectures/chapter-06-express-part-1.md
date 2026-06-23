# Chapter 6: Express.js, Part 1

## Overview

Express is a minimal HTTP server framework for Node. It adds three things: a routing DSL that maps HTTP methods and paths to handler functions, extensions to Node's raw `req`/`res` objects, and a middleware pipeline. That is the entire surface area. This lecture builds up from a single route to a structured multi-file project — the shape Lab 6 will implement.

---

## The Basic Shape

```js
import express from 'express'

const app = express()

app.use(express.json())   // parse JSON request bodies

app.get('/movies', (req, res) => {
  res.json(movies)
})

app.listen(3001, () => console.log('listening on port 3001'))
```

Method (`get`), path (`'/movies'`), handler — that is a route.

---

## Route Handlers

Express defines one method per HTTP verb:

```js
app.get('/movies', (req, res) => { ... })       // GET
app.post('/movies', (req, res) => { ... })      // POST
app.patch('/movies/:id', (req, res) => { ... }) // PATCH
app.delete('/movies/:id', (req, res) => { ... })// DELETE
```

The handler signature is always `(req, res) => {}`. Express populates both objects before calling the handler.

---

## Route Parameters and `req.params`

A `:name` segment in the path captures that part of the URL:

```js
app.get('/movies/:id', (req, res) => {
  console.log(req.params.id)   // '5' — always a string
})
```

**`req.params.id` is always a string.** Comparing it with `===` to a numeric id always fails:

```js
movies.find(m => m.id === req.params.id)    // never matches — '5' !== 5
movies.find(m => m.id === +req.params.id)   // correct — coerce first
```

This is the single most common bug in Lab 6.

---

## `req.body`

`req.body` contains the parsed JSON payload sent by the client on `POST` and `PATCH` requests. It requires the `express.json()` middleware to be registered first — without it, `req.body` is `undefined` with no error thrown:

```js
app.post('/movies', (req, res) => {
  const { title, genre, year, rating } = req.body
  // ...
})
```

The `PATCH` pattern reads the existing record, spreads the body over it, and writes back — only fields the client sends are updated:

```js
const updated = { ...existing, ...req.body }  // right side wins on key conflicts
```

---

## `res` Methods

```js
res.json(data)                          // sets Content-Type: application/json, sends data
res.status(404)                         // sets status code — chainable
res.send('plain text')                  // sends a string body

// Chaining is idiomatic
res.status(404).json({ error: 'not found' })
res.status(201).json(newMovie)
res.status(204).send()                  // No Content — no body
```

Calling any of these ends the response. Calling more than one on the same request throws a "headers already sent" error.

---

## The Middleware Pipeline

Every Express handler is middleware — a function that receives `(req, res, next)` and either sends a response or calls `next()` to pass control to the next registered handler.

```js
// A logging middleware
function logger(req, res, next) {
  console.log(`${req.method} ${req.path}`)
  next()    // pass control — without this, the request hangs here
}

app.use(logger)             // register for all routes
app.get('/movies', ...)     // runs after logger
```

The pipeline executes handlers in the order they are registered. A handler that neither sends a response nor calls `next()` silently hangs the connection — the client waits forever with no error.

---

## `express.json()` and `cors()`

**`express.json()`** is built-in middleware that reads the incoming request body stream and attaches the parsed object to `req.body`. Register it before any route that reads `req.body`:

```js
app.use(express.json())   // must come before routes
app.post('/movies', ...)  // req.body is now available
```

**`cors()`** from the `cors` package adds the headers that allow the browser to make cross-origin requests. The React dev server runs on port 3000; the API runs on port 3001. Different port = different origin = blocked by the browser's same-origin policy without these headers:

```js
import cors from 'cors'

app.use(cors())   // permissive — allows all origins
```

---

## `express.Router()`

Routes defined directly on `app` don't scale. `express.Router()` creates a mini-app that can be defined in a separate file and mounted at a path prefix:

```js
// routes/movies.js
import { Router } from 'express'
import * as moviesController from '../controllers/movies.js'

const router = Router()

router.get('/', moviesController.getAll)
router.get('/:id', moviesController.getOne)
router.post('/', moviesController.create)
router.patch('/:id', moviesController.update)
router.delete('/:id', moviesController.remove)

export default router
```

```js
// app.js
import moviesRouter from './routes/movies.js'

app.use('/movies', moviesRouter)
```

Routes on the router are **relative to the mount path**. `router.get('/:id', ...)` mounted at `'/movies'` matches `GET /movies/:id`. Do not repeat the prefix inside the router — `router.get('/movies/:id', ...)` would match `GET /movies/movies/:id`.

---

## Project Structure

```
movie-api/
├── app.js                  # entry point — wires middleware and routers
├── routes/
│   └── movies.js           # router — maps paths to controller functions
├── controllers/
│   └── movies.js           # handler functions — contains the logic
├── middleware/
│   └── logger.js           # reusable middleware
└── movies.json
```

The separation of concerns:
- **`routes/`** — wires paths to functions; contains no logic
- **`controllers/`** — contains the handler logic; knows nothing about paths
- **`middleware/`** — cross-cutting behavior (logging, auth, error handling)

`app.js` wires it all together:

```js
import express from 'express'
import cors from 'cors'
import moviesRouter from './routes/movies.js'

const app = express()

app.use(cors())
app.use(express.json())
app.use('/movies', moviesRouter)

app.listen(3001, () => console.log('listening on port 3001'))
```

---

## Gotchas

- **`express.json()` must be registered before any routes that read `req.body`.** Registering it after leaves `req.body` as `undefined` — no error is thrown, the value is just silently missing.

- **Middleware registration order is global.** `app.use()` calls run in the order they appear. A route defined before `express.json()` will never see a parsed body, even if `express.json()` is registered later in the file.

- **A handler that neither sends a response nor calls `next()` silently hangs the connection.** The client waits until it times out. No error is thrown by Express.

- **Router paths are relative to the mount path.** Mounting a router at `'/movies'` and defining `router.get('/movies', ...)` inside it matches `GET /movies/movies` — not `GET /movies`.

---

## Quick Reference

**Route definitions**
```js
app.get('/path', handler)
app.post('/path', handler)
app.patch('/path/:id', handler)
app.delete('/path/:id', handler)
app.use('/prefix', router)        // mount a Router
app.use(middlewareFn)             // global middleware
```

**`req` properties**
```js
req.params.id      // string — URL segment from ':id'
req.body           // parsed JSON body (requires express.json())
req.query.genre    // string — from ?genre=thriller
req.method         // 'GET', 'POST', etc.
req.path           // '/movies/5'
```

**`res` methods**
```js
res.json(data)                         // 200 + JSON body
res.status(201).json(data)             // custom status + JSON body
res.status(404).json({ error: '...' }) // error response
res.status(204).send()                 // no body
```

**`express.Router()` pattern**
```js
// routes/things.js
const router = Router()
router.get('/', handler)
router.get('/:id', handler)
export default router

// app.js
app.use('/things', thingsRouter)   // '/:id' → '/things/:id'
```

**Middleware signature**
```js
function mw(req, res, next) {
  // do something
  next()   // or res.json(...) to end the chain
}
```

---

## Coming Up

Lab 6 scaffolds `routes/`, `controllers/`, and `middleware/`, builds `app.js`, and implements all five movie REST routes — `GET /movies`, `GET /movies/:id`, `POST /movies`, `PATCH /movies/:id`, and `DELETE /movies/:id` — backed by a shared file I/O helper. Verify with both the React app and an HTTP client.
