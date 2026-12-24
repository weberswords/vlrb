# vlrb website

The public site for [vlrb](https://vlrb.app), built with Jekyll. It holds the home, support, safety, privacy, terms, and accessibility pages, plus email verification (`verify.html`). The iOS app and its backend live in separate repos, `albondigas` and `albondigas-functions`.

## Run the site

```bash
bundle install
```

```bash
bundle exec jekyll serve
```

Pushing to `main` deploys the site through GitHub Pages (`.github/workflows/jekyll-gh-pages.yml`).

## How bug reports arrive

This site has no bug report form. Bugs come in through the app or by email:

| How someone reports it | Where it goes |
| --- | --- |
| **Settings** > **Report a Bug**, or **Get Help** on an error, while signed in and online | The app uploads its recent logs to the project's Cloud Storage and gives the person a report number, like `K7QX-2M4P` |
| The same buttons when signed out, offline, or when the upload fails | An email to `support@vlrb.app` with the logs in it, or the share sheet if Mail can't open. These have no report number. |
| **Settings** > **Drop Us a Note** | An email to `support@vlrb.app` with the app version and device, but no logs |
| The support and accessibility pages on this site | An email to `support@vlrb.app` |

A daily email at 8 AM Pacific goes to `support@vlrb.app` with the uploaded reports that arrived since the last one. Days without reports send nothing. Reports don't become GitHub issues on their own.

To list or download uploaded reports, run this from an `albondigas` checkout:

```bash
scripts/latest-error-reports -n 10
```

Reports can hold someone's email address and device details. This repo is public, so never commit a report or paste one into an issue here. The full path, setup, retention, and threat model are in `docs/ERROR_REPORTS.md` in `albondigas`.

Reporting a **person or video** is a separate path. See [the Safety page](safety.markdown) and `docs/REPORTING.md` in `albondigas`.

If the reporting flow changes in the app, update this section and "How do I report a bug?" in [support.markdown](support.markdown).
