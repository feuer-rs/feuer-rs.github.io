# Feuer website

Published at https://feuer-rs.github.io/ using GitHub Pages.

The Docusaurus source is maintained in
[feuer-rs/feuer/website](https://github.com/feuer-rs/feuer/tree/website/website)
on the `website` branch.
This repository contains the publishing workflow.

## Publish

Pushes to the `website` branch of `feuer-rs/feuer` that change `website/`
dispatch the publishing workflow automatically.

You can also trigger a deployment manually: open
[Actions → Deploy website](https://github.com/feuer-rs/feuer-rs.github.io/actions/workflows/deploy.yml)
and choose **Run workflow**. The workflow builds the `website` branch of
`feuer-rs/feuer` and deploys it using this repository's built-in `GITHUB_TOKEN`.
No deploy key or personal access token is required.

Pushing to this repository also triggers publishing.
