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
`/<project>/`. The workflow currently builds the Kod v0.3.0 documentation from
the `v0.3.0` tag of `bilberrysoftware/kod` and copies it to `/kod/`.

To add a future project subsite, build its Zensical documentation and copy the
output into `site/<project>/` during the assembly step, then link to it from
`docs/index.md` and add a navigation entry if required.

## Local build

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
zensical build --clean --strict
zensical serve
```

To preview the combined site including the Kod documentation:

```sh
git clone --depth 1 --branch v0.3.0 https://github.com/bilberrysoftware/kod.git kod-src
(cd kod-src/docs && zensical build --clean --strict)
mkdir -p site/kod
cp -R kod-src/docs/site/. site/kod/
cp CNAME site/CNAME
```

The published output is written to `site/` and is not committed.
