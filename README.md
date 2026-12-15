# Carbon Engine Documentation

Welcome to the Carbon Engine documentation project.

## Building / Testing the Documentation Locally

Follow the [official GitHub guide](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll).

## Component Documentation

Each Carbon component publishes its own versioned reference documentation to the GitHub Pages site of its repository,
e.g. `https://carbonengine.github.io/scheduler/` (redirects to `latest/`) and `.../scheduler/<version tag>/`, with a
version menu for moving between releases. This site is the entry point that links to them.

Components are listed in [`_data/components.yml`](_data/components.yml), which the [front page](index.md) and the
[components overview](components.md) are generated from. Once a component publishes its documentation, set
`docs: true` on its entry to link to it.

## Theme

The site uses a Carbon-branded theme (`_layouts/default.html`, `assets/css/carbon.css`) that matches the theme of the
components' Sphinx documentation, so the overview site and component documentation look the same:

- `assets/css/carbon-tokens.css` holds the brand colours, fonts and sizes. It is shared with every component as
  `doc/source/_static/carbon-tokens.css` and must stay identical: change it here first, then copy it to the components.
- `assets/css/syntax.css` is the Pygments `github-dark` style, which the component docs also use for code.
- `assets/images/carbon_logo.png` and `carbon_favicon.png` are the Carbon logo and the favicon cut from it.
- The sidebar is configured in `_data/navigation.yml`; component documentation links come from `_data/components.yml`.
