# Carbon Engine Documentation

Welcome to the Carbon Engine documentation project.

## Building / Testing the Documentation Locally

Follow the [official GitHub guide](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll).

## Component Documentation

Each Carbon component publishes its own versioned reference documentation to the GitHub Pages site of its repository,
e.g. `https://carbonengine.github.io/scheduler/` (redirects to `latest/`), `.../scheduler/<version tag>/` and
`.../scheduler/versions.html`. This site is the entry point that links to them.

Components are listed in [`_data/components.yml`](_data/components.yml), which the [front page](index.md) and the
[components overview](components.md) are generated from. Once a component publishes its documentation, set
`docs: true` on its entry to link to it.
