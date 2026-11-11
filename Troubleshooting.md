# Troubleshooting

## A `.mp4` video does not play

VS Code ships without proprietary codecs, so H.264 `.mp4` files may not play. Convert the video to `.webm`.

## Code is not highlighted, or Mermaid diagrams show as text

highlight.js and Mermaid load from cdnjs.cloudflare.com when the preview opens. Without a network connection they do not load. The rest of the preview, including the **Edit Source** and **Contents** buttons, still works. Math does not depend on the network, because KaTeX is bundled with the extension.

The Inter and JetBrains Mono fonts also load from Google Fonts, so offline the preview falls back to other fonts.

## A Mermaid diagram shows an error box

The diagram has a syntax error. Mermaid shows its own error box until the diagram is valid.

## A local image or video does not show

- Check the path is relative to the folder that holds the `.md` file.
- Encode spaces in Markdown image paths as `%20`, for example `![](assets/my%20image.png)`. Raw `<img>` tags can use the plain name.

## An embedded page does not load

Only YouTube iframes (`youtube.com` and `youtube-nocookie.com`) are allowed. Other iframes are blocked by the preview's content security policy.

## A link does nothing

The preview only opens `http:`, `https:` and `mailto:` links externally. Links with other schemes are ignored.

## Checkboxes cannot be ticked

Task list checkboxes are display only. Edit the source to change them.

## I want to edit, not preview

Press **Edit Source**, or right-click the file and choose **Open With** then **Text Editor**. See [Usage](Usage#editing-the-source).
