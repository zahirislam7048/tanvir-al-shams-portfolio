# Ar. Tanvir Al Shams — portfolio website

Portfolio website of Ar. Tanvir Al Shams, Principal Architect, IN LINE Architects BD, Dhaka.

A static site with no build step: `index.html`, `data.js` and the project images in `img/`.

## Pages

The site switches pages with the part of the address after `#`:

- `#` home: every project in one long list, with its pictogram, name, location and image
- `#residential`, `#resorts`, `#vacation-houses`, `#interiors`, `#mixed-use`: the list filtered by type
- `#p-<project>`: one project, for example `#p-dreamway-lucentia`. Clicking a project in the list zooms its image into this page. The data stays fixed on the left; the images and description scroll sideways on the right with the mouse wheel or arrow keys. Phones show the same content top to bottom.
- `#about`, `#experience`, `#studio`: background pages, also in the menu behind the three-line button
- `#contact`: contact details and a form that opens WhatsApp

The search box at the top filters the list by name, location or type. The footer's Email, Office, Phone and Social sections open with `+`.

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

## Hosting on cPanel (Namecheap) with Git Version Control

1. In cPanel, open **Terminal** and run `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""`, then `cat ~/.ssh/id_ed25519.pub`.
2. On GitHub, open this repository's **Settings → Deploy keys → Add deploy key**, paste the key and leave write access off.
3. Back in the cPanel Terminal, run `ssh -T git@github.com` once and answer `yes`.
4. In cPanel, open **Git Version Control → Create**. Clone URL: `git@github.com:zahirislam7048/tanvir-al-shams-portfolio.git`. Repository path: `repositories/tanvir-al-shams-portfolio`.
5. In cPanel **Domains**, create the subdomain (or edit it) with its document root set to `repositories/tanvir-al-shams-portfolio`.
6. After each push to GitHub, open **Git Version Control → Manage → Pull or Deploy → Update from Remote**.

Alternatively, keep the subdomain's own document root (`/home/zisplvub/tanvir.zahirislam.com`) and use **Pull or Deploy → Deploy HEAD Commit**: `.cpanel.yml` copies `index.html`, `data.js`, `.htaccess` and `img/` there. If the document root is elsewhere, change `DEPLOYPATH` in `.cpanel.yml`.

The `.htaccess` file hides the `.git` folder and this README from visitors.
