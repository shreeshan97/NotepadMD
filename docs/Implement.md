# NotepadMD: features and recreation details

Based on **version 1.6.4**, documented on **25 November 2026**.

Build a local desktop Markdown editor and viewer with the following features.

## Application and window

- One main window with movable, closable document tabs.
- Start with an empty **Untitled** tab in raw mode.
- Open multiple files through a file dialog, command-line arguments, Explorer, or drag/drop.
- Reopening a file selects its existing tab without losing unsaved edits.
- Later launches open files in the existing window; launching without a file brings it forward.
- Each tab keeps its own text, undo history, cursor, selection, scroll position, viewing mode, word wrap, zoom, encoding, and newline convention.
- Show the filename on each tab, the full path in its tooltip, and an asterisk for unsaved changes.
- Show the full path and application version in the window title.
- Status bar shows viewing mode, source line/column, line count, encoding, and newline convention.
- Support full screen, status-bar visibility, tab cycling, and an About dialog.
- Start aligned to the left, using about 75% of the available screen width and the full available height, leaving the taskbar accessible. Minimum window size: **640 ? 420**.
- Use a document-and-pencil icon for the window, taskbar, and executable.

## Editing and viewing

- **Raw mode:** editable plain Markdown text, Consolas **11 point**, four-space tab stops, word wrap enabled initially.
- **Rendered mode:** read-only, selectable Markdown presentation, Segoe UI **12 point**.
- Switching modes keeps the corresponding section visible and preserves source text, edit cursor, selection, and undo history.
- Copy and Find work in both modes. Cut, Paste, Undo, Redo, Replace, and Word Wrap are available in raw mode.
- Document zoom scales text and rendered images together. Source font range: **7?32 points**; rendered font remains one point larger.
- Reset zoom restores the original font sizes and natural image display sizes.

## Markdown presentation

- Render headings H1?H6, paragraphs, bold, italic, strikethrough, inline code, fenced/indented code, ordered/unordered/nested lists, task lists, block quotes, tables, horizontal rules, links, and images.
- Support inline and reference-style local image definitions.
- Use GitHub-style typography, code backgrounds, quote borders, bordered tables, bold table headers, and alternating table rows.
- Add separator lines under **H1 and H2 only**. H3?H6 have no automatic separator.
- Require a space after heading markers: `### Heading` is H3; `###xxx` is plain text.
- Use **28 pixels** of preview margin. Heading size multipliers relative to the preview font: **2, 1.5, 1.25, 1, .875, .85**.
- Image paragraphs use natural line height to avoid excessive space below pictures.
- Choose light/dark preview colors from the application's Qt palette. There is no separate theme-picker command.

| Color | Light | Dark |
| --- | --- | --- |
| Background | `#ffffff` | `#0d1117` |
| Text | `#1f2328` | `#e6edf3` |
| Muted/quote text | `#59636e` | `#9198a1` |
| Borders | `#d1d9e0` | `#3d444d` |
| Code background | `#f6f8fa` | `#161b22` |
| Links | `#0969da` | `#4493f8` |
| Table stripe | `#f6f8fa` | `#151b23` |

## Find and replace

- Find next/previous with wrapping and optional **Match case**.
- Find searches source text in raw mode and visible text in rendered mode.
- Opening Find uses a selected single line as the initial query.
- If no match exists, keep the previous cursor/selection and show a status message.
- Replace the selected matching text or the next match, then select the next match.
- Replace All changes literal matches in the current tab and can be undone in **one step**.
- Empty replacement text deletes matches. Empty search text never changes content.
- Preserve correct Unicode positions; searches are literal, not regular expressions.

## Files, saving, and closing

- File-dialog filters: Markdown (`.md`, `.markdown`, `.mdown`), text (`.txt`), and all files.
- Drag/drop accepts existing local Markdown files only; reject directories, other extensions, remote URLs, and UNC paths.
- Open and dropped files start in rendered mode. New files start in raw mode.
- Support UTF-8, UTF-8 BOM, UTF-16 LE BOM, and UTF-16 BE BOM. Reject invalid decoding without replacing existing work.
- Preserve supported encoding and a uniform CRLF, LF, or CR newline convention. New files use UTF-8 and the operating-system newline convention.
- Save As adds `.md` when no extension is supplied and confirms replacement where required.
- Save atomically. Never truncate the original file before a successful replacement.
- Ask before overwriting a file changed or removed outside the app; default **No**.
- Reject saving over a destination open in another tab.
- Save/close operations retain their original target tab throughout dialogs. Edits arriving during a save remain unsaved.
- Before closing unsaved work, offer **Save / Discard / Cancel**, default **Save**. Failed saves or Cancel retain the tab.
- Closing the last tab creates a new Untitled tab. Exiting checks every unsaved tab.
- External file-opening requests wait during save/close operations and are preserved if closing is canceled.

