# Lab 6: Express.js, Part 1
**Duration:** 75 minutes

## Starting Point

`movie-api/` from Lab 5 — `package.json` with `"start": "node app.js"`, `movies.json` with 10 movies, and `tsconfig.json`. No server file exists yet. `movie-frontend/` is the React app from Lab 1 with hardcoded data.

## Objective

A running Express API with all five movie routes backed by `movies.json`. The React app fetches live data from the server instead of using hardcoded data.

---

*Exercises 1–5 are in `movie-api/`. Exercise 6 is in `movie-frontend/`.*

---

## Exercises

### 1. Install packages and scaffold

```
npm install express cors
```

Create the folder structure inside `movie-api/`:

```
routes/
controllers/
middleware/
```

### 2. Create app.js

Create `app.js` in `movie-api/`. It should import Express, `cors`, and the movies router (which doesn't exist yet — import it anyway and create the file next). Wire up middleware and mount the router:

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

`cors()` and `express.json()` must be registered **before** the router. `express.json()` in particular must precede any route that reads `req.body` — registering it after leaves `req.body` silently `undefined`.

### 3. Start the server and test as you go

Before writing any handlers, create a stub `routes/movies.js` (just the router scaffold from Exercise 4, with no handlers yet) so the server can start without crashing. Then:

```
npm start
```

**Test each handler immediately after you implement it** using your preferred API testing tool — curl, Postman, Bruno, Thunder Client, or similar. Instruction on these tools is out of scope; use whichever you already know. Don't wait until all five are done to find out one is broken.

### 4. Build the controller

Create `controllers/movies.js`. At the top of the file, before any handler functions, add a shared read/write helper:

```js
import { readFile, writeFile } from 'fs/promises'

const FILE = '../movies.json'

async function readMovies() {
  const raw = await readFile(FILE, 'utf-8')
  return JSON.parse(raw)
}

async function writeMovies(movies) {
  await writeFile(FILE, JSON.stringify(movies, null, 2))
}
```

Every mutation route — POST, PATCH, DELETE — follows the same pattern: call `readMovies()`, modify the array, call `writeMovies()`. Without the shared helper, that read/parse/stringify/write block lives in every function.

Now implement and export the five handler functions:

**`getAll`** — call `readMovies()` and send the result.

**`getOne`** — call `readMovies()`, find the movie by id, return it or 404.

> `req.params.id` is always a string. `movies.find(m => m.id === req.params.id)` will never match a numeric id. Coerce with `+req.params.id` before comparing.

**`create`** — call `readMovies()`, generate a new id, push the new movie onto the array, call `writeMovies()`, return the new movie with status 201.

For the id: `Math.max(...movies.map(m => m.id)) + 1` gives the next integer after the current highest.

**`update`** — call `readMovies()`, find the movie by id, return 404 if not found. Merge the existing record with `req.body` and write back:

```js
const updated = { ...existing, ...req.body }
```

Only the fields the client sends are changed. Replace the original entry in the array with `updated`, call `writeMovies()`, return `updated`.

**`remove`** — call `readMovies()`, find the index by id, return 404 if not found. Splice it out, call `writeMovies()`, return the deleted movie.

### 5. Build the router

Create `routes/movies.js`. Import `Router` from Express and the five controller functions. Wire them up:

```js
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

Routes on the router are **relative to the mount path**. The router is mounted at `'/movies'` in `app.js`, so `router.get('/:id', ...)` matches `GET /movies/:id` — not `GET /movies/movies/:id`. Do not repeat `/movies` inside the router file.

### 6. Wire the React frontend

*Switch to `movie-frontend/` for this exercise.*

Open the component that owns the movies state — the one with `useState` holding the hardcoded array. Replace the hardcoded data with live data from the API:

1. Change the initial state to an empty array: `useState([])`
2. Add a `useEffect` with an empty dependency array that fetches from `http://localhost:3001/movies`, parses the response as JSON, and sets the movies state

The fetch pattern was covered in Chapter 1 and is visible in `movie-frontend/src` from Lab 1.

The fetch above wires up reading. Now wire the mutations the same way — use your AI coding assistant. Hand it the component and give it a prompt like this:

*"The add, edit, and delete handlers in this component currently only update local state. Update them to call the API at `http://localhost:3001/movies` instead. The add handler should POST with the new movie as a JSON body and add the returned movie (which includes the generated id) to state. The edit handler should PATCH to `/movies/:id` with only the changed fields and replace the old entry in state with the returned movie. The delete handler should DELETE `/movies/:id` and remove that movie from state. Use `fetch` with `method`, `headers: { 'Content-Type': 'application/json' }`, and `body: JSON.stringify(...)` where needed."*

Review the diff before accepting — you should see `fetch` calls with those options in each handler, and the local state updates should happen in `.then()` callbacks rather than directly.

Start both servers — in two separate terminals:

```
# terminal 1 — movie-api/
npm start

# terminal 2 — movie-frontend/
npm run dev
```

## Verification

Open the React app. The movie list should render the same 10 movies — now served live from Express rather than hardcoded.

Use the React UI to add a movie, edit it, and delete it — confirm each change is reflected in the list immediately. Then confirm persistence: open `movies.json` and verify the final state matches what the UI shows.

## Challenge

Add a request logger to `middleware/logger.js`. It should log the HTTP method and path for every request. Register it in `app.js` before the router.

The middleware signature from the chapter:

```js
function logger(req, res, next) {
  // log req.method and req.path
  next()
}
```

After adding it, every request to the API should print a line to the terminal. Confirm by making a few requests through the React app or your API testing tool.
