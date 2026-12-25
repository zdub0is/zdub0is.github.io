# zdubois.dev

Gwendelyn Du Bois's portfolio site. Plain HTML, CSS and a few lines of JavaScript, so there's no build step: what's in the repo is what GitHub Pages serves.

- `index.html`: the whole site, one page with sections.
- `assets/css/site.css`: styles. Light and dark themes follow the visitor's system setting, and the header button lets them pick one.
- `assets/js/site.js`: the theme button, the mobile menu and the footer year. The page works without it.
- `404.html`: shown for any missing page.
- `CNAME`: tells GitHub Pages to serve the site at zdubois.dev.

## Preview locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Add a project

Copy one `<article class="project">` block in the Projects section of `index.html`, change the text and links, and put any screenshot in `assets/img/`.

The 2023 React version of this site is in the history of the `master` branch.