## Automatic background refresh

### Markdown files

- Detect external edits and atomic file replacements.
- Reload clean tabs automatically, including inactive tabs, without changing the active tab.
- Preserve viewing mode, zoom, cursor/selection, and scroll where possible.
- For unsaved edits, ask before reloading; default **No**. Defer an inactive tab's question until it is selected.
- Declining retains edits and undo history; normally ask again only for a newer external revision.
- Undoing local edits back to a clean state reconciles the latest disk version.
- Missing, unreadable, or invalid files retain the current text and retry when available.

### Images

- Monitor referenced local images independently of the Markdown file.
- Refresh same-name overwrites, changed dimensions, atomic replacements, deletions, and recreated images.
- Handle SVGs, images shared across tabs, and images in newly created directories.
- Clear stale image caches when images change or Markdown reloads.
- Keep source edits, undo history, selection, zoom, and scroll intact; image changes do not trigger a discard-edits prompt.
- In raw mode, show updated images when switching to rendered mode.
- Remove obsolete image watches when references change or tabs close.

## Local links and image viewer

- Resolve relative images and links from the Markdown file's directory. Untitled files use the process working directory.
- Open local `.md`, `.markdown`, `.mdown`, and `.txt` links in tabs.
- Support fragment-only anchor links within the document.
- Block remote resources, hosted file URLs, UNC paths, and external link launching. Embedded Markdown HTML is disabled.
- Click a local image to open a separate image-viewer dialog. Linked images also open the viewer.
- Clicking outside an image or dragging must not accidentally open it.
- Allow several image viewers at once. Display filename, original dimensions, and zoom percentage.
- Viewer controls: **Fit**, **Actual Size**, **Zoom In**, **Zoom Out**, mouse-wheel zoom, and drag-to-pan.
- Fit initially and continue fitting on resize until the user zooms manually.
- Manual image zoom range: **2%?1600%**. Wheel zoom uses ?1.25 / ?0.8.
- Actual Size maps one image pixel to one physical screen pixel, including Windows display scaling.
- Preserve original raster pixels; smooth shrinking and crisp enlargement. Keep SVGs vector-sharp at every zoom.
- Support the packaged Qt image decoders, including PNG, JPEG, WEBP, GIF, BMP, and SVG; retain native dependencies for the PDF image decoder.
- Initial viewer size: **960 ? 720**; minimum **480 ? 320**. Esc closes the viewer.

## Printing

- Print or preview the current tab as rendered Markdown, including unsaved edits, from either viewing mode.
- Use a light print theme, **15 mm margins**, and images scaled down to fit the page with aspect ratio preserved.
- Support portrait/landscape layouts and multipage documents.
- Preview provides standard zoom, orientation, and print controls.
- Keep editing state and document zoom unchanged; viewing zoom does not enlarge print images.
- Add no headers, footers, or page numbers. Use a separate print snapshot so window resizing does not alter pagination.
- Use native printer selection. A Windows PDF printer can produce PDF output.
- Cancel submits no print job. Report invalid-printer or printer errors.
- Dispose print/preview dialogs and snapshots after use.

## Menus and shortcuts

| Menu | Actions and shortcuts |
| --- | --- |
| File | New **Ctrl+N**; Open **Ctrl+O**; Save **Ctrl+S**; Save As **Ctrl+Shift+S**; Print Preview **Ctrl+Shift+P**; Print **Ctrl+P**; Close Tab **Ctrl+W**; Exit **Alt+F4** |
| Edit | Undo **Ctrl+Z**; Redo **Ctrl+Y**; Cut **Ctrl+X**; Copy **Ctrl+C**; Paste **Ctrl+V**; Select All **Ctrl+A**; Find **Ctrl+F**; Replace **Ctrl+H**; Find Next **F3**; Find Previous **Shift+F3** |
| Tools | Raw/Rendered Mode **F6** or **Ctrl+Alt+P**; Word Wrap; Zoom In **Ctrl+=**; Zoom Out **Ctrl+-**; Reset Zoom **Ctrl+0** |
| Windows | Full Screen **F11**; Status Bar; Next Tab **Ctrl+Tab**; Previous Tab **Ctrl+Shift+Tab**; About |
| Search bar | **Esc** closes Find/Replace; Enter finds next or replaces from the relevant field |
| Image viewer | Fit **F**; Actual Size **Ctrl+0**; Zoom In **Ctrl++**; Zoom Out **Ctrl+-**; Close **Esc** |

