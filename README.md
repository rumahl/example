# rumahl example data

Example app packages, theme packages and the Christmas story used with rumahl OS.
These files live outside the rumahl OS monorepo so the operating system repository
only carries the code, contracts and test fixtures it needs.

## Layout

- `app-store/` — example packages and catalogue entries for the Store (including
  placeholder runtime and Display Engine entries for local dependency resolution).
- `themes/` — example theme sources and packaged ZIPs.
- `christmas-story/` — an example story app with original SVG artwork.
- `scripts/` — local helpers to build, sign and serve the example Store and to
  capture optional Store screenshots.

## Building the example store

The package builder uses the `rumahl-package` signer from a rumahl OS checkout:

```sh
RUMAHL_REPO=/path/to/rumahl scripts/dev-example-store.sh
```

`build-example-store.py` accepts `--platform-repo /path/to/rumahl` or a prebuilt
`--binary /path/to/rumahl-package`. Screenshot capture is optional; Playwright is
used when available (set `RUMAHL_PLAYWRIGHT_ROOT` to a checkout with `playwright`
installed) and otherwise the Store falls back to generated monogram artwork.
The local server self-signs a certificate; add the source once in the OS Store.

## Licensing

The content is provided under the Apache License 2.0; see `LICENSE`.
