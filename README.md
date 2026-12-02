# Feuer website

Published at https://feuer-rs.github.io/ using GitHub Pages.

The Docusaurus source is maintained in
[feuer-rs/feuer/website](https://github.com/feuer-rs/feuer/tree/main/website).
This repository contains the publishing workflow.

## Publish

Open [Actions → Deploy website](https://github.com/feuer-rs/feuer-rs.github.io/actions/workflows/deploy.yml)
and choose **Run workflow**. The workflow builds the current `main` branch of
`feuer-rs/feuer` and deploys it using this repository's built-in `GITHUB_TOKEN`.
No deploy key or personal access token is required.

Pushing to this repository also triggers publishing. Pushing to `feuer-rs/feuer`
does not trigger publishing automatically.
