# mangarove-site

The website of [Mangarove](https://github.com/Gren-95/mangarove), a fast web reader for your
Suwayomi library: **https://gren-95.github.io/mangarove-site/**

This repository only holds the site. The code, issues and releases are in
[Gren-95/mangarove](https://github.com/Gren-95/mangarove), so please open issues there.

## How it is made

Plain HTML and CSS in `site/`: no build step, no scripts, no tracking, nothing loaded from
elsewhere. Every push to `main` publishes it to GitHub Pages (`.github/workflows/pages.yml`), and
pull requests check the HTML and the links (`.github/workflows/check.yml`).

To look at it locally, serve the folder so the site sits under `/mangarove-site/`, as on Pages:

```sh
mkdir -p /tmp/serve && ln -sfn "$PWD/site" /tmp/serve/mangarove-site
python3 -m http.server 8000 --directory /tmp/serve   # then open http://127.0.0.1:8000/mangarove-site/
```

The screenshots come from Mangarove's own tests, against a stand-in with made-up titles and
covers, so they show no real library.

## License

[GPL-3.0](LICENSE), as Mangarove. The typeface is [M PLUS 2](https://github.com/coz-m/MPLUS_FONTS)
([OFL](site/fonts/LICENSE)).

If Mangarove is useful to you, you can [buy me a coffee](https://paypal.me/gren9559).
