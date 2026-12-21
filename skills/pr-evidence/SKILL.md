---
name: pr-evidence
description: Load it when a PR needs screenshots or a video. How to capture before/after evidence, upload it to GitHub, check the links, and present it in the PR description.
---

# PR evidence

The rule that every UI PR carries screenshots is in my general rules. This skill is how to do it.

If you run into difficulty getting the evidence, report that to the user or your Director. That's an issue that needs to be fixed.

## Capture

- **Before and after.** Before from the PR's base branch, after from its head. Use the same data, the same viewport and the same theme in both, so the difference is the change.
- **Theme:** default to **light mode**. Capture both light and dark only when there is brand-new UI or a convincing reason to show both (such as theme-specific styling or contrast fixes).
- **Every state the PR touches:** empty, loading, error, the populated case, and any state the change adds. If a state is hard to reach, say so rather than skip it silently.
- **Context once, then crops.** Show one full-screen capture per view so the reviewer can see where the change lives; for small or repeated state changes on that same view, zoomed-in crops are enough — don't include both a full-screen and a zoomed-in pair for every change. Use `ffmpeg` (for example `ffmpeg -loglevel error -i in.png -vf crop=W:H:X:Y out.png`) or `python3` without assuming `python` or `PIL` is installed.
- **Let animations and theme switches settle before snapping.** Wait ~400ms after triggering toasts, popovers, or transitions, and verify the rendered theme from pixels or DOM before naming files (some apps override `prefers-color-scheme` with stored theme preferences). Inspect saved frames for transient "Refreshing"/"Reconnecting" banners or private hostnames before uploading.
- **Motion, timing or an interaction sequence needs a short video.** Record an MP4 with the Browser panel (`preview_recording_start`, then `preview_recording_stop`), not a GIF.
- **Use an isolated dev server in your own worktree.** In the J5 repository, that is the test home the `j5-live-test` skill sets up, never a copy of real data. Elsewhere, seed it with realistic test data. Never capture from, or point a browser at, a live install.
- **Check each file is what it claims to be** before uploading: `file shot.png` should say "PNG image data", and `file clip.mp4` should say "ISO Media". Tools sometimes write JPEG or WebP bytes under a `.png` name, which GitHub won't render.

## Upload

### Default: `gh --attach` (any repo you have write access to)

Use `gh pr create --attach` or `gh pr edit --attach` (supported in `gh` 2.99+; also works on `gh issue create/edit/comment`). This is the sanctioned exception to preferring `pull_request_*` MCP tools when a PR body carries media.

1. Read the current PR description first when editing an existing PR so you keep every other section (such as `## Council review`) intact, and write the updated body to a local file (for example `/tmp/pr-body.md`).
2. Reference each local file inline in that Markdown file:
   - Images: `![Viewer search with no matches, after](/abs/path/after.png)` (the alt text stays as written).
   - Videos: attach with `--attach` (don't reference inside a `<video>` tag — `gh` won't rewrite it), then wrap the appended hosted URL in `<video src="https://…" title="What it shows"></video>` on its own line and remove the bare URL line. Never append `#alt` to a video `--attach` argument.
3. Run one command with repeatable `--attach` flags (up to 50 files per command):
   ```bash
   gh pr edit <n> --body-file /tmp/pr-body.md \
     --attach /abs/path/before.png \
     --attach /abs/path/after.png \
     --attach /abs/path/demo.mp4
   ```
   `gh` uploads the files, rewrites each matching path in the body to its hosted GitHub asset URL in place, and updates the PR. Any attached file not referenced in the body is appended at the end (use `'./file.png#Alt text'` if appending an image).
4. Check the exit status: if some attachments fail, `gh` still saves the ones that succeeded and exits non-zero. Re-attach only the failed files.

Never commit screenshots or videos to the PR's own branch.

### Fallback: browser comment box (external repos without write access)

`gh --attach` requires write access to the target repository, so it fails on fork PRs to external repos you don't maintain. In that case only, upload through the PR's comment box in the Browser panel without posting the comment:

1. Open the PR (or its issue) in the Browser panel under the **"GitHub Video Upload"** profile. Open nothing else under that profile. If it's signed out, ask me to sign in.
2. Click the comment box ("Leave a comment"), then its **"Paste, drop, or click to add files"** button. A file picker opens.
3. Answer it with `preview_act`, `action: "upload"`, and every file's absolute path in `paths`. Several files go in one call (at most 20 files per batch).
4. Wait until the box holds one `github.com/user-attachments/assets/…` URL per file, and read them with `preview_evaluate` on `textarea[placeholder="Leave a comment"]`. GitHub writes an `<img>` tag for each image and a bare URL for each video. If the count doesn't match the files, post nothing: retry once, then report it.
5. Empty the box (select all, delete) and check it's empty. Never submit it.
6. Put the URLs in the PR description, wrapping each video URL in `<video src="https://…" title="What it shows"></video>` on its own line.

An upload through the comment box stays private (a signed-out GET returns 404) until a description embeds it, and we can't delete it ourselves afterwards, only GitHub Support can. Upload only what goes in the PR.

## Check the links

Check repository visibility first (`gh repo view --json visibility -q .visibility`):

- **Public repo:** once the description is saved, a signed-out `curl -sL -o /dev/null -w '%{http_code} %{content_type}' <url>` shows `200 image/png` (or another `image/` type) for an image and `200 video/mp4` for a video. It can take a few seconds to turn from 404 to 200. Use GET: a HEAD request gets 403.
- **Private repo:** signed-out requests to `github.com/user-attachments/assets/…` always return `404` — never poll them. Verify instead by fetching the rendered PR HTML (`gh api repos/<owner>/<repo>/pulls/<n> -H 'Accept: application/vnd.github.html+json' -q .body_html`) and checking that the rendered signed CDN URLs return `200`, or by loading the PR in an authenticated Browser panel tab and confirming every `<img>` has `complete && naturalWidth > 0`.

## Present

- Before/after pairs in the PR description, each with a one-line caption saying which state it shows.
- Alt text names the caption and the side: `alt="Viewer search with no matches, after"`, not `alt="After"` or the file name GitHub filled in. Give every `<video>` a `title` saying what it shows, the same way. Viewers that show media on their own, like J5's, show only the alt text or title.
- When a later push changes the UI, replace the images in the description, uploading new files under new names. Don't post a new "evidence" comment on every push.
- Keep captions to what the image shows. Commit SHAs, temp paths, fixture receipts and capture logs bury the images.
- If you couldn't capture something, say so in the description. Never imply a UI was verified when it wasn't.
