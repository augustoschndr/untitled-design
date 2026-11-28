# Reference board

The default way to collect design references for any app or website we build. Every project gets a references thread, and that thread starts by publishing this board.

People drop images, write a description of what they like and why, tag each one, and talk it through with Claude in comments. Claude reads the board, replies, and files the references into the repo.

## Set it up (Claude)
1. Copy `board.html`. Replace `{{PROJECT}}` with the product name.
2. Edit `LAYERS` (the `CONFIG` comment) to the areas of this project. Ask which areas exist before guessing. Keep `general` last.
3. Publish it as an Artifact with `capabilities: {db: {}, assets: {}, user: {}, comments: {}}`. Share the link in the thread.
4. If the project has a Figma file, offer the Figma connector too. Read frames from it instead of asking for exports.

## Data shape
- `refs/{id}`: `assetId`, `kind` (`style` or `sketch`), `layer`, `note` (the description), `fileName`, `author`, `createdAt`, `commentCount`, `claudeReplied`, `awaitingClaude`.
- `refs/{id}/comments/{cid}`: `text`, `author` (a viewer id, or `claude`), `createdAt`.
- `meta/handoff`: `sentAt`, `total`, `missing`, `viaComment`, `awaitingClaude`. Written by the "Send to Claude" button.
- The image is served at `/_blob/{assetId}`.

## Hand-off
The "Send to Claude" button at the bottom posts a comment to Claude on the board, which wakes the session watching it. If that can't reach a session, the page asks the person to say "done" in the thread. Either way `meta/handoff` is set; clear `awaitingClaude` once you've reviewed.

## Read and reply (Claude)
- List `refs` with ArtifactData. Fetch an image with the Artifact `read` action, `path` set to the `assetId`.
- To reply, write a comment doc with `author: "claude"`, then update the ref with `claudeReplied: true`, `awaitingClaude: false` and the new `commentCount`.
- Look first at refs with `awaitingClaude: true` or with an empty `note`.

## Filing
- Project areas go to that repo's `docs/design/references/<area>.md`, with the image in `docs/design/references/screens/`.
- `general` goes to untitled-design `taste/references/`, with no brand details.
- Each entry: image path, the description in the person's words, then what to take from it (layout, density, type, color, motion).
