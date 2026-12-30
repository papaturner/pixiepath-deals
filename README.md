# Pixie Path Deals

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white)

The live Magic Deals feed for my Pixie Path app. It rebuilds itself every hour with no server to maintain.

## How it works

```mermaid
flowchart LR
    A[curated.json] --> C[build-feed.mjs]
    B[partners.json] --> C
    C --> D[deals.json]
    D --> E[GitHub Pages]
    E --> F[Pixie Path app]
```

The build script:

* Checks each deal and removes duplicates
* Drops deals that have expired
* Remembers when a deal first showed up so the app can mark it as new
* Adds partner links only when they're set up, so a broken link never ships

## Run it

Needs Node 20 or newer. There are no packages to install.

```bash
node build-feed.mjs
```

The feed gets written to `public/deals.json`.

Related: [pixiepath-live](https://github.com/papaturner/pixiepath-live)

## Author

**Maxwell Turner**, Computer Science (AI) student at Full Sail University

[LinkedIn](https://www.linkedin.com/in/maxwell-turner-081373342) | [More projects](https://github.com/papaturner)
