# Lab 2: JavaScript, Part 1
**Duration:** 60 minutes

## Starting Point

You have `movie-frontend/` from Lab 1. The backend project does not exist yet. All work in this lab happens in a new sibling folder, `movie-api/`, which sits next to `movie-frontend/` in your workspace — never inside it.

## Objective

`movie-api/` is initialized as a Node project and contains a `data.js` module exporting the movie dataset and four utility functions: a filter, a sort, a label mapper, and a JSON round-trip script.

## Exercises

### 1. Set up the project

From your workspace directory (the same level as `movie-frontend/`):

```
mkdir movie-api
cd movie-api
npm init -y
```

Open `package.json` and add `"type": "module"` to the top-level object:

```json
{
  "name": "movie-api",
  "version": "1.0.0",
  "type": "module"
}
```

This one line tells Node to treat every `.js` file in this project as an ES module. Without it, `import`/`export` throws a `SyntaxError` — not a warning, an immediate crash.

### 2. Create the movie data file

Create `data.js` inside `movie-api/` with the following content. This file is provided — copy it exactly:

```js
export const movies = [
  { id: 1,  title: 'Chunnel',                    genre: 'Action',   year: 1994, rating: 7.2, watched: true  },
  { id: 2,  title: 'Sack Lunch',                 genre: 'Comedy',   year: 1993, rating: 8.4, watched: false },
  { id: 3,  title: 'Blimp',                      genre: 'Drama',    year: 1992, rating: 5.8, watched: true  },
  { id: 4,  title: 'Prognosis Negative',         genre: 'Drama',    year: 1991, rating: 6.9, watched: false },
  { id: 5,  title: 'Blame It on the Rain',       genre: 'Sci-Fi',   year: 1989, rating: 9.1, watched: true  },
  { id: 6,  title: 'Death Blow',                 genre: 'Action',   year: 1995, rating: 8.7, watched: false },
  { id: 7,  title: 'Checkmate',                  genre: 'Thriller', year: 1994, rating: 7.5, watched: true  },
  { id: 8,  title: 'The Other Side of Darkness', genre: 'Drama',    year: 1990, rating: 4.2, watched: false },
  { id: 9,  title: 'Rochelle, Rochelle',         genre: 'Drama',    year: 1991, rating: 8.9, watched: true  },
  { id: 10, title: 'Cry, Cry Again',             genre: 'Thriller', year: 1992, rating: 6.3, watched: false },
]
```

### 3. Filter function

Add a `filterMovies` function to `data.js` and export it as a named export.

Signature: `filterMovies(movies, genre, watched)`. Both `genre` and `watched` are optional — if a caller omits them, they must not affect the result. Use `Array.filter`. Do not mutate the input array.

Hint: in JavaScript, an omitted argument arrives as `undefined`. Check whether each optional parameter was provided before applying it as a condition.

### 4. Sort function

Add a `sortByRating` function to `data.js` and export it as a named export.

It accepts a movie array and returns a new array sorted by `rating` descending. Use `Array.toSorted` — it returns a new sorted array and never mutates the original, so no copy is needed first.

The comparator covered in the chapter: `b.rating - a.rating` produces descending order.

### 5. Label mapper

Add an `addLabel` function to `data.js` and export it as a named export.

It accepts a movie array and returns a new array where each movie object has an added `label` field — a string like `"Chunnel (1994)"`. Use `Array.map`. Each returned object should carry all the original fields plus `label`.

### 6. JSON round-trip

Create `json-test.js` in `movie-api/`. The script should:

1. Import `movies` from `'./data.js'`
2. Serialize the array with `JSON.stringify` (use two-space indentation) and log the result
3. Parse the string back with `JSON.parse` and log the parsed value
4. Log whether the parsed array is the same reference as the original using `===`

Run it:

```
node json-test.js
```

The reference check prints `false` — parsing always produces a new value in memory.

## Verification

Create `test.js` in `movie-api/`:

```js
import { movies, filterMovies, sortByRating, addLabel } from './data.js'

console.log('filter by Action:',  filterMovies(movies, 'Action').map(m => m.title))
console.log('filter unwatched:',  filterMovies(movies, undefined, false).map(m => m.title))
console.log('top rated:',         sortByRating(movies)[0].title)
console.log('label sample:',      addLabel(movies)[0].label)
```

Run it:

```
node test.js
```

Expected output:

```
filter by Action: [ 'Chunnel', 'Death Blow' ]
filter unwatched: [ 'Sack Lunch', 'Prognosis Negative', 'Death Blow', 'The Other Side of Darkness', 'Cry, Cry Again' ]
top rated: Blame It on the Rain
label sample: Chunnel (1994)
```

## Challenge

Extend `sortByRating` into a general `sortMovies(movies, key, direction)` that also accepts `'year'` as a sort key and `'asc'` or `'desc'` as a direction. The comparator pattern is identical — only the property name and sign change.
