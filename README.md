# The Reading Room — v2

A free static reading library for GitHub Pages. No build step, paid API, database or server required. The original Four Thousand Weeks guide is included.

## First installation or upgrade
1. Unzip the project. Upload `index.html`, `styles.css`, `app.js`, and the entire `books` folder to the root of your existing `reading-room` GitHub repository (not inside an extra enclosing folder). Replace the old `index.html`. Commit changes.
2. If this is a new repository, choose Public, then Settings > Pages > Deploy from a branch > main > / (root) > Save.
3. Visit your existing Pages URL after deployment completes. If upgrading, your URL stays the same. Refresh if you see the previous version.

## Add books without editing HTML
- Open **Manage > Add book**. Enter a title and author; all other fields are optional. Add summary paragraphs, book sections, takeaways with examples, and discussion topics with questions. Save.
- You can edit or remove books, import an individual JSON book or merge a JSON catalog, export an individual book, and download a book template.
- Ask ChatGPT to create a book guide using the exported `book-template.json` schema. Import the resulting JSON from Manage. A stable, unique lowercase ID (letters, numbers and hyphens) identifies each book. Matching IDs update existing books after confirmation.
- Changes are saved locally in this browser. This editor is not password-protected; it cannot change the public site or other users' data.

## Publish new books for everyone
1. In Manage, choose **Export library.json**. This exports the complete current book catalog, including local edits and deletions, but excludes private journal data.
2. Open the `books` folder in your GitHub repository. Upload the exported `library.json` (same filename; replace the existing file) and commit. Keep a copy of the old file if desired.
3. Once deployment finishes, refresh your site. Choose **Discard local catalog edits** to use the updated published version. Only do this once you have confirmed publication and backed up any unpublished changes.

## Data & privacy
- The public catalog is `books/library.json`, containing a JSON array. One file is used deliberately to simplify publishing. Individual books can be imported/exported separately.
- Your notes, saved/discussed questions, ratings and progress use the same local-storage key as v1, so they should persist when upgrading on the same browser and origin. Journal data is not included in catalog exports. Export important notes before upgrading or clearing browser data.
- Editing discussion questions locally can reset saved/discussed marks for affected books, after confirmation. For public updates, preserve existing question order to avoid shifting other readers' saved marks (which are indexed by position).
- Removing a book retains its journal locally. Browser storage is device/browser-specific; there is no account or cross-device synchronization. Do not store confidential material in the public catalog.
- For local preview, opening index.html may only show the bundled starter book due to browser file restrictions. For full catalog preview, serve the folder (e.g., `python3 -m http.server 8000`) and open `http://localhost:8000`.
- The editor does not generate AI content automatically. Generate content externally and import it. Covers are original typographic illustrations, not publisher artwork.

## Files
- `index.html` — structure
- `styles.css` — styling, mobile layout, theme
- `app.js` — rendering, editing, browser storage, import/export
- `books/library.json` — public book data
