# How to add the next case study

**Where it goes:** one new `<article class="card project">` in `index.html`, inside `<section id="projects">`, above the "Capstone" card. Newest proof goes first.

**Steps (about 30 minutes):**

1. **Collect the proof first.** Repo link, 2–4 real numbers from a real run (tests passing, timings, eval score), one sentence on the hardest part. No number, no card.
2. **Copy the template below** into `index.html` and fill in the three beats: **problem** (one line a stranger understands), **what I did** (stack and approach), **what came of it** (the numbers as chips).
3. **Update the headline proof** if the new numbers beat the ones in `<ul class="proof-strip">` at the top.
4. **If `style.css` changed**, bump `?v=` on its `<link>` in every HTML file (phones cache the old CSS otherwise).
5. **Update `sitemap.xml`**: set `<lastmod>` of the home page to today.
6. **Check it locally:** `python -m http.server 8080`, open http://localhost:8080 on desktop and at 360 px wide, and click every link in the new card.
7. **Commit and push:** `git commit -m "Add <project> case study"` then `git push`. Check https://tousif9.github.io on my phone after about a minute.
8. **Ask my Claude Project** ("FlyRank Internship") to review the card in my voice, then post the link on LinkedIn.

## Card template (three beats)

```html
<article class="card project">
  <h3><a href="https://github.com/tousif9/REPO" target="_blank" rel="noopener noreferrer">PROJECT NAME</a></h3>
  <!-- Beat 1: the problem, in one sentence -->
  <p class="problem">WHAT PROBLEM THIS SOLVES, FOR WHOM.</p>
  <!-- Beat 3: what came of it, as numbers from a real run -->
  <ul class="chips" aria-label="Proof">
    <li><span class="num">NUMBER</span> WHAT IT MEASURES</li>
    <li><span class="num">NUMBER</span> WHAT IT MEASURES</li>
  </ul>
  <!-- Beat 2: what I did, plus the honest hardest part -->
  <details>
    <summary>How I built it and the hardest part</summary>
    <p><b>How I built it.</b> STACK AND APPROACH IN TWO SENTENCES.</p>
    <p><b>Hardest part.</b> WHAT BROKE, AND HOW I FIXED IT.</p>
  </details>
  <p class="repo">View the code on GitHub →</p>
</article>
```

## Next case (named)

**Embeddable Widget & Lead-Capture Platform**: https://github.com/tousif9/flyrank-capstone-widgetplatform

- **Problem:** a form on a customer's website has to accept input from anyone on the internet without breaking or being abused.
- **What I did:** FastAPI, PostgreSQL and a background worker in Docker; one `<script>` tag embeds the widget on any site.
- **What came of it (from the repo's EVIDENCE.md):** 6/6 acceptance probes passing on a clean CI runner, 53 tests, a burst cut off with 429 while other visitors still got through, geo lookup falling back from provider A to B to none, a failing email never blocking a submission.
- **Reminder:** calendar event "Add Widget Platform case study to tousif9.github.io", **Saturday 19 December 2026, 10:00**, plus a monthly "Portfolio: add my newest project" reminder on the first Saturday of every month.
