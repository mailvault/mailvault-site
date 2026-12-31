# MailVault site

Static source for [mailvault.sh](https://mailvault.sh) and
[www.mailvault.sh](https://www.mailvault.sh). The server, CLI, SDK and
examples live in [mailvault/mailvault](https://github.com/mailvault/mailvault).

## Preview

From the repository root, run the following command and open
<http://127.0.0.1:8000/>.

```sh
python3 -m http.server --bind 127.0.0.1 --directory public 8000
```

No build step is required. Check the home page, the copy button and the
guides at /docs/, /inboxes/, /forwarding/ and /webhooks/ on mobile and desktop.

## Deploy

The static application serves only `public/`. Its nginx configuration
revalidates HTML and caches assets for five minutes. From a clean checkout
of main, a maintainer with production access can deploy with GoShip.

```sh
goship deploy public --org mailvault --project default --environment production --app mailvault-site
```

Check both hostnames after deployment. The API and SMTP server have
independent deployments.

## History

The original [website commit](https://github.com/mailvault/mailvault/commit/84045a3)
was extracted from the MailVault repository. The files formerly under
`site/` now live in `public/`.

[MIT license](LICENSE)
