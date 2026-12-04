# thinks.lol

A blog about thought. Hugo, the [smol](https://github.com/colorchestra/smol)
theme as a Hugo module, built by GitHub Actions and published to GitHub Pages at
<https://thinks.lol/>.

## Layout

| Path | What it is |
| --- | --- |
| `content/` | Posts and pages. Posts use `/:year/:month/:title/` permalinks. |
| `config/_default/` | Hugo config: site, menus, params, markup, module. |
| `static/` | Copied verbatim to the site root — `CNAME` lives here. |
| `.github/workflows/hugo.yml` | Builds with `make prod_build` and deploys `public/` to `gh-pages`. |

## Local development

```sh
make serve      # hugo serve --buildDrafts --buildFuture
make preview    # production-settings preview
make build      # hugo
```

Hugo **extended** and **Go** are both required, because the theme is resolved as
a Hugo module (`hugo mod get`).

## Deployment

Push to `main`. The workflow runs `make prod_build`
(`hugo mod clean/get/tidy`, then a minified production build) and
`peaceiris/actions-gh-pages` publishes `public/` to the `gh-pages` branch, which
GitHub Pages serves at `thinks.lol` with the certificate GitHub provisions.

`baseURL` in `config/_default/hugo.toml` must stay set to
`https://thinks.lol/`. It was commented out until recently, and with current Hugo
(0.170) every absolute link and the sitemap otherwise resolve to
`https://example.org/`. The live site had been built by Hugo 0.142.0, so the
breakage would only have appeared on the next rebuild — i.e. on an ordinary
deploy.

## Elsewhere

- <https://hexfield.thinks.lol/> — an instrument. Its own repository and its own
  deploy; deliberately not part of this site or its build.
