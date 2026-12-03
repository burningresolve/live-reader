# livereader

A tiny file reader for your browser. Point it at a folder and read Markdown, JSON, source code and more in a clean dark interface. Pages reload on their own when files change.

Python standard library only. No install step, no build step, no background services.

## Features

- **Made for reading.** Markdown is rendered with a GitHub Dark look. JSON is pretty-printed. Source code is syntax highlighted. Minified JavaScript is formatted automatically.
- **File explorer.** A folder tree on the left makes it quick to move between files. Folders load only when you open them, long names are truncated cleanly, and the current file is highlighted. Drag the panel edge to resize it, close the panel to give the page full width, or reopen it from the button at the top left. Folder URLs open a clean landing page instead of a separate file table.
- **Edit Markdown.** Click **Edit** on any Markdown file to switch straight to Raw with an editor. Save with the button or `Ctrl`+`S`; only Markdown files can be written. Leaving with unsaved changes asks for confirmation.
- **Copy all and back to top.** Raw Markdown has a **Copy all** button. After scrolling down, a round arrow button appears above Settings and jumps back to the top.
- **Copy on select.** Select text with the mouse and release; it is copied straight away, like in a terminal. A small **Copied** notice confirms it, and the selection stays in place.
- **Works with real-world JavaScript.** Minified files, bundles, ES modules, JSX, obfuscated code and `.map` source maps are all handled. Formatting and highlighting run in a background worker, so the page stays responsive on large files.
- **Settings panel.** Zoom, word wrap, the Markdown contents box and the Preview/Raw switch are grouped behind one floating button, so the page stays clean.
- **Contents box for Markdown.** Open it from the settings panel or with `t`. Pick a heading to jump straight to that section.
- **Word wrap toggle.** Turn wrapping on or off from the settings panel or with `w`, like in VS Code. Wrapped text reflows as you resize the window.
- **Per-tab zoom.** Zoom in and out from the settings panel. The zoom level belongs to the tab, so other tabs and your browser's own zoom are not affected.
- **Preview / Raw switch.** Flip between the rendered view and the exact file contents from the settings panel, or press `p` / `r`.
- **Automatic reload.** Create, edit, rename or delete a file and the page refreshes. Your scroll position is kept.
- **Responsive.** Comfortable in narrow and half-screen windows as well as full screen.
- **Light on resources.** File watching uses the Linux kernel (inotify), so nothing polls. Rendering happens in the browser, and libraries are only downloaded when a file needs them. Long code is split into blocks, and the browser only lays out the blocks near the viewport, so word wrap and zoom stay fast even on large files.
- **Free port.** A random free port is chosen on every start, so it never conflicts with your other servers.
- **Safe by default.** Listens on `127.0.0.1` only and never serves anything outside the folder you chose.

## Requirements

- Linux (uses inotify). Developed for Ubuntu 26.04 LTS.
- Python 3.9 or newer (included with Ubuntu).
- A modern browser (Firefox or a Chromium-based browser).
- Internet access the first time you preview Markdown, JSON, code or minified JavaScript.

## Installation

Clone or download this repository, then run these commands from the project folder:

```bash
cd live-reader && ln -s "$PWD/live_reader.py" ~/.local/bin/livereader
```

## Usage

```bash
livereader                  # serve the current directory
livereader ~/notes          # serve a specific directory
livereader --help
```

The server prints its address, for example:

```
Serving  /home/you/notes
Local    http://127.0.0.1:43127/
Press Ctrl+C to stop.
```

Open the address in your browser and choose a file from the explorer.

### Reading controls

| Control | Action |
| --- | --- |
| File explorer button (top left) | Open the left file tree; close it with the `×` inside the panel |
| Explorer edge | Drag left or right to resize the tree; double-click to reset the width |
| Settings button (bottom right) | Open the panel with the zoom, word wrap, contents and view controls |
| `−` / `100%` / `+` | Zoom out, reset, zoom in |
| Word wrap **On** / **Off** | Turn word wrap on or off |
| Contents **Open** / **Close** (Markdown only) | Open or close the list of sections |
| View **Preview** / **Raw** | Switch between the rendered view and the exact file contents |
| **Edit** (Markdown only) | Switch to Raw and open the editor |
| **Copy all** (Markdown Raw) | Copy the whole file |
| **Save** / **Cancel** | Save edits (`Ctrl`+`S`) or discard them |
| Back-to-top arrow | Appears above Settings after scrolling; click it to return to the top |
| `+` `-` `0` | Zoom in, zoom out, reset zoom |
| `w` | Toggle word wrap |
| `t` | Open or close the contents box |
| `p` / `r` | Switch to Preview / Raw |

Zoom, word wrap, the explorer's open state and width, and expanded folders are remembered per tab. Word wrap is on by default.

Selecting text with the mouse copies it as soon as you release the button. A small **Copied** notice appears, and the selection is left untouched so you can still press `Ctrl`+`C` if you prefer.

### File explorer

The tree on the left mirrors the folder you are serving. Click a folder to expand it and a file to read it; the file you are viewing is highlighted, and the folders above it open automatically. Folders are loaded one at a time as you open them, so a large tree stays cheap. Long names end with an ellipsis and show the full name on hover.

