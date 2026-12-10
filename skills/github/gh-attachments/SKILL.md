---
name: gh-attachments
description: Attaches images or videos to GitHub issues, pull requests and comments through `gh`. Use when an issue, PR or comment should include a screenshot or recording, and before concluding that gh can't upload files.
---

`gh` can upload images and videos with the `--attach` flag, starting in v2.99.0. These commands support it:

- `gh issue create`, `gh issue edit`, `gh issue comment`
- `gh pr create`, `gh pr edit`, `gh pr comment`

Run `gh <command> --help` for the details. If `--attach` isn't in the help output, the installed `gh` is older than v2.99.0 and needs an upgrade.

## Image height

GitHub shows a large image as wide as the comment column, so a tall image, such as a phone screenshot, can run several screens high. Keep each image at most 640px tall on the page:

1. Read the image's width and height in pixels.
2. If the height is 640 or less, reference the image with markdown: `![alt](./file.png)`.
3. If the height is over 640, size the image with an `<img>` tag whose `width` is `640 × pixel width ÷ pixel height`, rounded down. Set only `width`; the browser scales the height to match.

`--attach` replaces markdown references such as `![alt](./file.png)` with the uploaded URL. It leaves `<img src="./file.png">` untouched and appends the file to the end of the body. To size an image, attach it in two steps:

1. Create the issue, PR or comment with `--attach` and markdown references.
2. Read back the body, which holds the uploaded URLs. Replace each oversized image's `![alt](url)` with `<img src="url" width="W" alt="alt">`, then edit the issue, PR or comment.

Videos need no sizing: GitHub limits the video player to 640px tall. GitHub removes `<video>` tags, so reference videos with markdown.
