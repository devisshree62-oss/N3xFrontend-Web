# N3X Global Solutions — website front end

Static front end for the N3X website redesign ("REDESIGN (interaction pass)").
Plain HTML pages, each self-contained (styles and scripts inline). No build step.

## Pages
| File | Page |
|---|---|
| `index.html` | Home (3D hero, capability stack, services, products, contact) |
| `services.html` | Services |
| `about.html` | About |
| `blog.html` | Blog (arc card carousel) |
| `blog-zero-trust-aws.html`, `blog-langgraph-agents.html`, `blog-postgresql-performance.html` | Articles |
| `careers.html` | Work with us |
| `film.html` | The N3X film |

## Run locally
Open `index.html` in a browser, or serve the folder:

    npx serve .

## Libraries (loaded from CDN)
GSAP 3 + ScrollTrigger, Lenis smooth scroll, Three.js r128 (home hero only).
Fonts: Big Shoulders Display, Schibsted Grotesk, Space Mono (Google Fonts).

## Media
`media/` holds the product demo videos and the film poster.
The film itself (`media/film-1080.mp4`, `media/film-720.mp4`, ~50 MB) is not in this repo;
add those two files for `film.html` to play.
