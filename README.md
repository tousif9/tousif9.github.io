# tousif9.github.io

Source of my portfolio site, live at **https://tousif9.github.io**.

Plain HTML, CSS and a little JavaScript, hosted free on GitHub Pages. No framework and no build step: every push to `main` is live within a minute or two.

## What's in it

| File | What it does |
|---|---|
| `index.html` | The home page: my claim, booking and message buttons, links to LinkedIn, GitHub and my CV, my projects, my writing and the contact form |
| `style.css` | All the styling for every page: my identity kit colours and fonts, layout, buttons, project cards and post text |
| `posts/how-my-contact-form-works.html` | How the contact form works: what a backend is and how a message travels from the page to my inbox |
| `posts/how-dns-works.html` | My first post: how DNS turns a web address into a server, and what a CNAME record is |
| `cv/Tousif-Akhand-CV.pdf` | My CV |
| `assets/` | My logo, favicons and the image shown when the site is shared |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without running its Jekyll build |

## The one live feature: a contact form

The form on the home page sends messages to my inbox through [Web3Forms](https://web3forms.com) (free plan, 250 messages a month). The page stays static. The browser posts the form as JSON to `https://api.web3forms.com/submit`, Web3Forms emails it to me and my script shows the result without a reload. Without JavaScript the form still works as a normal HTML form post.

The `access_key` in the HTML is public by design: it can only deliver messages to my inbox. How the data flows, step by step, is in [the post about it](posts/how-my-contact-form-works.html).
