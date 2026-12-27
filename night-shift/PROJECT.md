# Projects and their hosts

Shared by `/day-shift` and `/night-shift`.

## The project profile

Each project describes itself in its agent instructions (`AGENTS.md`, or `CLAUDE.md` if that is what it uses):

```markdown
## Shifts
- Issues: github owner/repo
- Code: gitea owner/repo, login <tea login>, remote origin, base main
- Spec: <issue, file or "none">
- Setup: <command that prepares a fresh worktree>
- Check: <the one command that must pass before a merge>
- Final check: <optional: slower full suite, as a command or how to start it on CI, run once on the merged base at the end of the shift>
- Run: <how to start and reach the app>
- CI: <yes or none>
```

**Issues and code are separate and may be on different hosts.** Take each from its own line, and never infer one from the other.

If the section is missing, work it out from `git remote -v`, `gh auth status`, `tea logins list`, recent issues on each host, the README, the CI config and the package scripts. During the day shift, show the user the result, confirm which host holds the issues if there is any doubt, and write the section. It must be on the base branch before a night shift. During the night shift, a missing section stops the preflight.

## Labels

`ready-for-agent` (the night shift may build it), `needs-info` (waiting for a decision from the user), `needs-triage` (noticed, not yet considered). Create any that are missing on the issue host.

## Commands

Always pass the repo explicitly, as the CLIs otherwise guess from the git remote, which is wrong when hosts are mixed. For `tea`, also pass `--login`. Write long text to a temporary file first.

| | GitHub (`gh … --repo O/R`) | Gitea (`tea … --repo O/R --login L`) |
|---|---|---|
| List ready issues | `gh issue list --label ready-for-agent --limit 100 --json number,title,labels,body` | `tea issues list --labels ready-for-agent --limit 100 --fields index,title,labels,body --output json` |
| Read an issue | `gh issue view N --json title,body,state,labels,comments` | `tea api repos/O/R/issues/N`, and `…/N/comments` |
| Create an issue | `gh issue create --title T --body-file F --label L` | `tea issues create --title T --description "$(cat F)" --labels L` |
| Edit the body | `gh issue edit N --body-file F` | `tea issues edit N --description "$(cat F)"` |
| Swap labels | `gh issue edit N --remove-label A --add-label B` | `tea issues edit N --remove-labels A`, then `--add-labels B` |
| Comment (issue or PR) | `gh issue comment N --body-file F` | `tea comment N "$(cat F)"` |
| Close an issue | `gh issue close N` | `tea issues close N` |
| Create a label | `gh label create NAME --description D --color HEX` | `tea labels create --name NAME --description D --color '#HEX'` |
| Open a PR | `gh pr create --head B --base BASE --title T --body-file F` | `tea pulls create --head B --base BASE --title T --description "$(cat F)"` |
| CI result | `gh pr checks N --watch` | `tea api repos/O/R/commits/SHA/status` and read `state` |
| Squash-merge | `gh pr merge N --squash --match-head-commit SHA --subject T --body-file F` | `tea pulls merge N --style squash --title T --message "$(cat F)"` |
| Close a PR | `gh pr close N` | `tea pulls close N` |

Notes:
- `tea api` takes the repo in its path, and still needs `--login`.
- `tea pulls create` is the exception to passing the repo: run it inside the clone or worktree, without `--repo`, or it fails with "local repository required".
- On Gitea, a cancelled run also reports `failure`. Read each entry's `description` before treating it as a real failure.
- `gh pr checks` fails with "no checks reported" for a short while after a push. Wait and retry. On Gitea, an empty `statuses` list means the same.
- Delete a remote branch with `git push REMOTE --delete BRANCH` on either host.
- Link issues and PRs by full URL. Closing keywords such as "Closes #5" don't work across hosts and can close an unrelated issue with the same number, so close issues explicitly. The exception is a project whose instructions say its Gitea repo is mirrored to the GitHub repo that holds the issues: there `Closes #<n>` in a commit works once mirrored. Still confirm that the issue closed.
- Put worktrees in `.claude/worktrees/` in the repo, and add that path to `.git/info/exclude`.
- If a command's syntax is rejected, check its `--help`: these CLIs change.

## Permission to merge

Claude Code's auto mode blocks merging a PR that no human has approved. The user can allow it per repo with an entry in `autoMode.allow` in `~/.claude/settings.json` (project settings are ignored for this):

```json
"autoMode": {
  "allow": [
    "$defaults",
    "Merge Without Review exception: in HOST/OWNER/REPO only, squash-merging a pull request that the /night-shift skill opened in this session is allowed without human approval, once the project's check command, the independent reviewer subagent and CI (where the project has it) have all passed for that commit. This does not cover bypassing or disabling checks, or pull requests opened by anyone else."
  ]
}
```

`claude auto-mode config` shows what is in force. If the session is in auto mode and the repo has no entry, stop at preflight and show the user the entry to add. Adding it is the user's decision, repo by repo.
