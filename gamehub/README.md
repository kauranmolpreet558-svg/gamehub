# Game Hub (browser version)
Plain static site: everything is in `public/`. No server, no database; scores are saved on each player's device.

Run locally: `cd public` then `python -m http.server 8000`, open http://localhost:8000

Deploy on Render (free static site): push this folder to GitHub, then Render > New > Static Site, pick the repo,
Build Command: `echo ok`, Publish Directory: `public`.
