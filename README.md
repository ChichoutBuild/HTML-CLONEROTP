# HTML-CLONEROTP

**Short description**

`HTML-CLONEROTP` is a developer utility to **extract and reproduce the visual structure** (HTML + critical CSS) of a page for safe local mockups, integration tests and UX demos.

> **Important:** the tool is intentionally designed with safeguards and defaults to **local-only, sanitized output**. It is **not** intended — and must not be used — to create phishing pages or to harvest sensitive data. See the *Ethics & Legal* section below.

---

## Key features

* Extracts the DOM structure and inline-critical CSS needed to reproduce the visual layout.
* Produces a **sanitized, network-less** static mock in `./dist/` (no external assets, no form action URLs).
* Built-in **Sanitizer**: removes scripts, external endpoints, `mailto:` and `tel:` links, and replaces form fields with non-functional placeholders.
* `--safe-mode` enabled by default: never performs remote downloads, never posts extracted content to the network.
* CLI + Node API: use from command line or embed in testing/tooling pipelines.
* Small HTML template generator for demo/film/UI testing (local use only).

---

## Why this exists

Developers, UX designers, researchers and journalists often need a **visual replica** of a page to:

* run visual regression tests,
* create local-only demos for videos,
* prototype flows without touching live endpoints.

`HTML-CLONEROTP` focuses on these legitimate use cases while enforcing safeguards to prevent misuse.

---

## Ethics & Legal (read this)

By using this tool you agree to the following constraints:

* **Do not** use `HTML-CLONEROTP` to reproduce pages with the intent to impersonate, defraud, or deceive people.
* **Do not** deploy generated pages on public servers or point them to real payment endpoints.
* Use only local input files or content you own / are authorised to reproduce.
* Generated output is intentionally sanitized; you must not remove or bypass these safeguards unless you are performing controlled research in a safe, legal environment and you document approvals.

Developers of this repo reserve the right to refuse support or remove features if misuse is detected.

---

## Installation (safe, dev-oriented)

Node.js >= 16 recommended.

```bash
# clone repo
git clone https://github.com/yourorg/html-clonerotp.git
cd html-clonerotp

# install
npm install
# or
pnpm install
```

---

## Quickstart — Local-only example (recommended)

This example clones a **local** HTML file and produces a sanitized mock in `./dist/mock-local/`:

```bash
# assume you have a local file ./fixtures/example-local.html
npx html-clonerotp ./fixtures/example-local.html --out ./dist/mock-local --safe-mode
```

What this does:

* Parses `example-local.html`.
* Extracts structural HTML + critical inline styles.
* Removes `<script>` tags, `form action` attributes, and all external asset references (images become local placeholders).
* Writes `index.html` and a small asset folder to `./dist/mock-local/`.
* The output is static and contains a banner `DEMO / SANITIZED COPY` in the footer.

Open the result locally:

```bash
cd dist/mock-local
# start a local server, e.g.:
python3 -m http.server 8000
# then visit http://localhost:8000 on the same machine (do NOT publish on the public internet)
```

---

## Command-line usage

```
Usage: html-clonerotp [input] [options]

Arguments:
  input                 local HTML file path (required)

Options:
  -o, --out <dir>       output directory (default ./dist)
  --safe-mode           force all network operations to be disabled (default: true)
  --no-assets           remove all images/fonts (replace by placeholders)
  --keep-assets         copy referenced assets to output (DANGEROUS — offline only, not default)
  --inject-banner <txt> insert a visible banner text in the generated page
  --help
```

**Default behavior**: `--safe-mode` is ON and `--no-assets` is OFF (images are replaced by placeholders). `--keep-assets` requires explicit consent and only works for local assets.

---

## Node API (example)

```js
import { cloneFile } from 'html-clonerotp';

await cloneFile({
  inputPath: './fixtures/example-local.html',
  outDir: './dist/mock-local',
  safeMode: true,          // default true
  injectBanner: 'Demo copy — sanitized',
});
```

The API intentionally does not expose any network download helpers in `safeMode`.

---

## Sanitization details (what we remove/replace)

By default the tool:

* removes `<script>` tags and inline event handlers (`onclick`, etc.);
* neutralizes `form action` attributes (replaces with `action="#"` and adds `data-fake="true"`);
* strips `src`/`href` that point to remote domains and replaces images with a neutral placeholder image;
* replaces `mailto:` / `tel:` with plain text placeholders;
* removes `meta` tags that could trigger redirects or auto-refresh;
* inserts a visible footer/banner: `SANITIZED COPY — FOR LOCAL TESTING / DEMO ONLY`.

---

## Security & Privacy

* The repo runs fully locally by default. No telemetry is collected.
* If you choose `--keep-assets`, the tool will copy **only** local assets (relative paths) and will refuse to fetch remote assets unless an explicit `--fetch-remote` flag is given — that flag is intentionally gated behind an environment variable and a confirmation prompt for ethical reasons.
* Do not run with `--keep-assets` or `--fetch-remote` on pages you do not control.

---

## Use cases & examples (legitimate)

* UX team records a video showing a checkout flow — uses `HTML-CLONEROTP` to create a sanitized local replica for the camera.
* Security researcher builds a dataset of page-structure signatures — uses `--safe-mode` to extract DOM shapes without making any outbound requests.
* Journalists producing explanatory pieces create offline mockups to illustrate how phishing flows present themselves — always clearly labeled as simulations.

---

## What we do NOT provide

* Tools to bypass CAPTCHAs, MFA, or to harvest OTPs.
* Assistance to deploy generated content to public endpoints that could impersonate services.
* Any facility that automates sending of phishing messages (SMS, email) or integrates with payment processors.

---

## Contributing

Contributions are welcome if they align with the ethical use of the project. Please:

1. Fork the repo.
2. Create a branch `feat/your-feature`.
3. Open a PR with a clear explanation of use cases and ethical safeguards.
4. All PRs will be reviewed for potential misuse risk.

---

## Tests

Run unit tests:

```bash
npm test
```

CI runs include linting and safety checks ensuring `safe-mode` remains default and no network helpers are introduced unintentionally.

---

## License

MIT — see `LICENSE` file. By using the software you agree to adhere to the ethics guidelines described above.

---

If you need any help with the installation pls contact me at : @LmxToolsTelegram
