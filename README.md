# TechLib — Static Book Catalogue Prototype

TechLib is a single-page browser prototype for browsing a small sample catalogue of computer-science and data-science topics.

## Run locally

Open `index.html` in a browser, or serve the repository with a local HTTP server:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Project files

- `index.html` — standard entrypoint for local use and static hosting.
- `libray.html` — original page retained under its existing filename.
- `README.md` — setup notes and prototype limitations.

## Current behavior

- The page displays a sample book catalogue.
- Selecting a sample book opens an in-page reader populated from JavaScript data embedded in the HTML.
- Category buttons only change their active visual state.
- The search button currently displays the entered query in an alert; it does not filter the catalogue.

## Limitations

This is a front-end demonstration, not a complete digital library.

- There is no backend, database, user account system, payment flow, or protected book delivery.
- The reader content is sample text embedded in the page.
- Font Awesome icons are loaded from cdnjs, and the hero background is loaded from Unsplash, so those visual assets require an internet connection.
- The page uses static HTML/CSS/JavaScript and has no build step or package dependencies.
- No automated tests are configured.

Do not treat the search alert or sample reader as a working catalogue service.
