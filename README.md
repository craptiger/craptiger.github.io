# craptiger.github.io

Publisher site for **Craptiger**, served by GitHub Pages at <https://craptiger.github.io/>.

Hand-written static HTML with one shared stylesheet. No JavaScript, build step, external fonts, analytics, trackers, CDNs or cookies.

## Structure

```
/
├── index.html                              Craptiger homepage and list of apps
├── 404.html                                Not-found page
├── .nojekyll                               Serve files as-is (no Jekyll processing)
├── assets/
│   └── site.css                            Shared styles (mobile first, light/dark)
└── table-tennis-scorer/
    ├── index.html                          App page
    ├── help/index.html                     User guide (placeholder)
    ├── privacy/index.html                  Privacy policy
    └── support/index.html                  Support and contact
```

## Adding another app

1. Create `/<app-slug>/index.html` (copy `table-tennis-scorer/index.html` as a starting point) plus `privacy/`, `support/` and `help/` subfolders as needed.
2. Add an entry to the app list on `/index.html`.
3. Add links in the shared header/footer if appropriate (they are repeated in each page).

All links are root-relative (`/…`), so pages work at any depth, including `404.html`.
