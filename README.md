# Psychle
A daily psychology puzzle for the curious mind.

## Publish on GitHub Pages
1. Create a new public GitHub repository (e.g. `psychle`).
2. Extract the ZIP. Upload its contents, keeping the `puzzles/` and `icons/` folders intact, to the repository root. Commit the files to `main`.
3. Open Settings → Pages. Under Build and deployment, select Deploy from a branch, `main`, and `/ (root)`. Save.
4. Open the Pages URL GitHub provides. It generally looks like `https://YOUR-USERNAME.github.io/psychle/`.
5. Open `creator.html` at that same URL (or open that standalone file locally) to create your own daily puzzle.

## Create a daily puzzle
- Pick its publication date (the game uses America/Edmonton, not each player's local midnight).
- Write the answer, optional aliases, category, difficulty, six progressively clearer clues, definition and example. Add related concepts and references if desired.
- Preview the clues and educational card. Click Download puzzle JSON. The filename is the selected date, e.g. `2026-12-01.json`.
- In GitHub, open the `puzzles` directory and use Add file → Upload files. Upload the exported JSON and commit. The site automatically requests the file for today's date. No app code or manifest edit is required.
- Schedule future puzzles by uploading dated JSON files ahead of time. They will be visible in the public repository, including answers, so avoid pre-uploading if spoilers matter. The public creator is not a password-protected admin area and cannot publish changes itself. Only people with repository write permission can change published files.
- If a date has no puzzle, the game shows a missing-puzzle message and offers practice. The starter daily puzzle is dated 2026-11-30; replace or add your own puzzle for the actual launch date. To change a puzzle that players already attempted, be aware that their saved results are keyed to the date; avoid replacing an answer mid-day.

## Practice and local data
The 12 starter practice puzzles in `practice.json` are separate from the daily puzzle files. Daily puzzles do not automatically populate practice; you can add curated puzzle objects to the practice array later. Daily streaks use consecutive successful calendar days. Progress, practice state, theme and the concept library are saved locally in the player's browser. Clearing site data removes this information; there is no account or cross-device synchronization. Creator drafts are stored separately and can be exported as JSON.

## PWA and offline use
The app includes a manifest, icons and a network-first service worker. After successful online visits, cached pages and fetched puzzle files can be used offline; a new daily puzzle requires an initial online fetch. Install via the browser's Add to Home Screen / Install app option when offered. For updates, upload revised files to GitHub; network-first caching retrieves current files when online. Change the cache name in `sw.js` for substantial releases.

## Testing / limitations
JavaScript syntax checks and simulated Chromium UI checks were completed for daily guessing, clue progression, answer normalization, recorded results, statistics, library, difficulty filtering, practice completion, next practice, creator example, preview, draft storage and JSON export. The environment blocked navigation to a real local web server, so the checks used an inline DOM with simulated fetch and storage. Actual hosted installation, service worker caching, persistent storage across real browser restarts, and GitHub Pages publishing still need verification. Starter references are provided for learning and should be reviewed by the editor before public publication.
