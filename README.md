# Digest for hooked

A [hooked](https://github.com/hookedlabs/hooked) extension. Install it from the Store tab of the
Extensions page, or with Install from git and `https://github.com/hookedlabs/hooked-ext-digest`.

A daily AI recap of the previous day's sessions: per session what was accomplished, what is pending,
its status (shipped, in review, blocked…), plus highlights, blockers and the open questions.

- **Settings**: generate it automatically each day at a given hour, pick the provider and model
  that write it (the utility provider by default; pi works too), and add your own instructions
  (language, focus, tone).
- **Generate now** from the page, whatever the automatic setting says.
- Sessions can read it with the `get_digest` tool.
- hooked's own digest runs never show up in your session list.

Contributing: see [AGENTS.md](AGENTS.md).

## Develop

```bash
npm ci
HOOKED_CHECKOUT=../hooked npm test   # the tests (vitest)
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with its dependencies (`npm ci`): some tests
drive hooked's own modules (its extension context, auth, settings), the way the extension runs.
Both default to a folder next to this one.

## Versions

A release is a tag `vX.Y.Z` on `main`, with the same version in `extension.json`.
