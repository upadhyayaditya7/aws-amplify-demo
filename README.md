# aws-amplify-demo

A two-file static page — **Web Hosting Deployment Lab** — designed as a quick first
deploy for AWS Amplify Hosting. No build step, no framework, no SDK calls; it exists
to show the simplest possible Amplify pipeline.

## What it does

- `index.html` — a single page with a heading and a welcome line.
- `styles.css` — a purple-to-teal gradient background with the content centered.

That's the whole app. The value of the repo is the deployment workflow, not the code.

## View locally

There are no dependencies and no build step:

```bash
# any static server, or…
python -m http.server 8000
# → http://localhost:8000
```

…or just open `index.html` in a browser.

## Deploy with AWS Amplify Hosting

**Option 1 — Amplify console (recommended for a lab like this):**

1. Sign in to the AWS Amplify console and choose **Host web app**.
2. Pick **GitHub** as the source and authorize the connection.
3. Select this repo and the `main` branch.
4. For build settings, Amplify will auto-detect it as a static site with no build —
   accept the defaults (binary-deploy vs. `amplify.yml` starting at the base
   directory).
5. Start the deploy. The **Building** stage takes seconds since there's nothing to
   build, then you get a hosted `https://main.<app-id>.amplifyapp.com` URL.
6. Any push to `main` redeployments automatically — that's the CI/CD part Amplify
   Hosting gives you for free.

**Option 2 — Amplify CLI:**

```bash
npm install -g @aws-amplify/cli
amplify configure      # one-time AWS credential setup
amplify init           # choose an app name, then "Hosting" later
amplify add hosting    # pick "Continuous deployment (Git-based)"
amplify publish
```

## Files

- `index.html` — the page.
- `styles.css` — the styling.
- `.gitignore` — OS files, VS Code settings, build/node folders.
- `LICENSE` — MIT.

## Building on this

The natural next steps for a real amplifyable app: install the Amplify JS libraries,
`amplify add auth` for Cognito sign-in, `amplify add api` for a backend, and commit
`amplify/backend` so the backend deploys from Git alongside the UI.

## License

MIT.
