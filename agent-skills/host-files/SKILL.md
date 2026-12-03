---
name: host-files
description: Publish local files (screenshots, recordings, logs, PDFs, any other file) at public URLs with the `host` CLI, which uploads them to the owner's pCloud Public Folder under random/<context>/. Use when the user asks to host, share or link files, or when another skill such as commit-push-pr needs hosted media for a PR, issue or message.
---

# Host files

Use the `host` CLI to upload files and hand back public URLs. It uploads to the pCloud Public
Folder under `random/<context>/` with rclone and prints `https://<context>.chain.bd/<path>` URLs. Run
`host help` for the full usage.

Anything uploaded is public: anyone with a URL can download the file.

## Before uploading

- Upload only what the user asked to share, or the media another skill needs. Never upload
  secrets, tokens, credentials, private keys, `.env` files, personal data, production customer
  data or anything the user called private. Inspect screenshots, recordings and logs for those
  first. When unsure whether something may be public, ask and notify the user with `tgn`.
- `host config` shows the URL pattern and whether the rclone remote exists. If `host` is missing,
  install it from the owner's dotfiles with `make bash-tools`. Never print, commit or share a raw
  `filedn.com/l...` pCloud base: it exposes a browsable listing of the whole Public Folder.

## Choose a context

A context uses 1–63 lowercase letters, digits or hyphens and starts and ends with a letter or digit,
for example `ledgeo-pr-1595`, `dotfiles-pr-42`, `ledgeo-issue-1237-logs` or
`<repo>-<branch-slug>-20261203`. Use a new context per PR, issue or share, and add to an existing
one only when it is yours for the same purpose.

Give files short, descriptive, lowercase names with an extension and without spaces
(`01-login-error.jpg`), so URLs stay readable.

## Commands

```sh
host up <context> <file-or-dir>...            # upload; prints one URL per uploaded file
host up -f md <context> <files>...            # print Markdown (![name](url) for images)
host up -f html <context> <files>...          # print <a><img width="480"></a> snippets
host up --append <context> <files>...         # add to a context that already has files
host pair before.png after.png 01-change.jpg  # labelled side-by-side image (-H <height>, default 760)
host ls [<context>]                           # list contexts, or a context's URLs
host url [-f md|html] <context> [<path>...]   # URLs without uploading
host rm -y <context> [<path>...]              # delete a context, or some of its files
```

`up` refuses a context that already has files unless `--append` is given (exit 4). A directory
becomes a subfolder named after it; `.` (or `dir/.`) uploads its contents into the context root.
An `index.html` at the context root is served at `https://<context>.chain.bd/`.
Inside directories it skips hidden files and files without an extension; a file named directly
must have one. It checks every URL returns HTTP 200 (8 at a time) unless given `--no-verify`, and
exits 5 with `FAILED(<code>) <url>` lines when one does not. Report failures; do not retry in a
loop. URLs go to stdout; progress and status go to stderr (`-q` silences them).

## Use the URLs

- Images: `![Login error, before and after](<url>)`, or `-f html` when a size is needed.
- Video: link the `.mp4` URL; external videos do not render as players on GitHub.
- For before/after evidence, combine each pair with `host pair` and host the result, so a page
  loads one image per change.
- GitHub proxies external images through camo. To confirm a PR or issue renders them, fetch its
  `body_html` (`gh api repos/<owner>/<repo>/pulls/<n> -H 'Accept: application/vnd.github.html+json'`)
  and expect HTTP 200 from each `camo.githubusercontent.com` image source.

## Remove

Delete hosted files only when the user asks, with `host rm -y`. Deleted files can stay
available from the proxy's edge cache and GitHub's camo cache for a while.

Report the context and the URLs.
