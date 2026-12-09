# CINETORE

CINETORE is a static movie discovery website. It has a home page with a small selection of featured films, a genre browser, and individual pages with movie details and cast information.

## Features

- Search the featured movies on the home page by title.
- Browse the movie catalogue by genre. The selected genre is also reflected in the page URL.
- View movie descriptions, release years, ratings, directors, posters, and cast.
- Switch between dark and light themes. The theme choice is saved in the browser.
- Open a movie request form with basic name and release-year validation.

The catalogue and movie information are hard-coded in the HTML pages and `js/app.js`.

## Technology

- HTML, CSS, and vanilla JavaScript
- Bootstrap 3.4.1, jQuery 3.7.1, and Font Awesome 6.5.2, loaded from CDNs

There is no package manifest or build step. A browser with an internet connection is needed for the CDN libraries and remotely hosted movie posters.

## Run locally

You can open `index.html` directly in a browser. To serve the project locally instead, run a static web server from the project root. For example, with Python 3 on Windows:

```powershell
py -m http.server 5501
```

Then open <http://localhost:5501/>. The project also sets the VS Code Live Server port to `5501` in `.vscode/settings.json`; using that option requires the Live Server extension to be installed separately.

## Database

There is no database or backend configuration. Movie data is stored in the project files. The light/dark theme preference is the only setting saved in browser storage, using `localStorage`. Movie requests are not sent or persisted; submitting the form only shows a local confirmation.

## Tests

No automated test suite or test command is configured. Check the home-page search, genre filters, movie detail pages, theme toggle, and request form manually in a browser.

## Project layout

- `index.html`, `genre.html`, and the other root HTML files: home, genre, and movie detail pages
- `css/`: shared and page-specific styles
- `js/app.js`: movie catalogue and page interactions
- `images/`: favicon
- `imagesaces/`: locally stored cast photos

## Limitations

The Watch Now and Download controls do not perform playback or download a movie. Social links are placeholders. Many posters and all third-party libraries are loaded from external websites, so they may not display when offline or if those services change.
