# Atlas — Knowledge Universe

[Open Atlas](https://mcamp1124.github.io/CHat-project-1/).

## What this is

Original, dependency-free, animated knowledge graph. The graph uses actual note IDs and resolved wiki links, 3D force simulation, perspective projection, live orbit, animated link pulses, and original Blender-derived crystal, cage and orbital models. It contains no third-party tracking or remote JavaScript.

- Drag to orbit; shift-drag to pan; wheel or pinch to zoom.
- Select a node or use the explorer to read and edit. Use `[[Note Title]]` to connect notes.
- Filter by collection, focus connected notes, pause motion, and replay the graph's formation.
- Import JSON or Markdown to this browser, merge without deleting existing notes, and export JSON backups.

## Public versus private

This GitHub repository is PUBLIC. Only generic starter content and app code belong here. Never add private content, exports, secrets, attachments, or authentication credentials. 

This GitHub Pages build is a browser-local demo and launcher, not a server database. Its **Private vault** button opens the separate, authenticated cloud vault. That private app renders the same graph from its actual saved notes, syncs across devices, and exposes private AI tools to authorized clients. Do not weaken its authentication or cross-origin guards, and never place private notes in public HTML.

Existing browser data loads from atlas-v3, then atlas-v2 or atlas-v1. Earlier storage keys are left untouched. Git commit history preserves previous versions of the public interface.

## Design references

- [Official Obsidian graph view](https://obsidian.md/help/plugins/graph)
- [Jarvis-style three-dimensional graph](https://github.com/Prompt-Surfer/obsidian-jarvis-ui)
- [Experimental 3D graph visualization](https://darcynorman.net/2026/04/10/experimental-obsidian-3d-graph-renderer/)
- [Obsidian animated graph showcase](https://nanselm.com/obsidian-graph/)

These are design references only. No external graph code or private note data is bundled.

## Developer workflow

Everything required for the public app is in `index.html`. The graph engine is the first script; the second script manages browser-local data, note interactions and imports. Deploy from `main` using GitHub Pages. Test the actual published page before handing it off.
