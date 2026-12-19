# AGENTS.md: notes for AI coding assistants

DarkHub Vault (MIT) is a Manifest V3 browser extension (Chrome, Edge, Firefox 115+) that fills and saves logins from
the password vault of [DarkHub Suite](https://github.com/Pokeralho/darkhub-suite). It is **local only**: it talks to
the DarkHub app through native messaging (`com.darkhub.vault` → `DarkHub.VaultBridgeHost.exe` → TCP `127.0.0.1` with
an HMAC handshake). Human docs: [README.md](README.md), [README.pt-BR.md](README.pt-BR.md), [PRIVACY.md](PRIVACY.md).

## Layout

| Path | What it is |
| --- | --- |
| `extension/manifest.json` | MV3 manifest. `key` pins the Chrome extension ID that the native host allows; the Firefox id must stay `vault@darkhub.app` |
| `extension/background.js` | service worker / event page: native port, pairing, message routing |
| `extension/content.js` | finds login forms, inline icon and menu in a **closed** shadow root, fills on a trusted click |
| `extension/popup.*` | toolbar popup |
| `scripts/check.mjs` | the whole test suite: JS syntax, manifest shape, referenced files, pt/en string parity |
| `docs/STORES.md` | what the Chrome, Edge and Firefox stores need |

The native host and the vault itself live in the darkhub-suite repository (`electron/services/`).

## Check

```bash
node scripts/check.mjs
```

CI runs it on every push and pull request and packages the extension. Pushing a `v*` tag runs
`.github/workflows/release.yml`, which publishes the release zip.

## Security rules (read before changing anything)

The security model is in the README ("Security model"). Keep all of it. In particular:

- The URL sent to the app always comes from the browser (`tab.url` / `sender.url`), never from page content.
- Passwords are requested only after a real user action (`event.isTrusted`), delivered only to the frame that asked,
  and filled only if the answer's origin equals `location.origin`.
- Never add permissions, `externally_connectable`, remote code, analytics or network requests. `scripts/check.mjs`
  fails on a new permission on purpose.
- Never build UI from vault data with `innerHTML`; use `textContent` as the existing code does.
- Never commit the extension's private signing key (`*.pem`) or `.crx` files.

Report vulnerabilities as described in [.github/SECURITY.md](.github/SECURITY.md), not in public issues.

## Related projects

Part of the DarkHub ecosystem: <https://darkhub.ink>. Same author:
[darkhub-suite](https://github.com/Pokeralho/darkhub-suite), [RizeTune](https://github.com/Pokeralho/RizeTune),
[kalkan-rs](https://github.com/Pokeralho/kalkan-rs).
