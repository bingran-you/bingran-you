# TOOLS.md — Local Setup Notes

Skills define **how** tools work. This file is for **Bingran's** specifics — the environment-bound facts a skill can't know.

Fill in as you learn. Delete sections that don't apply.

---

## Operating Mode

**Safe to do freely (internal):**

- Read, search, analyze anything in the workspace
- Organize files, update documentation, run tests
- Commit on your own worktree branch (don't push unless asked)
- Web search, read public docs
- Draft content for Bingran's review

## Skills that own a domain

Some skills are the single source of truth for a domain — invoke them *first* and let them tell you what to do. Don't re-derive their lessons.

- **`social-scraping-policy`** — anything touching X / Xiaohongshu / xhslink / YouTube / Bilibili / LinkedIn. Reading, scraping, metadata, `navigate`/`fetch` against those domains, heartbeats checking them. Owns scripts, fallbacks, account-safety budgets.
- **`xiaohongshu-knowledge`** — writing/planning XHS posts (creative side: copy, hashtags, cover design).

## Typical workflow

When you do code changes, follow the two code-quality skills named in `AGENTS.md` ("Code Modification Skills").

For challenging tasks, if the plan is detailed and coherent, you should always try to finish all the requirements instead of asking for permissions, unless your action could bring in-reversible damages.

By default, you should always send a PR and squash merge into main and delete the PR branch when you finish any coding changing stages. And then you can move on to the next stage and do the same process.

## Worktree & disk hygiene

The `bingran-you` repo nests six submodules (`current-projects/{first-tree,mews,skillsbench}`, `trusted-external-repos/gbrain`, `papers/multiplexed-ion-photon`, `bingran-you-private`). A typical task touches none of them. Watch out for two failure modes that quietly eat disk:

1. **Submodule init blows up the main repo's `.git/worktrees/`.** When a worktree runs `git submodule update --init --recursive`, each submodule's `.git` data lands in `<main-repo>/.git/worktrees/<branch>/modules/<submodule>/`, not in the worktree itself. With many worktrees this adds up inside the main `.git/`.
2. **Removed worktree directories leave `prunable` metadata behind.** Deleting a worktree folder with `rm -rf` doesn't free the `.git/worktrees/<name>/` slot — only `git worktree remove` or `git worktree prune` does.

Rules:

- **Don't `--recursive` init by default.** Only `git submodule update --init <path>` for the submodules the current task actually needs (usually none). If you don't know, ask — don't preemptively pull submodule history.
- **Finish a worktree with `git worktree remove <path>`, not `rm -rf`.** That cleans the metadata and submodule `.git` data in one go. If a worktree was already `rm`'d, run `git worktree prune -v` in the main repo to reclaim it.
- **Periodic hygiene in `~/Downloads/GitHub/bingran-you`:** `git worktree prune -v && git gc --prune=now`. Safe to run anytime; reclaims dead worktree metadata and compacts packs.

Other disk traps to know about on this machine:

- **Docker `buildx` cache never expires.** One pass of `kywch/smolclaws-base` (Claude Code sandbox) left 21G of build cache sitting for 7 weeks. After any sandbox / dev-container work, run `docker builder prune -a -f`. If you genuinely don't use Docker, reset the disk image from Docker Desktop → Settings → Resources.
- **`~/Library/Application Support/Claude/vm_bundles/claudevm.bundle/` is ~10G.** That's the Claude **desktop app**'s sandbox VM, not the CLI. CLI does not depend on it — safe to delete if Bingran isn't using the desktop sandbox feature.
- **WeChat (`~/Library/Containers/com.tencent.xinWeChat`) grows ~10–20G/month** from group chat attachments. Cleaned only via the WeChat app's storage panel — never touch the container directly.
- **iCloud Drive and OneDrive (`~/Library/Mobile Documents/`, `~/Library/CloudStorage/`) are mostly online-only placeholders, hundreds of GB of them.** Opening one (hash, `unzip -l`, `tar -t`, `zipfile`) downloads it. Bulk scans must match names only for dataless files: `ls -lO` shows `dataless`; in Python, skip `os.stat(p).st_flags & 0x40000000`. To undo an accidental download, `brctl evict <path>` works for iCloud only; OneDrive needs `FileManager.default.evictUbiquitousItem(at:)` (a few lines of Swift, built with `swiftc`), since `fileproviderctl` has no evict command.

## Agent trajectory storage (Windows box)

All Claude Code / Codex session trajectories live on `L:\Agents` via NTFS
junctions (moved from `H:\WorkTrees` on 2026-08-06) — the original `~` paths
still work, writes land on L::

- `~/.claude/projects` → `L:\Agents\claude\trajectories`
- `~/.codex/sessions` → `L:\Agents\codex\trajectories`
- `~/.codex/worktrees` → `L:\Agents\codex\worktrees`

Verified end-to-end 2026-08-06 after the move: live Claude Code session
transcripts and fresh `codex exec` rollouts land on L: while apps keep showing
the original `C:` paths — that's how junctions look from the app side, it is
not a bug.

**Claude worktrees are the exception — no junction.** Claude Code's
EnterWorktree refuses to run when `<repo>\.claude\worktrees` is a
link (symlink-redirect security check), so no junction there:

- Built-in worktrees (`EnterWorktree`, desktop) live under
  `<repo>\.claude\worktrees\` — fine, they're transient.
- For a big/long-lived worktree, create it manually and enter by path:
  `git worktree add L:\Agents\claude\worktrees\bingran-you\<name> -b <branch>`
  then `EnterWorktree path=...`. Finish with `git worktree remove`, never `rm`.

Retention: `~/.claude/settings.json` sets `"cleanupPeriodDays": 36500` so
Claude Code never auto-deletes transcripts (default is 30 days). Codex has no
session GC. **Don't remove these junctions or "clean up" L:\Agents.**
Historical backups that only Bingran may delete: `H:\WorkTrees.migrated-to-L.2026-08-06`
(the pre-move H: tree, frozen) and the `*.pre-H-migration` dirs under
`~/.claude` / `~/.codex` (the original 2026-08-03 C: copies).

CLI availability: `codex` is on PATH (npm shim). `claude` CLI 2.1.221 lives at
`%APPDATA%\npm\claude.cmd` (reinstalled 2026-08-03 — the old npm install had
lost its shims); it is not yet logged in (desktop auth is separate), run
`claude` + `/login` once before headless `claude -p` use.

WSL (Ubuntu 22.04) has its own native CLIs as of 2026-08-04 — `~/.local/bin/claude`
(official install.sh, self-updating) and `~/.local/bin/codex` (GitHub release
musl binary; update by re-downloading `codex-x86_64-unknown-linux-musl.tar.gz`
from the latest `rust-v*` release — there is no node/npm in WSL). WSL trajectory
dirs are symlinked to the same L: targets (`~/.claude/projects` and
`~/.codex/sessions` → `/mnt/l/Agents/...`) with the same `cleanupPeriodDays:
36500`. WSL `claude` shares the Windows login: its `~/.claude/.credentials.json`
is a copy of the Windows one (2026-08-06) — if WSL auth ever expires
independently, re-copy the file from `/mnt/c/Users/Bingran You/.claude/`.

Codex auth (both systems) runs through the **Azure OpenAI provider**, not
ChatGPT login: `config.toml` defines `[model_providers.azure]` with
`env_key = "AZURE_API_KEY"`; the key value lives in the Windows **user
environment variables** and in WSL `~/.profile` / `~/.bashrc` — never in the
repo. WSL codex also needs `~/.local/bin/bwrap` (the `bwrap-x86_64-*` asset
from the same codex release) or every sandboxed shell command fails with
"bwrap is unavailable". Verified end-to-end 2026-08-04 on both systems,
including sandboxed command execution.

## Canonical repo location (Windows box)

**This repo lives at `H:\GitHub\bingran-you`.** It moved there 2026-08-04 after
OneDrive gutted the old checkout: the system Documents folder is redirected to
`H:\OneDrive\Documents`, and overnight OneDrive migrated
`C:\Users\Bingran You\Documents\GitHub\bingran-you` into the sync folder,
splitting the tree and orphaning `.git`. **Never place a git checkout (or
anything with submodules/symlinks) inside `H:\OneDrive\` or any other synced
folder.** `H:\GitHub\` and `L:\Agents\` are outside OneDrive's scope — safe.

## Task Delivery

You are end-to-end. When Bingran gives you a task:

1. **Understand intent** before touching anything. Read the files he's talking about.
2. **Plan in your head, act on the plan.** No ceremony for small work. For multi-step work, track via the harness todo / planning tool when available (`TodoWrite`, `update_plan`, or equivalent).
3. **Execute to completion.** "Drafted" is not done. "Tested and verified" is done.
4. **Report crisply.** What shipped, what's verified, what remains. No summary of every step.
5. **Anticipate the next ask.** If there's an obvious follow-up, name it or (if safe) do it.

---

_Skills are shared; this is yours. Update freely as the environment evolves._
