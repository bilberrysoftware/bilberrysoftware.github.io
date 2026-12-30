# Bilberry Software Open Source website

Source for <https://oss.bilberrysoftware.com>, built with [Zensical](https://zensical.org/).

## Layout

- `docs/` - landing-site content and stylesheets.
- `zensical.toml` - Zensical configuration for the landing site.
- `requirements.txt` - pinned Python build dependencies.
- `CNAME` - custom domain for GitHub Pages.
- `.github/workflows/ci.yaml` - builds the site and deploys it to the `gh-pages` branch.

Each Bilberry open-source project has its own Zensical documentation subsite,
built from the project's repository and assembled beneath the site root at
`/<project>/`. The workflow resolves the latest published release of each
project, clones that tag, builds its documentation with Zensical and copies the
output to the configured subsite path. Project entries live in the `PROJECTS`
table in `.github/workflows/ci.yaml`; today it lists Kod at `/kod/`.
Externally hosted projects such as MyrddinOS are linked from `docs/index.md`
only and are not added to the `PROJECTS` table.

Version numbers in `docs/index.md` are placeholders (for example
`@@KOD_RELEASE_TAG@@`) that the workflow replaces with the resolved release tag
during the build, so no release version is hard-coded in the source.

To add a future project subsite, add an entry to the `PROJECTS` table in the
workflow with its repository, subsite path, version placeholder and tag source,
then link to it from `docs/index.md` and add a navigation entry if required.

## Local build

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
zensical build --clean --strict
zensical serve
```

The published output is written to `site/` and is not committed.