## Important recreation details

- **Platform:** Windows 64-bit. Scope the single-instance window to user, Windows session, window station, and desktop so hidden testing desktops do not intercept normal launches.
- **Technology:** Python **3.14.6**, PySide6 **6.10.1**, native Qt widgets, `QPlainTextEdit`, `QTextBrowser`, and Qt's GitHub Markdown dialect with HTML disabled. A browser engine is unnecessary for the baseline.
- **State:** Keep the Markdown source authoritative. Each tab owns its editor, preview, metadata, and history; rendering must never rewrite source text.
- **Rendering:** Cache unchanged previews, coalesce rendering for **180 ms**, and explicitly clear cached image resources before repopulation. Map reading position independently of the edit cursor.
- **Watching:** Watch files and parent directories to handle atomic replacements; coalesce notifications for **250 ms**. Filter unchanged directory events and use **2-second** fallback/retry checks when needed.
- **Saving:** Use `QSaveFile` or equivalent atomic replacement. On transient Windows replacement errors, allow five attempts with **40/80/120/160 ms** waits.
- **Instance forwarding:** Use an ownership lock and atomically written local request queue. Preserve Unicode filenames, acknowledge requests, handle dead owners, and report an unresponsive instance rather than creating another window.
- **Packaging:** PyInstaller **6.21.0**, with hooks **2026.9**. Produce a windowed folder application with `_internal` beside `MarkdownNotepad.exe`; Python is not separately required at runtime.
- **Release quality:** Verify dependencies, versions, tests, and compiled behavior before publishing. Ship the complete folder, matching versioned ZIP, `CHANGELOG.md`, and a SHA-256 release manifest; restore the preceding release if publication fails.
- **Artwork:** Preserve `assets/icon-source.png` and `app.ico` for exact reproduction. Icon frames: **16, 20, 24, 32, 40, 48, 64, 96, 128, 256 pixels**.
- **Installation:** Copy the entire portable folder. Windows file associations are configured manually; keep the installed EXE path stable during updates.
- **Maintenance:** Keep the version in `src/version.py`, record changes in `CHANGELOG.md`, and retain failed test diagnostics. Cleanup must target generated files only and try the Recycle Bin first.

## Current boundaries

- No autosave, session restore, recent-files menu, persistent settings, source/code syntax highlighting, regex search, JavaScript, Mermaid, custom HTML, or interactive editing through the rendered view.
- No dedicated PDF-export command; use a PDF printer. Already-open image-viewer dialogs retain a snapshot rather than updating live.
- Mixed newline files normalize to one convention on save. Legacy encodings and BOM-less UTF-16 are unsupported.
- Reading-position matching is approximate for constructs without a direct source/rendered text match.
- File-plus-fragment links such as `other.md#heading` select the file but currently do not scroll to the heading.
- An external revision that changes from a declined A to B and then back to A can cause a redundant refresh prompt in a dirty inactive tab.
- Viewport-painted heading/quote borders do not automatically appear in the cloned print document.
- Rendering and file I/O run synchronously; there is no guaranteed maximum file size or background-rendering worker.

## Essential verification

The baseline has **109 passing tests** and verified Windows EXE checks. For a recreation, verify:

- Every menu/shortcut and supported Markdown construct.
- Independent tabs, edits/undo, and reading position across repeated mode switches.
- Encoding/newline handling, atomic-save failures, and tab changes during save dialogs.
- Actual Markdown/image background changes, dirty-tab prompts, deletion/recreation, and shared images.
- Local-resource restrictions, image clicking, high-DPI Actual Size, and SVG sharpness.
- Multipage printing, image fitting, cancellation, and repeated dialog cleanup.
- Concurrent launches, Unicode forwarding, dead-owner recovery, and desktop isolation.
- A complete, verified portable folder with matching ZIP, versions, changelog, and checksums.

Use the current `src/`, `tests/`, `requirements*.txt`, scripts, and assets as references
when available. Preserve these alongside this document for an exact future rebuild.
