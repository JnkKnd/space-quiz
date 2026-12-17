# Space Exploration Quiz

A Japanese-language space exploration quiz with 10 multiple-choice questions,
answer explanations, a 50:50 hint for each question, progress tracking, and
score-based results. It supports keyboard controls, light and dark themes, and
reduced motion.

The entire app is in `index.html`, with inline CSS and vanilla JavaScript.
There are no dependencies, build steps, external assets, or backend services.

## Run locally

Open `index.html` directly in a modern browser. The quiz works offline; no
installation or local server is required.

Alternatively, with Python installed, run this command from the repository root:

```sh
python -m http.server 8000
```

Open <http://localhost:8000> and stop the server with Ctrl+C.

Click an answer or press **1–4**. Use **Tab** and **Shift+Tab** to navigate buttons,
and **Enter** or **Space** to activate them. After answering, advance with the
Next button; replay from the results screen to reset the quiz.

## GitHub Pages

The workflow in `.github/workflows/deploy-pages.yml` runs only after a push to
`main`, the repository's current default branch, including a merged pull request.
It copies only `index.html` into the Pages artifact and deploys that artifact.
No site build is needed. Feature-branch pushes and pull requests do not deploy,
and there is no manual deployment trigger.

Before merging the deployment pull request, a repository administrator should:

1. Open **Settings → Pages → Build and deployment** and set **Source** to
   **GitHub Actions**.
2. Ensure **Settings → Actions → General** allows GitHub Actions and the
   `actions/checkout`, `actions/configure-pages`, `actions/upload-pages-artifact`,
   and `actions/deploy-pages` actions.
3. If the `github-pages` environment has deployment branch restrictions, allow
   `main`. Add required reviewers if each deployment should wait for approval.

The deployment job requests `contents: read`, `pages: write`, and
`id-token: write` for the automatic `GITHUB_TOKEN`. No personal access token or
repository secret is needed. Organization policies must permit these permissions
and actions; a repository-wide read/write token default is not required.

After an approved merge and a successful workflow run, the expected site address
is <https://jnkknd.github.io/space-quiz/>. The workflow's `github-pages`
environment also shows the deployed URL.

Adding this workflow does not itself enable Pages. If the default branch is
renamed, update the workflow's branch filter and any environment restrictions.
If the app later gains separate assets or a build step, update the staging step
to include the complete site output.
