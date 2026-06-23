# Final Project: Support Ticket Queue
**Duration:** 3 hours

Everything you're about to build is something you've already done. You've written this exact arc twice — once in the labs, once right now from memory. The only thing that changed is the domain. Keep your Movie Watchlist project open. It is your reference implementation.

Work in two new sibling folders: `ticket-frontend/` for the React app, `ticket-api/` for the Express + PostgreSQL backend.

---

## Spec

### Data Shape

| Column | Type | Notes |
|--------|------|-------|
| `id` | `SERIAL PRIMARY KEY` | Generated — omit from `INSERT` |
| `title` | `TEXT NOT NULL` | |
| `description` | `TEXT` | |
| `priority` | `TEXT` | `low` · `medium` · `high` · `critical` |
| `status` | `TEXT` | `open` · `in_progress` · `resolved` · `closed` |
| `category` | `TEXT` | |
| `assignee` | `TEXT` | |
| `resolution` | `TEXT` | |

### API Contract

| Method | Route | Behavior |
|--------|-------|----------|
| `GET` | `/tickets` | All tickets. Supports `?status=` and `?priority=` query params. |
| `GET` | `/tickets/:id` | Single ticket. 404 if not found. |
| `POST` | `/tickets` | Create. Returns 201 + created ticket. |
| `PATCH` | `/tickets/:id` | Update. Returns updated ticket. 404 if not found. |
| `DELETE` | `/tickets/:id` | Delete. Returns 204. 404 if not found. |

---

## Steps

### 1. Generate the React UI

In `ticket-frontend/`, use your AI coding assistant to scaffold a React app for the Support Ticket Queue. Give it the full data shape and the following requirements:

- Ticket list fetching from `GET /tickets` — no hardcoded data
- Filters for `status` and `priority` (dropdowns or button groups, with an "All" option each)
- A form to create a new ticket. Required fields: `title`, `priority`, `status`, `category`. Optional: `description`, `assignee`.
- Each ticket row or card has an Edit button (inline or modal), a Delete button, and a quick-action to change `status` without opening the full edit form
- Plain JavaScript, single CSS file, no Tailwind or component libraries

Wire the ticket list to fetch from `GET /tickets` — the backend doesn't exist yet, so the fetch will fail. That's expected. You'll verify the connection once the backend is running.

Same pattern as Lab 1: let the assistant build the UI, read the output, orient yourself, move on.

### 2. Scaffold the API

Create a fresh Node project in `ticket-api/`. Same structure as `movie-api/`:

```
ticket-api/
  app.js
  db.js
  migrate.js
  seed.js
  routes/
    tickets.js
  middleware/
    logger.js
    notFound.js
    errorHandler.js
  controllers/
    tickets.js
```

`package.json` needs `"type": "module"` and three scripts:

```json
"scripts": {
  "start":   "node --env-file=.env app.js",
  "migrate": "node --env-file=.env migrate.js",
  "seed":    "node --env-file=.env seed.js"
}
```

Install `express`, `cors`, and `pg`. Add `.gitignore` with `node_modules/` and `.env`.

`.env`:

```
DATABASE_URL=postgres://<username>@localhost:5432/tickets
```

### 3. Create the database

```
createdb -U <username> tickets
```

### 4. Write and run the migration

`migrate.js` — create the `tickets` table using the schema above. Call `pool.end()` at the end or the script hangs.

```
npm run migrate
```

### 5. Write and run the seed

`seed.js` — insert at least 8 tickets covering a realistic spread: mix of statuses, priorities, and categories. Use parameterized queries.

If you'd rather not write ticket data by hand, paste the schema into any LLM and ask it to generate JSON — ask for as many tickets as you want, not just 8. Then read the JSON file in `seed.js` the same way Lab 8 read `movies.json`.

```
npm run seed
```

Confirm the rows landed:

```
psql tickets -c "SELECT id, title, status, priority FROM tickets"
```

### 6. Implement all five routes

Write `getAll` by hand to verify the database connection is working before generating the rest. Use your AI assistant to implement `getOne`, `create`, `update`, and `remove` — but review each controller before accepting it.

Checklist for each generated controller:

- SQL uses `$1`, `$2` — no string-interpolated user input
- `getOne` and `update` check `result.rows[0]` and return 404 if missing
- `remove` checks `result.rowCount === 0` and returns 404 if missing
- `create` uses `RETURNING *`, responds with `result.rows[0]` and status 201
- `update` uses `RETURNING *`, responds with `result.rows[0]`
- `remove` responds with 204 — `res.status(204).send()`

Test each route with your HTTP client before moving on to the next.

### 7. Add query-param filtering to `getAll`

`GET /tickets?status=open` and `GET /tickets?priority=critical` should filter independently and together.

Build the `conditions` and `params` arrays together:

```js
const conditions = []
const params = []

if (req.query.status) {
  params.push(req.query.status)
  conditions.push(`status = $${params.length}`)
}
// same pattern for priority

const where = conditions.length ? `WHERE ${conditions.join(' AND ')}` : ''
const result = await pool.query(`SELECT * FROM tickets ${where}`, params)
```

### 8. Add error handling

Wrap every controller in `try/catch`. On failure, return `{ error: message }` with an appropriate status code. Copy the pattern from `movie-api/` if you need a reminder.

---

## Verification

Start the server:

```
npm start
```

**React app:** Open `ticket-frontend/`. Confirm:
- The ticket list populates from the API
- Status and priority filters narrow the results
- Adding a ticket via the form creates it in the database and updates the list
- Editing a ticket persists the change
- Deleting a ticket removes it
- The status quick-action updates the ticket in place

**HTTP client sweep:**

- `GET /tickets` — all 8+ tickets
- `GET /tickets?status=open` — only open tickets
- `GET /tickets?priority=critical` — only critical tickets
- `GET /tickets?status=open&priority=high` — both filters active
- `GET /tickets/1` — single ticket object
- `GET /tickets/999` — `{ "error": "..." }` with 404
- `POST /tickets` with a full body — 201 + new ticket with generated `id`
- `PATCH /tickets/1` with a partial body — updated ticket
- `DELETE /tickets/1` — 204, no body
- `DELETE /tickets/999` — 404

---

## Showcase

**Stop building at 4:25.** The group demos at 4:45 — one route per person, instructor picks which.

Be ready to show:
- The React app with the ticket list and at least one filter working in the browser
- The same route live in your HTTP client
- The corresponding controller code

---

## Challenge 1: Stats Endpoint

Add `GET /tickets/stats`. It returns a count of tickets grouped by status:

```json
{
  "open": 3,
  "in_progress": 2,
  "resolved": 2,
  "closed": 1
}
```

Write a single SQL query using `GROUP BY`. Wire it as a new controller and route.

**Watch the route ordering** — `GET /tickets/stats` must be registered before `GET /tickets/:id`, or Express will match `"stats"` as an id parameter.

## Challenge 2: Full-Text Search

Add `GET /tickets/search?q=<term>`. It searches both `title` and `description` using `ILIKE`:

```sql
WHERE title ILIKE $1 OR description ILIKE $1
```

Register it before `/:id` for the same reason as above.
