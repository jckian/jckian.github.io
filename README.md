# Yenhsing Cheng, Selected Work

Portfolio site of **Yenhsing Cheng (鄭硯興)**, licensed architect, Taipei / Los Angeles.
Selected work in architecture and design technology, 2022 to 2026.

**Live:** [cyenh.space](https://cyenh.space/) · [jckian.github.io](https://jckian.github.io/)

## About the site

Plain static HTML, CSS and JavaScript. No framework, no build step, no npm dependencies.
The home page is a single column feed of every project, scrolled or paged with the mouse wheel,
and each project has its own case page.

## Structure

| Path | What it is |
|---|---|
| `index.html` | Home page. The project feed, plus the inline arch / tech filter script |
| `v3.html` | Byte for byte copy of `index.html`, kept for older in-site links |
| `v3-work.html` | Case page template. Looks the project up from `?p=<id>` |
| `v3.js` | All project copy, image lists, ordering, categories and page behaviour |
| `v3.css` | The one stylesheet |
| `NEXA/` | The NEXA sub-site, served at `/NEXA/` |
| `images/` | Project stills, video, and a first frame poster for every clip |
| `assets/` | The downloadable portfolio PDF |

## Projects

| Project | Field | Year |
|---|---|---|
| Banqiao Station Entrance | Public / Practice | 2025 |
| Earthen | Climate / Housing | 2025 |
| VORO | Computational Design / Design Tech | 2026 |
| 1 House for All | Housing / Community | 2022 |
| HiYou | AI / Interactive Installation | 2026 |
| THRESHLD | Generative / Product / Flagship Store | 2026 |
| Orienteering | Memory / Landscape | 2022 |
| SCI-Arc Gala | Film / Installation | 2025 |
| DreamStudio | Generative AI / Game Design | 2022 |
| ThrowShade | Social App / Hackathon Build | 2026 |
| Archive | Early Experiments | Various |

## Running it locally

Any static file server will do. The pages fetch nothing at build time, but opening them
straight off the disk breaks relative paths in a few places, so serve the folder:

```
npx -y http-server -p 8000
```

Then open `http://localhost:8000`.

## Deployment

GitHub Pages, deploy from branch: `main`, root folder. A push to `main` is a release.

The same site is served from two repositories, [`jckian/jckian.github.io`](https://github.com/jckian/jckian.github.io)
for `jckian.github.io` and [`jckian/cyenh`](https://github.com/jckian/cyenh) for the custom domain
`cyenh.space`. Their tracked files are identical apart from `CNAME`, so both need the same push.

## Contact

Reach out through the about / contact link on the site.

---

© Yenhsing Cheng. Project work and images are not licensed for reuse.
