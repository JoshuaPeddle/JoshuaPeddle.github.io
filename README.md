# joshuapeddle.com

Josh Peddle's personal site is plain HTML and CSS in `site/`. It needs no build step.

From the repository root, run `python3 -m http.server -d site` and open
[localhost:8000](http://localhost:8000/).

A push to `master` or a manual run of the Publish site workflow publishes
`site/` to the `gh-pages` branch for joshuapeddle.com. Separate repositories
serve `/UnscriptedEngine/` and `/yesteryear-site/`. Keep both paths out of `site/`.
