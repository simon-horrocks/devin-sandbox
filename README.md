# devin-sandbox
Test repo for Cognition interviews

## MEDDIC Deal Scorecard

A single-page web app (`index.html`, plain HTML/JavaScript, no backend) for scoring a sales deal against the MEDDIC framework.

- Enter a deal name, then score each element — Metrics, Economic Buyer, Decision Criteria, Decision Process, Identify Pain, Champion — from 1 to 5, with optional notes.
- The overall deal health score (0–100) maps the average element score onto 0–100 (all 1s = 0, all 5s = 100), colour-coded **green** (70+), **amber** (40–69) or **red** (below 40).
- The weakest elements list shows every element tied for the lowest score plus any element scored 2 or below, with its notes.
- Entries are saved in the browser's `localStorage`, so they survive a page reload. Use **Reset scorecard** to clear them.

### Running it

Open `index.html` directly in any modern browser — no install or build step needed.

Or serve it locally and open http://localhost:8000:

```sh
python3 -m http.server 8000
```
