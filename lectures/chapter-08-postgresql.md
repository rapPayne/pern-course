# Chapter 8: PostgreSQL

## Overview

You know SQL. This lecture is not about SQL — it is about driving PostgreSQL from JavaScript using the `pg` library, and the specific quirks that will bite you if you don't know them. The Express routes, middleware, and folder structure built in Labs 6–7 do not change. Only the data layer changes: `readFile`/`writeFile` out, `pool.query()` in.

---

## `Pool` vs `Client`

The `pg` library exports two ways to connect:

| | `Pool` | `Client` |
|---|---|---|
| Use for | Express app (long-running server) | One-off scripts (migrate, seed) |
| Connections | Managed pool — lazy, reused | Single connection — manual open/close |
| Reconnection | Automatic | Manual |

**Always use `Pool` in an Express app.** It creates connections lazily as needed and returns them to the pool when done. `Client` requires you to call `client.connect()` and `client.end()` yourself — correct for scripts, wrong for a server.

```ts
import pg from 'pg'
const { Pool } = pg

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
})

export default pool
```

---

## Connection Configuration

Pass either individual fields or a connection string — both work:

```ts
// Individual fields
const pool = new Pool({
  host: 'localhost',
  port: 5432,
  database: 'movies',
  user: 'your_pg_username',
  password: ''
})

// Connection string — easier to load from an environment variable
const pool = new Pool({
  connectionString: process.env.DATABASE_URL
})
```

`.env`:
```
DATABASE_URL=postgres://your_pg_username@localhost:5432/movies
```

`Pool` connects lazily — no connection is opened until the first `pool.query()` call. A bad connection string produces no error at startup; it fails on the first query.

---

## `pool.query()`

This is the only `pg` method you need:

```ts
const result = await pool.query(sql, params)
```

The result object:

```ts
result.rows        // array of row objects — always an array, even for one row
result.rows[0]     // first row, or undefined if no rows returned
result.rowCount    // number of rows affected (useful for UPDATE and DELETE)
```

```ts
// Example
const result = await pool.query('SELECT * FROM movies')
console.log(result.rows)       // [{ id: 1, title: 'Chunnel', ... }, ...]
console.log(result.rowCount)   // 8
```

Row objects use the column names from the query as keys — `SELECT title, genre` gives `{ title: '...', genre: '...' }`.

---

## Parameterized Queries

**Never interpolate user input directly into SQL strings.**

```ts
// Vulnerable — do not do this
const id = req.params.id
const result = await pool.query(`SELECT * FROM movies WHERE id = ${id}`)
// A request to "/movies/1 OR 1=1--" returns every row in the table
```

The `$1`, `$2`, `$3` placeholders tell PostgreSQL to treat the values as data, never as SQL:

```ts
// Safe — always do this
const result = await pool.query(
  'SELECT * FROM movies WHERE id = $1',
  [req.params.id]
)
```

The second argument is an array of values — positional, matching `$1`, `$2`, etc. PostgreSQL handles escaping. Parameterized queries are not optional.

---

## The Five Controller Patterns

**GET all**
```ts
const result = await pool.query('SELECT * FROM movies')
res.json(result.rows)
```

**GET one**
```ts
const result = await pool.query(
  'SELECT * FROM movies WHERE id = $1',
  [req.params.id]
)
if (!result.rows[0]) return res.status(404).json({ error: 'Movie not found' })
res.json(result.rows[0])
```

**POST — create**
```ts
const { title, genre, year, rating, watched } = req.body
const result = await pool.query(
  'INSERT INTO movies (title, genre, year, rating, watched) VALUES ($1, $2, $3, $4, $5) RETURNING *',
  [title, genre, year, rating, watched]
)
res.status(201).json(result.rows[0])
```

`RETURNING *` gives back the full inserted row including the generated `id`. Without it, you get no data back from an INSERT.

**PATCH — partial update**
```ts
const result = await pool.query(
  'UPDATE movies SET title = $1, genre = $2, year = $3, rating = $4, watched = $5 WHERE id = $6 RETURNING *',
  [title, genre, year, rating, watched, req.params.id]
)
if (!result.rows[0]) return res.status(404).json({ error: 'Movie not found' })
res.json(result.rows[0])
```

**DELETE**
```ts
const result = await pool.query(
  'DELETE FROM movies WHERE id = $1',
  [req.params.id]
)
if (result.rowCount === 0) return res.status(404).json({ error: 'Movie not found' })
res.status(204).send()
```

DELETE uses `rowCount` to detect not-found — there is no row to return. GET one and PATCH use `rows[0]` being `undefined`.

---

## PostgreSQL Types and JavaScript

Most pg types map to JavaScript naturally:

| PostgreSQL | JavaScript |
|---|---|
| `SERIAL` | `number` |
| `INTEGER` | `number` |
| `TEXT` | `string` |
| `BOOLEAN` | `boolean` |
| `NUMERIC(p,s)` | **`string`** |

