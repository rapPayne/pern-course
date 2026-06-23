# Lab 8: PostgreSQL
**Duration:** 90 minutes

## Starting Point

`movie-api/` from Lab 7 — all five routes working against `movies.json`, `try/catch` on every controller, query-param filtering on `GET /movies`. The Express routes, middleware, and folder structure do not change in this lab. Only the data layer changes.

## Objective

The API reads from and writes to a PostgreSQL database instead of `movies.json`. All five routes work against the database, and `GET /movies/search` queries by title using `ILIKE`.

---

*All work is in `movie-api/` unless noted.*

---

## Exercises

### 1. Install and configure

Install the `pg` package:

```
npm install pg
```

Create `.env` in `movie-api/`:

```
DATABASE_URL=postgres://<username>@localhost:5432/movies
```

Replace `<username>` with your PostgreSQL superuser name:

- **Mac (Homebrew or Postgres.app):** your macOS login name — run `whoami` in the terminal to confirm. No password needed by default.
- **Windows:** `postgres` — the password is whatever you set during installation.

If your installation requires a password: `postgres://<user>:<password>@localhost:5432/movies`.

Create `db.js` in `movie-api/`. It exports a single `Pool` instance configured from the environment variable:

```js
import pg from 'pg'
const { Pool } = pg

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
})

export default pool
```

Update `package.json` scripts to load `.env` at startup. Add `migrate` and `seed` while you're here:

```json
"scripts": {
  "start":   "node --env-file=.env app.js",
  "migrate": "node --env-file=.env migrate.js",
  "seed":    "node --env-file=.env seed.js"
}
```

Add `.env` to `.gitignore` — create the file if it doesn't exist:

```
node_modules/
.env
```

### 2. Create the database

Use the same username from your `.env`:

```
createdb -U <username> movies
```

Confirm it exists:

```
psql -U <username> -l
```

The `movies` database should appear in the list.

### 3. Write and run the migration

Create `migrate.js` in `movie-api/`. Import the pool, create the table, log confirmation, then close the pool:

```js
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

`pool.end()` is required in scripts — without it the process hangs waiting for connections to close.

```
npm run migrate
```

### 4. Write and run the seed

Create `seed.js` in `movie-api/`. Read `movies.json`, parse it, and insert each movie using a parameterized `INSERT`. Omit `id` — let PostgreSQL generate it via `SERIAL`.

```js
import { readFile } from 'fs/promises'
import pool from './db.js'

const raw = await readFile('./movies.json', 'utf-8')
const movies = JSON.parse(raw)

for (const movie of movies) {
  await pool.query(
    'INSERT INTO movies (title, genre, year, rating, watched) VALUES ($1, $2, $3, $4, $5)',
    [movie.title, movie.genre, movie.year, movie.rating, movie.watched]
  )
}

console.log(`seeded ${movies.length} movies`)
await pool.end()
```

```
npm run seed
```

Verify the rows are there:

```
psql movies -c "SELECT * FROM movies"
```

### 5. Rewrite `getAll` by hand

Open `controllers/movies.js`. Replace the `getAll` function — remove the `readMovies()` call and replace it with a `pool.query()`:

```js
import pool from '../db.js'
```

Write the new `getAll` without looking at the chapter's example first. The pattern is:
1. `await pool.query(sql)` — returns a result object
2. The rows live at `result.rows` — always an array
3. Send `result.rows` as the response

One thing to fix before you ship it: **`NUMERIC` columns come back as JavaScript strings**. The `rating` column is `NUMERIC(3,1)`, so `pool.query` returns `"8.7"` instead of `8.7`. Cast it in SQL to avoid the mismatch:

```sql
SELECT id, title, genre, year, rating::float, watched FROM movies
```

Test `GET /movies` and confirm the response looks correct — movies array, numeric ratings — before moving on to the next exercise. Keep the JS-based `genre`/`watched` filtering in place for now; it works on the rows from the database the same way it did on the JSON data.

### 6. Generate the remaining four controllers

Use your AI coding assistant to rewrite `getOne`, `create`, `update`, and `remove`. Give it the context it needs: the table schema, the `pool` import, the `{ error: message }` error shape, and the existing `getAll` you just wrote as a reference for style.

**Review each generated controller before accepting it.** For each one, verify:

- SQL uses `$1`, `$2`, etc. — no string interpolation of user input
- `getOne` and `update` check `result.rows[0]` for the 404
- `remove` checks `result.rowCount === 0` for the 404
- `create` uses `RETURNING *` and responds with `result.rows[0]` and status 201
- `update` uses `RETURNING *` and responds with `result.rows[0]`
- `remove` responds with `204` (no body) — `res.status(204).send()`

This is a code review, not acceptance testing. Read the SQL.

Test each one with your API tool after accepting it.

### 7. Add the search route

Add a `search` controller function to `controllers/movies.js`. It reads `req.query.q` and queries using `ILIKE` with a wildcard on both sides:

```js
'SELECT id, title, genre, year, rating::float, watched FROM movies WHERE title ILIKE $1'
```

The parameter value should be `%${req.query.q}%`.

Wire it up in `routes/movies.js`. **This route must be defined before `GET /:id`** — Express matches routes top to bottom, and `:id` will capture the string `'search'` as a parameter if it comes first. The result is a confusing "invalid input syntax for type integer" error from PostgreSQL rather than anything that points at route ordering.

```js
router.get('/search', moviesController.search)  // before /:id
router.get('/:id', moviesController.getOne)
```

## Verification

Start the server:

```
npm start
```

**React app:** Open `movie-frontend/`. The movie list should render the same 10 movies, now served from PostgreSQL. The genre filter should still work. Add a movie using the form, edit it, then delete it — confirm each operation persists to the database by checking with `GET /movies` in your API tool after each action.

**Full route sweep with your API tool:**

- `GET /movies` — 10 movies, `rating` is a number not a string
- `GET /movies?genre=Drama` — only Drama movies
- `GET /movies?watched=false` — only unwatched movies
- `GET /movies/search?q=blow` — returns Death Blow
- `GET /movies/1` — single movie
- `GET /movies/999` — `{ "error": "Movie not found" }` with 404
- `POST /movies` with a full movie body — returns the new movie with a generated id
- `PATCH /movies/1` with `{ "watched": true }` — returns the updated movie
- `DELETE /movies/1` — 204, no body

## Challenge

Move the `genre` and `watched` filtering from JavaScript into SQL. Update `getAll` to build a parameterized query with conditional `WHERE` clauses instead of fetching all rows and filtering in JS.

The challenge: `pg` parameters are positional (`$1`, `$2`), so the number of parameters changes depending on which filters are provided. Build the conditions array and params array together:

```js
const conditions = []
const params = []

if (req.query.genre) {
  params.push(req.query.genre)
  conditions.push(`genre = $${params.length}`)
}
// repeat for watched...

const where = conditions.length ? `WHERE ${conditions.join(' AND ')}` : ''
const result = await pool.query(`SELECT ... FROM movies ${where}`, params)
```

Run the same filter tests from Verification to confirm the output is unchanged.
