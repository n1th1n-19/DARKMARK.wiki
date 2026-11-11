# Usage

## Opening a file

darkmark registers itself as the default editor for files matching `*.md`. Open any `.md` file and it appears as a rendered, dark-themed preview. There is nothing to configure.

Each file opens in at most one darkmark preview at a time.

## The preview controls

| Control | Where | What it does |
|---|---|---|
| **Edit Source** | Bottom-right corner | Reopens the file in the default text editor |
| **Contents** | Bottom-left corner | Shows or hides a list of h1, h2 and h3 headings. Click one to jump to it. Hidden when the file has no such headings |
| **Copy** | On each code block | Copies the block's code. The label changes to "Copied" for a moment |

## Editing the source

The preview is read-only. To edit the raw Markdown, use either:

- the **Edit Source** button in the bottom-right corner of the preview, or
- right-click the file, choose **Open With**, then **Text Editor**.

**Open With** also switches back to the darkmark preview.

## Live updates

The preview refreshes:

- while you type in a text editor that has the same file open, and
- when the file changes on disk, for example after a `git checkout` or a change made by another tool.

If the file has unsaved edits in a text editor, those edits win over the file on disk.

## Links

Clicking a link in the preview does the following:

| Link | Result |
|---|---|
| `#anchor` | Scrolls to that heading in the preview |
| A relative `.md` or `.markdown` file | Opens it in darkmark |
| Any other relative file | Opens it in VS Code |
| `http:`, `https:` or `mailto:` | Opens it outside VS Code, in your browser or mail app |

Relative links resolve against the folder that holds the `.md` file. Links with any other scheme are ignored.