`NUMERIC` columns come back as JavaScript strings — `pool.query` returns `"8.5"`, not `8.5`. This catches everyone. Fix it at the SQL level:

```ts
// Cast in the query
pool.query('SELECT id, title, rating::float FROM movies')

// Or coerce in JavaScript
movie.rating = +movie.rating
```

The `rating` field in the movies table is `NUMERIC(3,1)` — it will arrive as a string. Fix it before it reaches the client.

---

## Migration Pattern

A migration script creates the schema. Make it idempotent — safe to run multiple times:

```ts
// migrate.ts
import pool from './db.js'

await pool.query(`
  CREATE TABLE IF NOT EXISTS movies (
    id      SERIAL PRIMARY KEY,
    title   TEXT NOT NULL,
    genre   TEXT,
    year    INTEGER,
    rating  NUMERIC(3,1),
    watched BOOLEAN DEFAULT false
  )
`)

console.log('migration complete')
await pool.end()
```

`CREATE TABLE IF NOT EXISTS` is a no-op if the table already exists. Run the migration once before seeding; re-running it after adding seed data is safe.

Add a `migrate` script to `package.json`:

```json
"migrate": "node --env-file=.env migrate.ts"
```

---

## `ILIKE` and Route Order

`ILIKE` is PostgreSQL's case-insensitive `LIKE`:

```ts
// GET /movies/search?q=chunnel
const { q } = req.query
const result = await pool.query(
  'SELECT * FROM movies WHERE title ILIKE $1',
  [`%${q}%`]
)
res.json(result.rows)
```

**Route order matters.** Express matches routes top to bottom. `GET /movies/search` must be registered **before** `GET /movies/:id` — otherwise the string `'search'` is captured as the `:id` value and the parameterized route handler runs instead:

```ts
router.get('/search', moviesController.search)  // must come first
router.get('/:id', moviesController.getOne)     // would capture 'search' as :id
```

---

## Error Handling

`pg` errors are standard JavaScript `Error` objects with an additional `code` property (a 5-character PostgreSQL error code):

```ts
try {
  const result = await pool.query(sql, params)
  res.json(result.rows)
} catch (err) {
  if (err.code === '23505') {
    // unique_violation — duplicate key
    return res.status(409).json({ error: 'Already exists' })
  }
  res.status(500).json({ error: err.message })
}
```

Most database errors can be left to propagate to the global error handler. Reach for `try/catch` only when you need to inspect `err.code` or return a specific status.

---

## Gotchas

- **`NUMERIC` columns come back as strings.** `pool.query` returns `"8.5"` for a `NUMERIC(3,1)` column — not `8.5`. Cast in SQL with `::float` or coerce in JavaScript. You will see this on the `rating` field.

- **`Pool` connects lazily.** A wrong password, bad hostname, or missing database produces no error at startup — the error surfaces on the first `pool.query()` call.

- **`rows[0]` is `undefined`, not `null`, when no rows are returned.** Checking `rows[0] === null` always passes — check `!rows[0]` or `rows[0] === undefined` instead.

- **Use `try/catch` selectively.** Database errors propagate to the global `app.use((err, req, res, next) => ...)` error handler automatically — wrapping every query in `try/catch` is unnecessary unless you need error-code-specific logic.

- **`GET /movies/search` must be defined before `GET /movies/:id`.** Route order in Express is top-to-bottom. Getting this wrong produces a confusing "invalid input syntax for type integer" error from PostgreSQL when it tries to use `'search'` as an id.

---

## Quick Reference

**`pool.query()`**
```ts
const result = await pool.query(sql, [params])
result.rows          // row objects — always an array
result.rows[0]       // first row or undefined
result.rowCount      // rows affected
```

**Five SQL patterns**
```ts
// GET all
'SELECT * FROM movies'

// GET one
'SELECT * FROM movies WHERE id = $1'              // check rows[0]

// POST
'INSERT INTO movies (title, ...) VALUES ($1, ...) RETURNING *'   // use rows[0], 201

// PATCH
'UPDATE movies SET title = $1, ... WHERE id = $N RETURNING *'    // check rows[0]

// DELETE
'DELETE FROM movies WHERE id = $1'               // check rowCount, 204
```

**Parameterized query**
```ts
pool.query('SELECT * FROM movies WHERE id = $1 AND genre = $2', [id, genre])
```

**ILIKE search**
```ts
pool.query('SELECT * FROM movies WHERE title ILIKE $1', [`%${q}%`])
```

**Type cast for NUMERIC**
```ts
'SELECT id, title, rating::float FROM movies'
```

**Common pg error codes**
```
23505  unique_violation   — duplicate key
23502  not_null_violation — null in NOT NULL column
42P01  undefined_table    — table does not exist
```

---

## Coming Up

Lab 8 creates the movies table with the migration script, seeds it from `movies.json`, then rewrites the data layer one controller at a time — `GET /movies` by hand to learn `pool.query()`, the remaining four via the AI assistant. Each generated controller gets a code review before moving on.
