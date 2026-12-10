# aporinox.github.io

This repository publishes my [personal website](https://aporinox.github.io) on GitHub Pages and keeps its comments.
It holds no site code or content, only the workflow that builds and deploys the site.

## How it works

Three repositories work together:

| Repository | Visibility | Role |
|---|---|---|
| [`aporinox/astrolabe`](https://github.com/aporinox/astrolabe) | public | Site code (Astrolabe) |
| `aporinox/astrolabe-content` | private | Posts, pages and settings |
| `aporinox/aporinox.github.io` (this one) | public | Build and deploy workflow and comments |

The **Build and deploy** workflow:

1. checks out the code and the content side by side,
2. builds the site with Astro,
3. publishes the result to GitHub Pages and deletes the build artifact.

The **Publish** workflow in the private content repository starts it and also deletes the run records here afterwards.
The content repository is read with a read-only key. Nothing is committed here when the site is deployed.

## Comments

Comments on posts are powered by [giscus](https://giscus.app) and stored in this repository's
[Discussions](https://github.com/aporinox/aporinox.github.io/discussions), one discussion per post.
Sign in with GitHub to leave a comment.

## Source

The workflow is maintained in [`astrolabe`](https://github.com/aporinox/astrolabe) at
`workflows/aporinox.github.io/build-deploy.yml` and copied here when it changes.
