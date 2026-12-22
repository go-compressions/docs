<p align="center"><img src="https://raw.githubusercontent.com/go-compressions/brand/main/social/go-compressions.png" alt="go-compressions/docs" width="720"></p>

# go-compressions/docs

Versioned documentation for [go-compressions](https://github.com/go-compressions),
built with [Hugo](https://gohugo.io/) and this fleet's [Hextra fork](https://github.com/tannevaled/hextra) — upstream Hextra plus the opt-in features the fleet's sites use. Published to the
`gh-pages` branch and served at <https://go-compressions.github.io/docs/>.

The organization landing page
([go-compressions.github.io](https://go-compressions.github.io)) links here.

## Local preview

```bash
git submodule update --init --recursive   # themes/hextra, pinned at a release tag
hugo server                               # http://localhost:1313
```

## What the site offers

The navbar carries a version selector, a language switch (English at the root,
French under `/fr/`, no flags), the theme toggle, a search field (`⌘K`, FlexSearch)
and a link to the GitHub organization; the logo's chevron opens the related
sites (the organization landing page). Pages show their description as a
subtitle, the last update date, a "created on … by …" history, tags in the table
of contents and a copy button on code blocks. An outdated or development version
shows a banner, read from `versions.json`.

## Translating

`content/en` is the source and `content/fr` the French translation, with the
same file names. Keep the explicit heading ids (`## Heading {#the-id}`)
identical in both trees so an anchor means the same in both languages. The edit
link of a page points at its own language's file.

The page history needs the whole git history: `go run
github.com/tannevaled/hextra/cmd/pagehistory@v0.21.0 > data/pagehistory.json`
before a local build (the CI does it; the file is not committed).

## Releasing a new docs version

Each documented version is its own build under `/docs/<version>/`, and
`/docs/latest/` follows the newest — which is what `mike` did before. The version
comes from `params.docs.version` in `hugo.yaml`: set it to the release the pages
describe (`v0.16.0` → `/docs/0.16/`), or leave it at `main` while no release is
tagged. The `docs` workflow reads it, builds with that `--baseURL`, and replaces
**only** that version's path.

While this repository has no release, only `main` is published (also served as
`latest`). A release of this repository (tag `vX.Y.Z` via `ghrelease`, after a
commit that sets `params.docs.version` to that tag) publishes `/docs/X.Y/`, and
`pagespublish` then points `/docs/latest/` at it; `main` stays published as the
development version, and the selector and banner read `versions.json`.

⛔ The build runs with `--panicOnWarning`, so a link to a page that is not there
fails the lane instead of 404ing for a reader.
