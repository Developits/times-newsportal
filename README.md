# Times News Portal

Times News Portal is a static front-end learning project that loads news categories and articles from the Programming Hero news API. The interface is built with HTML, Bootstrap 5, Font Awesome, and vanilla JavaScript.

## Features

- Fetches available news categories and renders a button for each one.
- Loads articles for the selected category.
- Shows the number of matching articles or an empty-state message.
- Renders article images, excerpts, author details, publication dates, and view counts.
- Displays full article text in a Bootstrap modal.
- Shows a loading spinner while category results are being requested.
- Includes a separate static page with JavaScript learning notes.

## Data source

The client requests these endpoints directly from the browser:

- `https://openapi.programming-hero.com/api/news/categories`
- `https://openapi.programming-hero.com/api/news/category/<category_id>`

## Project structure

- `index.html` — news interface and shared page layout.
- `blogs.html` — static JavaScript question-and-answer content.
- `js/category.js` — category retrieval and button rendering.
- `js/utilities.js` — article retrieval, result rendering, modals, and loading state.
- `img/author-img.jpg` — local navigation image.

There is no package manager or build step; `index.html` is the application entry point.

## Limitations

The application depends on the external API and does not implement request-error handling. API text and image URLs are inserted into generated markup without sanitization. The repository does not contain automated tests, deployment configuration, or a license.
