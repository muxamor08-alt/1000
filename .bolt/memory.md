# Project memory

## Product intent & audience

- Browser game project; originally a single monolithic `index.html` (~14,000 lines) with inline styles and scripts, refactored into a standard separated-file structure.
- Game ships with English as the only language; all other localizations were removed at user request (~3 MB of translations deleted).

## Brand personality & voice

- No explicit brand/tone signals yet.

## Visual design & UX direction

- `styles.css` embeds a font as a data-URI (preserved when extracting styles).
- The language-selection button remains on screen but now lists only "English".
- No other durable design decisions recorded.

## Decisions, constraints & rationale

- Structure: `index.html` (markup only, external CSS/JS), `styles.css`, `script.js` (all game logic).
- Original monolith kept in `original/` as backup; can be deleted once verified.
- During script extraction, a literal `</script>` string artifact inside the JS was found and removed; syntax validated after splitting.
- Localization removal (from an earlier request): 14 language packs plus simplified/traditional Chinese deleted; remaining UI-strings tables trimmed so only the "en" entry survives; leftover references verified gone via grep; JS syntax checked. English works as a translation layer over the Chinese source — that mechanic was preserved intact.
- Deployment fix: project is a fully static site with no build step, so a minimal `package.json` was added (with a no-op build script) to resolve the npm ENOENT failure. No bundler/dependencies needed.
- Practice: when refactoring large files, validate JS syntax and HTML integrity after splitting; verify copy correctness (a truncated final CSS line was fixed once already); for scripted bulk edits, debug parser failures against the actual statement shape before applying.

## Open questions & assumptions

- User has not yet confirmed the game works correctly after the file split or the language cleanup.
- Deployment should now succeed — awaiting retry result.
- Whether to delete `original/` and whether further refactoring (modular structure, bundler) is planned is unclear.