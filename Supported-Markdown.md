# Supported Markdown

darkmark parses Markdown with [markdown-it](https://github.com/markdown-it/markdown-it). This page lists what the preview renders, as implemented.

## Parser options

| Option | Effect |
|---|---|
| Raw HTML | Enabled. HTML tags in the Markdown are rendered |
| Linkify | Enabled. Bare URLs become links |
| Typographer | Enabled. Quotes and some character sequences become typographic equivalents |

Standard Markdown works as usual: headings, paragraphs, emphasis, lists, blockquotes, tables, horizontal rules, inline code and code blocks.

## Headings and anchors

Every heading gets a GitHub-style id: lowercase, punctuation removed, spaces turned into hyphens. Repeated headings get `-1`, `-2` and so on. Links such as `[Setup](#setup)` scroll to the heading. The **Contents** panel lists h1 to h3.

## Code blocks

Fenced code blocks are highlighted with highlight.js using the atom-one-dark theme. When a language is given, it shows as a badge on the block. Each block has a **Copy** button, shown on hover.

## Math

Math is rendered by KaTeX inside the extension:

````markdown
Inline: $x^2 + y^2 = r^2$

Block:
$$
\int_0^\infty e^{-x^2}\,dx = \frac{\sqrt{\pi}}{2}
$$

```math
E = mc^2
```
````

## Mermaid diagrams

Code blocks marked `mermaid` render as diagrams with Mermaid's dark theme:

````markdown
```mermaid
graph LR
  A --> B
```
````

An invalid diagram, for example while you are still typing it, shows Mermaid's own error box.

## Task lists

`- [ ]` and `- [x]` items render as checkboxes. They are display only and cannot be toggled.

## Images, video and audio

Relative paths resolve against the folder that holds the `.md` file, including files outside the workspace.

| Markdown | Renders as |
|---|---|
| `![alt](shot.png)` | An image |
| `![](clip.webm)` | A video player. Extensions: `.mp4`, `.m4v`, `.webm`, `.mov`, `.ogv` |
| `![](song.mp3)` | An audio player. Extensions: `.mp3`, `.wav`, `.ogg`, `.oga`, `.m4a`, `.flac` |
| `<img>`, `<video>`, `<audio>` | As written |
| `<iframe>` from `youtube.com` or `youtube-nocookie.com` | An embedded YouTube player |

Remote images over `https:` and `data:` URLs also load. Other iframes are blocked.

VS Code ships without proprietary codecs, so H.264 `.mp4` files may not play. Use `.webm` for reliable playback.

## Theme

The preview uses a fixed GitHub-style dark palette. It does not follow the VS Code color theme.

| Token | Color | Used for |
|---|---|---|
| Background | `#0d1117` | Page |
| Surface | `#161b22` | Code blocks, alternate table rows, diagrams |
| Border | `#30363d` | Borders and scrollbar |
| Text | `#e6edf3` | Body text |
| Muted | `#8b949e` | Secondary text |
| Accent | `#58a6ff` | Links and hover states |

Body text uses Inter and code uses JetBrains Mono, loaded from Google Fonts.

## Scripts in the Markdown

Only darkmark's own scripts run in the preview. Script tags in the Markdown do not run.
