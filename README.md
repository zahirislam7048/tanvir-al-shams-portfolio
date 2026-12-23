# Ar. Tanvir Al Shams — portfolio website

Portfolio website of Ar. Tanvir Al Shams, Principal Architect, IN LINE Architects BD, Dhaka.

A static site with no build step: `index.html`, `data.js` and the project images in `img/`.

## Pages

The site switches pages with the part of the address after `#`:

- `#` home: hero, selected projects and the full project list
- `#projects`: all projects, filterable by type
- `#p-<project>`: one project, for example `#p-dreamway-lucentia`
- `#about`: bio, specializations, experience and credentials
- `#contact`: contact details and a form that opens WhatsApp

## Editing projects

Project names, locations, descriptions and images are in `data.js`:

- `window.PROJECTS` holds the projects that have pages.
- `window.MORE` holds the projects listed without images.

To add a project, put its images in `img/` and add an entry to `PROJECTS`.

## Running locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publishing with GitHub Pages

1. Open **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`.

GitHub Pages on a private repository needs a paid GitHub plan. On a free plan, make the repository public first.
