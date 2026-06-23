# Lab 1: React Orientation
**Duration:** 45 minutes

## Starting Point

No code exists yet. This is the beginning of the project. You need `node` and `npm` installed, and an AI coding assistant (Claude, Copilot, or similar) ready to accept a prompt.

## Objective

The AI coding assistant generates a complete Movie Watchlist React app. You read and orient to the generated code — you are not writing any React today. By the end of this lab you have a running UI and can answer questions about where data lives, where a real API call would go, and how props flow between components.

## Exercises

### 1. Scaffold the React app

Pick a workspace directory anywhere you like, create the React project in it:

```
npm create vite@latest movie-frontend -- --template react
cd movie-frontend
npm install
npm install react-router-dom
```

Open the project in your editor. Leave the dev server stopped for now — you'll start it after generation.

### 2. Generate the UI with your AI coding assistant

Open your AI coding assistant and paste the following prompt exactly. Do not modify it.

---

**Prompt to copy:**

```
Generate a React Movie Watchlist application using plain JavaScript (no TypeScript).
Use Vite's default React project structure as the starting point.

Requirements:
- React Router v6 for routing (react-router-dom is already installed)
- A single route at "/" that renders a MovieList view
- Movie data shape: { id, title, genre, year, rating, watched }
  - id: number
  - title: string
  - genre: string (values include: Drama, Comedy, Action, Thriller, Sci-Fi)
  - year: number
  - rating: number (1–10)
  - watched: boolean
- Hardcode at least 8 movies directly in the component or a data file — no API calls
- Display each movie as a card showing: title, genre, year, rating (e.g. "8.2 / 10"), and watched status (e.g. a badge or label)
- A genre filter above the list — a set of buttons or a <select> — that filters the displayed movies by genre. Include an "All" option to clear the filter.
- A form to add a new movie (inline above the list or in a simple modal). Fields: title, genre, year, rating. Submitting adds it to the list with a generated id and watched: false.
- Each card has an Edit button that opens the card's fields for editing (inline or modal). Saving updates the movie in the list.
- Each card has a Delete button that removes the movie from the list.
- Each card has a "Mark watched" / "Mark unwatched" toggle that flips the watched field.
- Break the UI into small, focused components: App, MovieList, MovieCard, MovieForm, GenreFilter at minimum
- State (the movie array, the active genre filter) lives in the nearest common ancestor that needs it
- Use useState for local state and useEffect where appropriate
- Write all styles in a single file: src/site.css — no Tailwind, no Bootstrap, no CSS modules, no styled-components
- Import site.css once in main.jsx or App.jsx
- No TypeScript. Plain .jsx files only.
- Clean, readable JSX. No inline styles except where unavoidable.
```

---

After the assistant finishes, copy the generated files into your `movie-watchlist/src/` directory, replacing the Vite defaults. Make sure `site.css` lands at `src/site.css`.

### 3. Run the app

```
npm run dev
```

Open the URL the dev server prints (typically `http://localhost:5173`). Confirm the movie list renders and the genre filter works.

### 4. Read the generated code

Work through the generated files — do not skip this step. For each component file, trace:

- What state does this component declare with `useState`?
- What props does it receive? Where are those props passed from?
- Is there a `useEffect`? If so, what triggers it?

Be ready to answer:

1. **Which component owns the movie list state?** Find the `useState([])` call that holds the movie array.
2. **Where would `fetch()` calls go if this app were talking to a real API?** Identify where the initial load, add, update, and delete operations would each call the API. They don't all go in the same place.
3. **What props flow from `MovieList` to `MovieCard`?** Read the JSX in `MovieList` — what does it pass down, and where does `MovieCard` use each one?

## Verification

The dev server is running with no console errors. Confirm:

- The movie list renders all hardcoded movies
- The genre filter narrows the list; "All" restores it
- Adding a movie through the form appends it to the list
- Editing a movie updates its card in place
- Deleting a movie removes it from the list
- The watched toggle flips the badge or label on the card

The instructor will ask the three questions from Exercise 4. Have your answers ready.
