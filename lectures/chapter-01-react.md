# Chapter 1: React

## Overview

React is a UI library for building component trees. Each component is a JavaScript function that returns JSX — the HTML-looking syntax embedded directly in the file. You won't write React in this course; the AI coding assistant generates the frontend. This lecture exists so you can read that generated code, understand where data lives, and see the UI your API will serve.

---

## The Component Model

A React component is a function with a capitalized name that returns JSX.

```jsx
function MovieCard({ title, year }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <p>{year}</p>
    </div>
  )
}
```

JSX looks like HTML but it is XML-strict, not HTML-forgiving. Every tag must be closed (`<img />`, not `<img>`). Attributes use camelCase (`className`, not `class`). A component must return a single root element — wrap siblings in `<>...</>` if needed.

---

## Props

Props are the arguments a parent passes to a child. Destructure them in the function signature — this is the form you will see in every generated component.

```jsx
// Parent
<MovieCard title="Chunnel" year={1994} watched={false} />

// Child
function MovieCard({ title, year, watched }) {
  return <div>{title} ({year})</div>
}
```

Props flow one direction: parent to child. A child cannot modify props.

---

## State with `useState`

`useState` returns a `[value, setter]` pair. Always destructure it.

```jsx
import { useState } from 'react'

function MovieList() {
  const [movies, setMovies] = useState([])
  const [genre, setGenre] = useState('all')

  setMovies(newMovies)  // triggers a re-render
  movies.push(...)      // does NOT trigger a re-render — React never sees it
}
```

**Where state lives.** Put state in the nearest common ancestor that needs it. If two sibling components both need the movie list, the list lives in their parent — not in either sibling.

---

## Side Effects with `useEffect`

`useEffect` runs side effects after render. The dependency array controls when.

```jsx
import { useEffect } from 'react'

useEffect(() => { /* runs after every render */ })

useEffect(() => { /* runs once on mount — this is where fetch() calls go */ }, [])

useEffect(() => { /* runs when `genre` changes */ }, [genre])
```

`useEffect` callbacks cannot be `async`. Define an inner async function and call it immediately:

```jsx
useEffect(() => {
  const load = async () => {
    const res = await fetch('/api/movies')
    const data = await res.json()
    setMovies(data)
  }
  load()
}, [])
```

---

## Flow Control in JSX

JSX cannot contain statements (`if`, `for`) — only expressions. Use `Array.map()` for lists and the ternary operator for conditional rendering.

```jsx
function MovieList({ movies, loading }) {
  return (
    <div>
      {loading ? (
        <p>Loading...</p>
      ) : (
        <ul>
          {movies.map(movie => (
            <li key={movie.id}>{movie.title}</li>
          ))}
        </ul>
      )}
    </div>
  )
}
```

`key` is required on every element in a mapped list. Use a stable unique id — never the array index if the list can be reordered or filtered.

---

## Routing with react-router

```jsx
import { BrowserRouter, Routes, Route, Link, useNavigate } from 'react-router-dom'

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Movies</Link>
      </nav>
      <Routes>
        <Route path="/" element={<MovieList />} />
        <Route path="/movies/:id" element={<MovieDetail />} />
      </Routes>
    </BrowserRouter>
  )
}

function MovieDetail() {
  const navigate = useNavigate()
  return <button onClick={() => navigate('/')}>Back</button>
}
```

`BrowserRouter` wraps the entire app. `Routes` renders the first matching `Route`. `Link` renders an `<a>` without a full page reload. `useNavigate` returns a function for programmatic navigation.

---

## The Fetch Pattern

The complete shape of a data-loading component — this is what the lab will eventually wire to your Express API:

```jsx
function MovieList() {
  const [movies, setMovies] = useState([])

  useEffect(() => {
    const load = async () => {
      const res = await fetch('http://localhost:3001/movies')
      const data = await res.json()
      setMovies(data)
    }
    load()
  }, [])

  return (
    <ul>
      {movies.map(movie => (
        <li key={movie.id}>{movie.title}</li>
      ))}
    </ul>
  )
}
```

---

## Gotchas

- **JSX is not HTML.** `className` not `class`, `htmlFor` not `for`. Every tag must be self-closed if it has no children (`<br />`, `<input />`). One wrong attribute name throws a build error.

- **State updates are asynchronous.** The new value is not available on the next line after calling the setter:
  ```jsx
  setMovies(newList)
  console.log(movies)  // still the old value — re-render hasn't happened yet
  ```

- **`useEffect` with no dependency array runs after every render.** An empty array `[]` means mount only. These are different behaviors with the same-looking syntax:
  ```jsx
  useEffect(() => { fetch(...) })     // runs on every render — probably a bug
  useEffect(() => { fetch(...) }, []) // runs once on mount — what you want
  ```

- **`useEffect` callbacks cannot be `async`.** This silently misbehaves:
  ```jsx
  // Wrong
  useEffect(async () => { const data = await fetch(...) }, [])

  // Correct
  useEffect(() => {
    const load = async () => { const data = await fetch(...) }
    load()
  }, [])
  ```

---

## Quick Reference

**`useState`**
```jsx
const [value, setValue] = useState(initialValue)
```

**`useEffect` — three forms**
```jsx
useEffect(() => { /* every render   */ })
useEffect(() => { /* mount only     */ }, [])
useEffect(() => { /* dep changes    */ }, [dep])
```

**Fetch inside `useEffect`**
```jsx
useEffect(() => {
  const load = async () => {
    const res = await fetch(url)
    const data = await res.json()
    setState(data)
  }
  load()
}, [])
```

**react-router**
```jsx
// Wrap the app
<BrowserRouter>
  <Routes>
    <Route path="/"      element={<List />}   />
    <Route path="/:id"   element={<Detail />} />
  </Routes>
</BrowserRouter>

// Navigation
<Link to="/path">label</Link>           // anchor — no page reload
const navigate = useNavigate()          // hook
navigate('/path')                       // call it
```

---

## Coming Up

In Lab 1, the AI assistant generates the complete Movie Watchlist UI. Walk the component tree and identify: which component owns the movie list state, where a real `fetch()` call would go, and what props pass between components.
