---
name: commit-push-pr
description: Commit the current work, push a work branch, and open a GitHub pull request directly, without checks or hooks, showing visible changes with screenshots or recordings hosted through host-files. Use only when the user explicitly asks to commit, push, and open a PR, or invokes commit-push-pr.
---

# Commit, Push, and Open a PR

Invoking this skill authorizes creating a work branch when needed, committing, pushing it, and opening one pull request against the default branch. Do not merge, enable auto-merge, force push, or push to the default branch.

Go straight to the branch, staging, commit, push, and PR actions. Do not run tests, lint, typechecks, builds, validation, scans, pre-flight checks, fetches, authentication probes, or routine inspection before or after these actions. Do not discover or run project checks, fix unrelated issues, or wait for CI. Capturing screenshots or recordings for the PR description, as described below, is not a check and is part of this skill.

Use the conversation to choose the files, commit message, and PR description. Only read changed-file names, a diff, or branch metadata if needed to carry out the requested actions; do not turn that into a review or audit.

1. Use `git branch --show-current` and discover the default branch with `gh repo view --json defaultBranchRef -q .defaultBranchRef.name` only if those names are not already known. If needed, fall back to `git symbolic-ref --short refs/remotes/origin/HEAD`, removing the `origin/` prefix.
2. Choose the PR branch name using these rules, in order:

   - On a long-lived branch other than the repository's default, such as `develop`, `staging`, `release/*`, or `production`, stop and ask the user, notifying them with `tgn`.
   - Keep an existing non-default work branch only if its name follows `<type>/<slug>`, where `<type>` is one of `feat`, `bugfix`, `refactor`, `docs`, or `chore`, and `<slug>` describes the work in concise lowercase kebab-case.
   - On the default branch or any other branch, including `feature/*`, `automation/*`, and `t3code/*`, choose an allowed name and create it with `git switch -c <chosen-branch>`. Preserve the original branch; do not rename it.
   - Record the chosen name as `pr_branch` and retain that exact value for the remaining commands, including across separate shell invocations. The allowed-prefix rule takes precedence over preserving the current branch name. An existing or automatically assigned name is never an exception. Never push or open a PR using the reserved `feature/`, `automation/`, or `t3code/` prefixes, which belong to gh-agent.
   - If another tool later renames the local branch, continue using the recorded `pr_branch` as the remote destination and PR head. Do not replace it with a later `git branch --show-current` result.

3. Stage the current work with `git add -- <paths>`. Use `git add -A` only when the user wants all changes committed. Leave unrelated changes out and never force-add ignored files. Keep screenshots and recordings intended for the PR description out of the commit; host them with the `host-files` skill instead.
4. Make one commit with a concise imperative message using `git -c core.hooksPath=/dev/null commit -m "<message>"`. Add no co-author trailer or tool attribution. If there is nothing to commit, continue to the push.
5. Push the current commit to the recorded PR branch with `git -c core.hooksPath=/dev/null push -u origin "HEAD:refs/heads/$pr_branch"`.
6. If a PR for the recorded `pr_branch` is already known, add any intended media as described below and report its URL. Otherwise create one directly:

   ```bash
   gh pr create --base <default> --head "$pr_branch" --title "<title>" --body-file - <<'PR_BODY'
   <Concise summary>

   <Screenshots or recordings, when applicable>

   Checks were not run as requested.
   PR_BODY
   ```

   Pass a concise summary directly through stdin using `--body-file -` and a quoted heredoc. Do not create temporary files or add cleanup commands. State that checks were not run as requested; do not claim validation. Add `Closes #<number>` only when the user named that issue. Open it ready for review unless the user requested a draft. Add no reviewers, assignees, labels, milestone, or tool attribution unless requested. If creation reports an existing PR, report that URL instead of creating another.

## Screenshots and recordings

Show the change in the PR description whenever it is visible to someone using or running the
software:

- **UI changes** (web, mobile, desktop, emails, rendered documents): screenshots, with a before
  and after pair when behaviour or layout changed, or a short screen recording when motion,
  navigation or timing matters. Use the browser, device or screenshot tools available in the
  session.
- **CLI, terminal or server behaviour**: use the `record-terminal` skill for a short recording,
  or paste a brief text excerpt of the output when that shows it as well.
- **No visible effect** (refactors, internal APIs, docs, config, tests): no media; do not invent
  any.

Use evidence already supplied in the conversation first. Capture new evidence only for what the
PR changes, against safe local or demo data, and keep secrets, tokens and personal data out of
frames. If capturing is impossible in the session (no display, device or running app), say so
in the PR description instead of blocking the PR.

Host every file with the `host-files` skill, using a context such as `<repo>-pr-<number>` or,
before the PR exists, `<repo>-<branch-slug>`. Never commit evidence media, create releases,
push media branches, or use `gh --attach` or other hosting. Then reference the returned URLs in
the body:

- Images: `[<img src="<url>" width="480">](<url>)` or `![What it shows](<url>)`. Combine each
  before/after pair into one image with `host pair` so the page loads one
  image per change.
- Videos: link each `.mp4` URL with a short description; external videos do not play inline on
  GitHub.

For a new PR, include the references in the body passed to `gh pr create`. For an existing PR,
add them while preserving its description, e.g. read it with
`gh pr view <PR-URL> --json body -q .body`, append the media section, and write it back with
`gh pr edit <PR-URL> --body-file -`. If hosting fails, open or keep the PR without that media
and report the failure; do not retry in a loop.

Disable hooks only for the commit and push commands; do not change persistent Git configuration. If an action fails, stop and report the error instead of repairing, pulling, rebasing, resetting, or retrying around it.

Report the recorded PR branch, commit, and PR URL from the command output, then send a `tgn` completion notification with the PR URL. If blocked, report the failure and notify with `tgn`.
