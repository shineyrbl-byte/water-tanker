# Water Tanker

The tanker comes once a week, and the pipes were joined by somebody with their eyes closed.

**Play it: https://shineyrbl-byte.github.io/water-tanker/**

![Water Tanker](screenshot.png)

## How to play

Tap a pipe to turn it. Join all the pipes so that water reaches every bucket and nothing leaks. With a keyboard, move with the arrow keys and turn with the space bar. Twelve lanes, and a plumber who helps when you ask.

## How it works

Each lane starts as a random tree of pipes that reaches every square, so there is always an answer. Then every pipe is turned at random. The water spreads outwards from the tanker one square at a time, and a pipe leaks where its neighbour does not point back.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
