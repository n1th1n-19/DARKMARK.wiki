# Architecture

darkmark is a custom read-only editor built on the VS Code `CustomReadonlyEditorProvider` API. The extension host renders Markdown to HTML, and a webview shows it.

## Files

| Path | Role |
|---|---|
| `package.json` | Manifest: the `darkmark.preview` custom editor for `*.md` and the `darkmark.openAsText` command |
| `src/extension.ts` | Entry point. Registers the custom editor and the command |
| `src/MarkdownEditorProvider.ts` | Opens a file in a webview, handles messages from it, and refreshes it on edits and disk changes |
| `src/markdownEngine.ts` | Renders Markdown to a full HTML page, or to a fragment for live updates |
| `media/preview.js` | Runs inside the webview: highlighting, copy buttons, Contents panel, Mermaid, link clicks |
| `media/preview.css` | The dark theme |
| `media/logo.svg`, `media/logo.png` | Logo, used for the extension icon and the preview tab |
| `test/fixture.md` | A manual test document covering every v2 feature |

## Rendering

`src/markdownEngine.ts` configures markdown-it with raw HTML, linkify and typographer, and adds:

- KaTeX through `@vscode/markdown-it-katex`, including fenced `math` blocks.
- A highlight hook that wraps code in `<pre class="code-block">`, or `<pre class="mermaid">` for Mermaid. Highlighting itself happens in the webview.
- A core rule that gives each heading a GitHub-style id.
- An image rule that turns video and audio file extensions into `<video>` and `<audio>` players.
- A post-processing step that turns `[ ]` and `[x]` list items into disabled checkboxes.

The page sets `<base href>` to the Markdown file's folder, so relative images, media and links resolve next to the file.

## Webview security

- `localResourceRoots` allows the extension folder, the Markdown file's folder and the workspace folders.
- A content security policy allows scripts only with a per-render nonce. Only darkmark's own script tags carry it, so scripts in the Markdown cannot run.
- Images and media may load from the webview, `https:` and `data:`. Frames may load only from YouTube.
- Links are routed by the extension. Only `http:`, `https:` and `mailto:` links are handed to the operating system.

## Live updates

- Edits in a text editor with the same file open send a re-rendered fragment to the webview.
- A file system watcher re-reads the file when it changes on disk, unless a text editor holds unsaved edits.
- A counter stops a slow disk read from overwriting newer content.
- After each update, `preview.js` re-runs highlighting, copy buttons, the Contents panel and Mermaid.

The webview keeps its state when hidden (`retainContextWhenHidden`).

## External resources

| Resource | Source |
|---|---|
| highlight.js 11.9.0 and atom-one-dark theme | cdnjs.cloudflare.com |
| Mermaid 11.15.0 | cdnjs.cloudflare.com |
| Inter and JetBrains Mono | Google Fonts |
| KaTeX CSS | Bundled from `node_modules/katex` |
