# tousif9.github.io

Source of my portfolio site, live at **https://tousif9.github.io**.

Plain HTML, CSS and a little JavaScript, hosted free on GitHub Pages. No framework and no build step: every push to `main` is live within a minute or two.

## Adding the next project

The steps and a copy-paste card template are in [ADD-A-CASE.md](ADD-A-CASE.md). The latest card added is the Embeddable Widget & Lead-Capture Platform; next up is AI Decision Flow.

## What's in it

| File | What it does |
|---|---|
| `index.html` | The home page: my claim, booking and message buttons, links to LinkedIn, GitHub and my CV, my projects, my writing and the contact form |
| `style.css` | All the styling for every page: my identity kit colours and fonts, layout, buttons, project cards and post text |
| `posts/how-my-contact-form-works.html` | How the contact form works: what a backend is and how a message travels from the page to my inbox |
| `posts/how-dns-works.html` | My first post: how DNS turns a web address into a server, and what a CNAME record is |
| `cv/Tousif-Akhand-CV.pdf` | My CV |
| `404.html` | The page GitHub Pages shows for any address that doesn't exist, with links back home |
| `robots.txt`, `sitemap.xml` | Tell search engines they may crawl the site and which pages exist |
| `assets/` | My logo, favicons, the 1200 × 630 share image and the self-hosted fonts (`assets/fonts/`, SIL Open Font License) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without running its Jekyll build |

## The one live feature: a contact form

The form on the home page sends messages to my inbox through [Web3Forms](https://web3forms.com) (free plan, 250 messages a month). The page stays static. The browser posts the form as JSON to `https://api.web3forms.com/submit`, Web3Forms emails it to me and my script shows the result without a reload. Without JavaScript the form still works as a normal HTML form post.

The `access_key` in the HTML is public by design: it can only deliver messages to my inbox. How the data flows, step by step, is in [the post about it](posts/how-my-contact-form-works.html).

## Hardening (Checkpoint 2)

I tried to break the site on purpose: blank and garbage form input, double submits, a failing form service, unknown addresses, 280 px screens and a slow network. The form now trims and checks every field before sending and tells the visitor exactly what to fix. There's a custom 404 page, and the fonts are served from this site, so nothing from another server blocks the first paint (PageSpeed mobile: first paint 1.5 s → 0.9 s, 100 in every category).

**Known limitations:** without JavaScript, the form sends but leaves the site for Web3Forms' own page; there's no captcha (Web3Forms filters spam); it isn't tested in Safari or Firefox yet; and GitHub Pages' 10-minute cache can't be changed, so I bump the stylesheet's `?v=` on every update.
