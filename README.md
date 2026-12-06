# ait-vgl.github.io

GitHub Pages site for the [ait-vgl](https://github.com/ait-vgl) organisation, served at https://ait-vgl.github.io/.

## How it works

- Everything under `site/` is published. Each project keeps its files in its own folder under `site/`.
- `.github/workflows/pages.yml` publishes `site/` whenever a push to `main` changes it. It can also be run by hand from the Actions tab.
- Changes go through pull requests to `main`. The site is plain HTML and CSS, with no build step.

## License

Apache-2.0. See [LICENSE](LICENSE).
