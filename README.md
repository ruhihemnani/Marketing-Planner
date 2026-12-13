# Northstar Marketing Planner

Northstar turns a short business brief into a practical marketing plan: strategy, priority actions, a budget that adds up, a month-by-month calendar, and ways to measure progress.

It is built for small and midsize businesses that need a starting point they can review, print, and refine—not a generic template.

## What you get

Fill in the brief (about three minutes) and Northstar generates:

- **Strategy** — a recommended direction and positioning, written in advisory language
- **Priority actions** — specific next steps tailored to the offer, audience, and resources
- **Budget split** — channel and cost allocations (including staff and agency) that are scaled to the total you entered
- **Monthly calendar** — focus, tasks, and deliverables for every month of the plan
- **Measurement** — what to watch and how to adjust
- **Example message** — a sample of how the business might talk to customers
- **Assumptions** — what the plan is taking as given, so you can validate it

Plans are AI-generated. They are not live market research, and they should be reviewed before you spend money or time on them.

## How it works

1. You describe the business: what you sell, who you serve, where you sell, budget, duration, goals, market conditions, and strengths.
2. Optional details (current marketing, team, baselines, targets, website or competitors) make the plan more specific.
3. A server-side function sends that brief to [Groq](https://groq.com) and returns structured JSON.
4. The app renders the roadmap in the browser. Nothing is saved; print or save as PDF if you want a copy.

The API key never goes in the browser. Opening `index.html` as a file will not generate a plan—you need the local server or a hosted deploy.

## Run locally

You need **Python 3** (no extra packages) and a **Groq API key**.

1. Clone this repository and open this folder.
2. Create a `.env` file (git-ignored) with:

   ```
   GROQ_API_KEY=your_key_here
   ```

   `GROQ_MODEL` is optional. If you omit it, the app uses `openai/gpt-oss-120b`.
3. Start the server:

   ```bash
   python3 server.py
   ```

4. Open [http://localhost:8765](http://localhost:8765).

The server listens on localhost only. The business brief is sent to Groq to generate the plan—do not enter information you do not want shared with the provider.

## Deploy on Netlify

The repo includes a Netlify Function (`/api/plan`) and a build script that copies only the public web files (`index.html`, `app.js`, `style.css`) into `dist`.

1. Push the project to GitHub. Do **not** commit `.env`.
2. Import the repository in Netlify. If this folder is the repo root, `netlify.toml` is picked up automatically. If it lives in a subfolder, set that folder as the base directory.
3. Set `GROQ_API_KEY` in Netlify environment variables (Functions scope, if available). Optionally set `GROQ_MODEL`.
4. Deploy. Do not put the key in `netlify.toml` or any browser file.

Local `python3 server.py` and the Netlify function are separate backends. On Netlify, long calendars are generated in chunks of up to six months so they stay within function time limits. Longer plans take longer and use more API quota.

A public site lets anyone spend your Groq quota. Add authentication or rate limiting, and watch usage, before you share it widely.

## Project layout

| Path | Role |
| --- | --- |
| `index.html`, `style.css`, `app.js` | The planner UI |
| `server.py` | Local Python server and plan API |
| `netlify/functions/` | Hosted `/api/plan` function |
| `scripts/build.mjs` | Copies public files into `dist` for Netlify |

## Notes

- Duration is limited to 120 months.
- Budget amounts are calculated from the model’s percentages and rounded so they sum to the total you entered.
- The timeline and calendar come from the model and should be checked for feasibility.
- There is no account system and no stored history of plans.
- Public production use needs a real host, secret management, and access controls—this local server is not that.
