# Lab 7: Express.js, Part 2
**Duration:** 45 minutes

## Starting Point

`movie-api/` from Lab 6 — `app.js`, `routes/movies.js`, `controllers/movies.js`, `movies.json`, all five routes working. `movie-frontend/` fetches the movie list from the live API.

## Objective

`GET /movies` supports `?genre` and `?watched` query params. Every async controller is wrapped in `try/catch` with consistent `{ error: message }` responses. The React genre filter re-fetches from the server instead of filtering client-side.

---

*Exercises 1–2 are in `movie-api/`. Exercise 3 is in `movie-frontend/`.*

---

## Exercises

### 1. Add query-param filtering to `getAll`

In `controllers/movies.js`, update `getAll` to read `req.query.genre` and `req.query.watched` and filter the results before responding. Both params are optional — providing neither returns all movies; providing both applies both filters.

One critical gotcha: **every `req.query` value is a string**. `?watched=false` gives you the string `'false'`, not the boolean `false`. `Boolean('false')` is `true` — it is a non-empty string. Coerce with strict equality instead:

```js
const watched = req.query.watched === 'true'
```

Check whether `req.query.watched` is present before applying the watched filter — otherwise an absent param coerces to `false` and filters out all watched movies.

Test both params individually and combined before moving on.

### 2. Add `try/catch` to every async controller

Wrap the body of each of the five controller functions in `try/catch`. The catch block is the same in every case:

```js
} catch (err) {
  res.status(500).json({ error: err.message })
}
```

Use the right status code for known failure types — don't let them fall through to the 500 catch:

- Not found (after a `.find()` returns `undefined`): `404`
- Missing required fields on `POST`: `400`

One more thing: every `return res.status(404)...` inside the try block needs the `return`. Without it, execution continues to the success response and Express throws a "headers already sent" error — it is not caught by `try/catch` and produces a confusing stack trace.

Finally, add a catch-all route to `app.js` **after all other `app.use()` calls** to replace Express's default HTML 404 with a JSON response:

```js
app.use((req, res) => {
  res.status(404).json({ error: `Cannot ${req.method} ${req.path}` })
})
```

### 3. Wire the genre filter in the React app

*Switch to `movie-frontend/` for this exercise.*

The genre filter currently filters the client-side movie array. Update it to re-fetch from the API with the selected genre as a query param instead.

This is a React change — use your AI coding assistant. Describe what you want precisely:

- The genre filter should re-fetch from `http://localhost:3001/movies` when the selection changes
- Append `?genre=<value>` to the URL when a genre is selected; omit it when "All" is selected
- The `useEffect` should re-run when the active genre changes

Hand the assistant the relevant component and ask it to make that specific change. Review the diff before accepting — you should be able to see the updated dependency array and the dynamic URL construction even if you didn't write it yourself.

## Verification

**Filtering (React app):** Select a genre in the UI — check the network tab to confirm the request includes `?genre=<value>` and the response contains only matching movies.

**Filtering (API tool):** `GET /movies?genre=Action&watched=false` should return only unwatched Action movies:

```json
[
  { "id": 6, "title": "Death Blow", "genre": "Action", "year": 1995, "rating": 8.7, "watched": false }
]
```

**Error handling:** Request a movie id that does not exist — `GET /movies/999`. Confirm the response is:

```json
{ "error": "Movie not found" }
```

with a `404` status, not an HTML string.

## Challenge

Add input validation to the `create` controller. If `title` or `genre` is missing from `req.body`, return a `400` before attempting to write anything:

```json
{ "error": "title and genre are required" }
```

Test it by POSTing a body with a missing field and confirming the response code and shape.
