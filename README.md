# Telos Academy and Aquilha brand

Logos, fonts and colours for Telos Academy and Aquilha. **No photos here:** this repo is public.
Photos live in the private `decks` repo and in the website repo.

## What is here

| Folder | Content |
|---|---|
| `telos/logos/` | Telos logos (SVG and PNG), favicons, email icons, social image |
| `telos/tokens.css` | Telos colours and font stacks (`--forest`, `--moss`, ...) |
| `aquilha/aquilha.css` | The Aquilha wordmark. Aquilha uses the Telos colours and fonts. |
| `fonts/` | Inter and Cormorant Garamond (woff2) and `fonts.css` |

## Use it in another repo

Pin one brand commit in `package.json`, as a tarball (no git or token needed, so Cloudflare builds can fetch it):

```
"@telos/brand": "https://github.com/telosacademy/brand/archive/<commit>.tar.gz"
```

Then copy the files you need out of `node_modules/@telos/brand/` in a `postinstall` script. A site cannot serve
files from `node_modules`. The `decks` repo does this with `tools/brand.mjs`.

## Change the brand

1. Change the files here in a PR, and merge it. Raise `version` in `package.json`.
2. In each repo that uses it, put the new commit in the URL and run `npm install`.

Each repo moves to the new version when it is ready, so a logo change never breaks a deck by surprise.
