# tstack

Fork of [t3dotgg/tstack](https://github.com/t3dotgg/tstack) by Theo Browne, tailored to one workflow.

The skills work in Claude Code and Codex.
Some skills use [T3 Code](https://github.com/pingdotgg/t3code) features when they are available, and use native tools when they are not.

## Skills

Every skill runs only when you name it.
The model does not start a skill on its own.

| Skill | Invoke | What it does |
| --- | --- | --- |
| `ship-pr` | `ship-pr`, `ship-pr merge`, `ship-pr carbon` | Takes a change to a proven, reviewed PR that is ready to merge. With `merge`, it also merges the PR. It reviews with `fable-loop`, or with `carbon-loop` when you pass `carbon`. |
| `fable-loop` | `fable-loop` | Reviews a change with Claude Fable in a loop until both agents agree. |
| `carbon-loop` | `carbon-loop` | Reviews a change with Gemini 4 Carbon in a loop until both agents agree. |
| `review-council` | `review-council` | Gets review from Claude Opus, Claude Fable, and Gemini 4 Carbon, and loops until they agree. |
| `babysit-pr` | `babysit-pr` | Watches a PR through CI and review bots, and fixes the real findings. |
| `refresh-pr` | `refresh-pr` | Rebases an old PR and decides whether it should still exist. |
| `resume-thread` | `resume-thread` | Gets you back into an old thread. It recommends a drop for obsolete work, or refreshes the work and summarizes where it stands. |
| `takeover` | `takeover` | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |

## Changed from upstream

- Five skills have new names, and each name says what the skill does.
- `ship-pr` stops at "ready to merge" by default. Pass `merge` to merge the PR.
- The upstream PR-filing and comment-format skills are removed. PR bodies and comments use the optional `com` or `pr` skills.
- PRs, commits, and comments carry no model or agent attribution.
- The only non-Claude model is Gemini 4 Carbon, in `carbon-loop` and `review-council`. Implementation subagents use Claude Opus.
- The `review-council` members are fixed. Its score table goes in the final reply, and the PR description stays unchanged.
- Agents never approve a deployment gate or start a production deploy.
- A permanent test lands only when you ask for tests.
- `resume-thread` asks before it closes a PR or issue, or comments on a teammate's PR.

## Dependencies between skills

A skill calls another skill by reading its `SKILL.md` from the sibling folder.
Install the skills together.

- `ship-pr` uses `fable-loop` (or `carbon-loop` with `carbon`) and `babysit-pr`.
- `fable-loop` uses `carbon-loop`.
- `resume-thread` uses `refresh-pr`.
- `takeover` uses `refresh-pr` and `babysit-pr`.

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for the `pr-wait` script in `babysit-pr`.
- Optional: T3 Code. The skills use `delegate_task` and `watch_pull_request` when T3 Code is present.
- `agy` (Antigravity CLI) to run Gemini 4 Carbon outside T3 Code.
- Optional: the `com`, `pr`, and `testing` skills. `ship-pr` has a short inline PR rule for when `com` and `pr` are missing.

## Install

Clone the repo, then symlink each skill folder into your agent's skill folder:

```bash
git clone https://github.com/tedzhao226/tstack
ln -s "$PWD"/tstack/skills/* ~/.claude/skills/   # Claude Code
ln -s "$PWD"/tstack/skills/* ~/.codex/skills/    # Codex
```

You can also link `skills/*` into a Magpie Library skill folder.

## License

[MIT](LICENSE)
