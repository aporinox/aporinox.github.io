# aporinox.github.io

This repository publishes my [personal website](https://aporinox.github.io) on GitHub Pages and keeps its comments.
It holds no site code or content, only the workflow that builds and deploys the site.

## How it works

Three repositories work together:

| Repository | Visibility | Role |
|---|---|---|
| [`aporinox/astrolabe`](https://github.com/aporinox/astrolabe) | public | Site code (Astrolabe) |
| `aporinox/astrolabe-content` | private | Posts, pages and settings |
| `aporinox/aporinox.github.io` (this one) | public | Deploy workflow and comments |

Running **Deploy to GitHub Pages** from the Actions tab:

1. checks out the code and the content side by side,
2. builds the site with Astro,
3. publishes the result to GitHub Pages.

The content repository is read with a read-only deploy key. Nothing is committed here when the site is deployed.

## Comments

Comments on posts are powered by [giscus](https://giscus.app) and stored in this repository's
[Discussions](https://github.com/aporinox/aporinox.github.io/discussions), one discussion per post.
Sign in with GitHub to leave a comment.

## Source

The workflow is maintained in [`astrolabe`](https://github.com/aporinox/astrolabe) at
`deploy/aporinox.github.io/deploy.yml` and copied here when it changes.