Drag the divider on the explorer's right edge to make the panel wider or narrower; the width is remembered for the tab. Double-click the divider to return to the default width, or focus it and use the arrow keys (hold `Shift` for larger steps). On narrow windows the explorer becomes an overlay and closes when you click outside it. The panel opens by default on wide windows; close it with `×` and reopen it with the button at the top left. Heavy folders such as `.git` and `node_modules` are left out of the tree.

Opening a folder URL shows a short landing page pointing to the explorer. Folder navigation happens in the tree itself, so there is no separate table of names, sizes and dates.

### Editing Markdown

Open a Markdown file and click **Edit** in the header. The reader switches to Raw and shows a plain-text editor. Save with the **Save** button or `Ctrl`+`S`, and use **Cancel** or `Esc` to discard changes; unsaved changes also prompt before you leave the page. Only `.md` and `.markdown` files are accepted by the save endpoint. While you are editing, automatic reload is paused so a change elsewhere cannot overwrite your text.

### Supported files

| Type | Behaviour |
| --- | --- |
| Markdown (`.md`, `.markdown`) | Rendered, with a contents box and highlighted code blocks; editable in Raw view |
| JSON (`.json`, `.map`, `.geojson`, `.webmanifest`) | Pretty-printed and highlighted |
| JavaScript (`.js`, `.mjs`, `.cjs`, `.jsx`) | Highlighted, formatted first if minified |
| Other code (TypeScript, Python, shell, CSS, YAML, Go, Rust, SQL and more) | Highlighted |
| Plain text (`.txt`, `.log`, `.csv`, unknown text files) | Shown as text |
| Images (PNG, JPEG, GIF, WebP, SVG and more) | Shown on a dark background |
| PDF, audio, video | Opened in the browser's own viewer |
| HTML | Served as a normal web page with auto-reload added |
| Anything else | A notice instead of a broken page |

A folder that contains an `index.html` serves that page instead of the explorer landing page.

### Size limits

The browser has to hold a whole file as text, so large files are handled in steps. All limits are constants at the top of `livereader.py`.

| Limit | Default | What happens above it |
| --- | --- | --- |
| Render | 10 MiB | A notice with a **Render anyway** link (it may be slow) and a link to the raw file |
| Save (Markdown) | 20 MiB | The save request is rejected |
| Format (minified JS, JSON) | 8 MiB | The file is shown as-is, not reformatted |
| Highlight | 3 MiB, measured after formatting | The text is shown without colours and a **Highlight anyway** button appears |

Highlighting is also skipped for files that contain lines longer than 20,000 characters, with the same button to override it.

## How it works

- The server is a small `ThreadingHTTPServer` from the standard library.
- File changes are detected with inotify through `ctypes`. A single thread sleeps in the kernel until something changes, then tells open pages to reload through a Server-Sent Events stream.
- The server never parses or highlights files. It sends the raw file and the browser renders it. Formatting and highlighting of code run in a Web Worker so they never freeze the page.
- Long code is split into fixed-size blocks. The browser only lays out the blocks near the viewport, so changing word wrap or zoom does not reflow the whole file.
- The file explorer fetches one folder at a time from `/__tree`. Only expanded folders are loaded, the open folders are remembered for the tab, and the panel width is stored alongside them.
- Markdown saves go to `/__save`, which checks the path, accepts only Markdown extensions, and replaces the file atomically so a failed write cannot leave it half-written.
- The browser loads these libraries from [jsDelivr](https://www.jsdelivr.com/) at pinned versions, only when a file needs them, and caches them afterwards:
  - [marked](https://github.com/markedjs/marked) renders Markdown.
  - [DOMPurify](https://github.com/cure53/DOMPurify) sanitizes the rendered Markdown.
  - [highlight.js](https://highlightjs.org/) highlights code.
  - [js-beautify](https://github.com/beautifier/js-beautify) formats minified JavaScript.

  Python has no equivalents in its standard library, and doing this in the browser keeps the server's CPU and memory use close to zero. Without internet access you still get the explorer, plain text, images and HTML pages, and everything else falls back to plain text.
- Zoom, word wrap, the explorer's open state and width, expanded folders and scroll position are stored in the browser's `sessionStorage`, which is private to each tab.

## Security notes

- The server listens on `127.0.0.1` only. Other devices cannot connect.
- Every path is resolved to a real path and must stay inside the folder you serve. Symlinks that point outside it are hidden and blocked. The same check applies to explorer requests and saves.
- Only Markdown files can be saved, and the save endpoint requires a custom request header. A cross-site page cannot send that header without a CORS preflight, which the server does not allow.
- Rendered Markdown is sanitized before it is displayed.

## Limitations

- Linux only.
- Reader views are chosen from the `Sec-Fetch-Dest` header that modern browsers send. Tools such as `curl` always receive the raw file. `?raw=1` on any URL returns the raw file as well.
- Obfuscated JavaScript is formatted and highlighted, but it is not deobfuscated. Packed code such as `eval(function(p,a,c,k,e,d){...})` stays packed.
- Very large highlighted files use a lot of browser memory, because every coloured token becomes a page element. Turning word wrap off also makes big files lighter to display.
- The JSON preview is re-serialized by the browser, so integers above 2^53 lose precision. Use the Raw view for exact values.
- Each open tab holds one event connection, and browsers allow about six connections per host. More than six tabs on the same server can stall.
- Folders such as `.git` and `node_modules` are not watched, so changes inside them do not trigger a reload.
- Watching very large trees can hit the kernel's inotify watch limit. A warning is printed if that happens.
