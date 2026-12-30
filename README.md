# Atlas — Knowledge Universe

[Open Atlas](https://mcamp1124.github.io/CHat-project-1/).

Atlas now integrates the **actual open-source Vault Orrery engine**, not a lookalike. Its solar systems, Genesis replay, orbit, camera navigation, search, mind map, note inspector, path tracing, glow and quality controls come from Elliott Park's upstream renderer. Three.js r128 is bundled locally. The earlier original Atlas renderer is retained as a compatibility fallback.

## Source and attribution

- [Vault Orrery](https://github.com/elliott-json-park/obsidian-vault-orrery), version 2.12.0 source, MIT, copyright 2026 Elliott Park. Upstream HTML blob `dce465a2ebdc94f76c11e8bebdb14fd638d53e8a`.
- [Three.js r128](https://github.com/mrdoob/three.js/tree/r128), MIT. Library blob `b14f47c0908bab15e890b468d53bb07db0be3a18`.
- Full original licenses are embedded at the head of `orrery.html`. The upstream renderer is intact except branding, local bundling, restricted silent mode, and the minimal read-only Atlas message bridge. The paid-supporter features were not unlocked or modified.

## Using Atlas

- Use **Files** (left explorer) or **+ Note** to manage local notes. Select a planet to see its inspector, then Open in Atlas to edit it. Drag to orbit, scroll/pinch to zoom, press G for Genesis, R for the whole vault, ? for guide.
- Import Markdown or JSON backups; export local JSON. Existing atlas-v1, atlas-v2 and atlas-v3 local data are preserved. Genesis uses available date metadata; undated notes don't have verified creation dates.
- **Private vault** opens the authenticated cloud app with the same renderer, real research, attachments, sync and approved AI/MCP tools. That app is the durable source of truth.

## Privacy and AI

This repository is public. Only generic starter content and software code belong here. Never add private notes, exports, credentials, tokens or attachments. The engine is bundled in a sandboxed iframe without network access. It receives an in-memory display-only subset of the owner's selected notes from the host, and can only request opening a known note. Actual edits stay in the trusted editor, not the frame. Public Atlas saves locally; it does not synchronize to cloud.

The separate private app retains all existing note IDs, revisions, attachments, cloud data and owner-only authenticated AI tools. Keep its backend and credentials private. Do not fetch private data from GitHub Pages or loosen CORS/authentication to make a public static page read private research.

## Dev handoff

`index.html` is the host UI, local data migration, editor/backup and sandbox adapter. `orrery.html` contains the pinned engine, Three.js, original license notices and explicit host bridge. Use the original upstream repository for future renderer improvements, not a hand-built substitute. Verify the actual deployed page, WebGL fallback, note round-trip, sync, and private access after every significant update.