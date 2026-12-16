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

## Added so far

| Date | Case | How it went |
| --- | --- | --- |
| 16 Dec 2026 | Embeddable Widget & Lead-Capture Platform | Added the same day this note was written: I gave this file to my Claude Project, it followed the steps and the card went live after one review. |

## Next case (named)

**AI Decision Flow**: https://github.com/tousif9/ai-decision-flow

- **Problem:** people want to chain AI yes/no decisions into a workflow, and a flaky model or a missing key must not leave a run stuck or half-done.
- **What I did:** Next.js with React Flow for the visual editor, Inngest for durable step-by-step runs, a strict schema check on every model answer with one repair attempt.
- **What came of it (from the repo README):** 35 tests, a missing API key fails at once with no retry, an unreachable model is retried 3 times and then the run fails cleanly, with logs and history per run.
- **Reminder:** calendar event "Add AI Decision Flow case study to tousif9.github.io", **Saturday 19 December 2026, 10:00**, plus the monthly "Portfolio: add my newest project" reminder on the first Saturday of every month (from 2 January 2027).
