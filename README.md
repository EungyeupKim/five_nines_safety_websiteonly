# Five-Nines Bench — website

The published site for Five-Nines Bench: a leaderboard of how reliably
language models avoid harmful responses on real user prompts, and the
accompanying blog post.

- `index.html` — leaderboard, evaluation efficiency, method, failure explorer
- `blog.html` — the write-up
- `data.js`, `embed_map.js`, `excerpts.js`, `examples.js` — the data the pages read
- `figures/` — figures used by the blog post

Open `index.html` directly in a browser, or serve the folder:

    python3 -m http.server 8000

This repo holds only the published site. The pipeline that produces the
data lives in the `five_nines_safety` repo.
