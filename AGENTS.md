# AGENTS.md for Digest

This repository is the `digest` extension of [hooked](https://github.com/hookedlabs/hooked). hooked installs it from git and loads it at runtime, with no rebuild and no restart. What it does for a user is in [README.md](README.md); this file is for whoever changes it.

<!-- common:start — the same block in every hookedlabs extension; change it everywhere at once -->
## Contributing

- **Never push to `main`.** Everything lands through a pull request.
- Write all code in English: identifiers, comments, commit messages.
- A PR body is a plain list of the user-visible changes, one line each. Leave out implementation
  details: the diff already shows them.

## Rules every extension follows

The contract (`extension.json`, `ctx`, `tools.cjs`, `settings.json`, `contributes`, declarative
views) is hooked's [docs/extensions.md](https://github.com/hookedlabs/hooked/blob/main/docs/extensions.md).
Read the part you touch before changing it.

- **Import only `node:` modules and the extension's own files.** hooked refuses any other import
  and installs no dependencies: a library is copied into the extension. `devDependencies` are for
  the tests only.
- **Server code reaches hooked through `ctx` only**, never by importing one of hooked's files.
- **The extension runs inside the hooked service**, with access to every session and to the disk.
  Keep background work cheap, and make `stop()` undo what `start()` did.
- **Loops that launch sessions or processes run only in the service** (`ctx.service`), never in a
  dev server next to it.
- **Never mutate `process.env`**: the sessions the service resumes would inherit it.
- Keep the extension's data in its own folder under `ctx.hookedDir`.
- A page is a declarative view (`desktop.view`). Native UI needs code in hooked's apps, which an
  extension cannot bring (see "Code that lives in hooked" below).
- **Settings keys never move** once released. `settings.json` declares them; hooked keeps their
  values on disk while the extension is off or uninstalled.
- **Tools are part of every session's prompt prefix.** A tool's name, description, schema and place
  (`after`), and the text of `instructions(settings)`, stay byte for byte the same: any change costs
  every session launched or resumed afterwards one re-cache. Change them only on purpose, and say so
  in the PR.

## Check and release

```bash
npm test                                  # the tests
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with `npm ci` done; the check only uses temporary
folders. Where the tests drive hooked's own modules, `npm test` needs it too: the README's Develop
section gives the exact commands. CI runs both on every pull request, and every Monday against hooked's `main`: a red Monday
run means hooked changed under the extension.

A release is a tag `vX.Y.Z` on `main`, with the same `version` in `extension.json`. hooked installs
the newest tag that is not a pre-release (`v2.0.0-rc.1` is one).
<!-- common:end -->

## Code that lives in hooked

- The native Digest pages and the settings section: hooked's desktop app (`desktop/src/view/pages.rs`,
  `desktop/src/view/settings.rs`) and hookedlabs/hooked-android. They disappear when the extension
  is off.
- `ctx.DIGEST_PROMPT_PREFIX` (`server/config.js`): the core keeps it so the session list, Stats and
  auto-tags skip the digest's own runs even with the extension off.

A change of `/api/digest` or of the `digest` settings needs a matching pull request there.

## Rules and traps

- **Deterministic first, model second.** Sessions, prompts, tools, PR and issue links and pending
  questions come from the transcripts; a utility call (`ctx.oneShot`) only writes the prose. A model
  failure leaves a usable `partial` digest. Never spawn `claude -p` / `pi -p` yourself.
- **Provider and model**: `digest.provider` picks the provider (empty: the utility provider);
  `digest.model` applies when that provider has it, else the provider's default. The settings
  section lists the chosen provider's models and clears the model when the provider changes. It
  asks for no capability: the digest runs on pi too.
- **The scheduler only runs in the service** (`ctx.service`): a bare `npm run live` never runs the
  model. It backfills yesterday at start, then fires daily at `digest.hour`. Manual generation from
  the page works whatever `digest.auto` says.
- **Custom instructions** (`digest.instructions`, up to 4000 characters) are appended after the
  built-in rules. They can change the language, focus or tone, never the JSON shape: the digest is
  parsed from it. Empty adds nothing, so the prompt stays byte for byte the same.
- **`get_digest` keeps its historical place** (`after` in `tools.cjs`, after `get_stats`): its
  description is in French and must stay byte for byte as it is.
- **Settings and data never moved**: `digest: { auto, hour, provider, model, instructions }` in
  hooked's `settings.json` (the apps edit them natively), digests in `HOOKED_DIR/digests/<date>.json`.
- **Tests stub the model** with `HOOKED_DIGEST_STUB` (a JSON string returned instead of calling it).
- API: `GET /api/digest[?date=]`, `POST /api/digest { date?, force? }` (`api.js`).
- `page.defaultNav` puts the page in the navigation of a fresh install (`navTabs` unset).
