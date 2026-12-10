---
name: disk-cleanup
description: Audit disk usage on this Mac and free space safely - measure the known hotspots (Chrome code-sign clones, merged Claude worktrees, Rails test Active Storage, Docker, dev caches, unused Ruby versions, leftovers of uninstalled apps), explain what each item is and what deleting it costs, then delete only what the user approves. Use whenever the user says they are low on / out of disk space, asks what they can safely remove, asks to clean up their disk, or invokes /disk-cleanup.
---

# disk-cleanup

macOS, user `jb`, projects under `~/workspace`. Two phases: **audit and propose**, then **delete what the user picks**.
Never delete before the user has picked items from the proposal (by number or name).

## Rules

- `rm` with **absolute paths** only, never after `cd`, never through an unset variable: the safety check blocks
  relative targets and it is right to.
- Check before deleting: the owning app is closed, no process uses the folder (`pgrep`), a worktree has no
  uncommitted changes.
- Never prune Docker **volumes** (they hold database data).
- Report what was freed with `df -h /System/Volumes/Data` and explain any gap (see "Measuring traps").

## 1. Audit

```bash
df -h /System/Volumes/Data; tmutil listlocalsnapshots /
du -sh ~/* ~/.[!.]* 2>/dev/null | sort -hr | head -20
du -sh ~/Library/* ~/Library/"Application Support"/* ~/Library/Caches/* 2>/dev/null | sort -hr | head -30
du -sh ~/Library/Developer/* /private/var/folders/*/*/* 2>/dev/null | sort -hr | head -10
du -sh ~/workspace/*/ ~/workspace/*/.claude/worktrees/* 2>/dev/null | sort -hr | head -15
docker system df
```

Drill into anything that grew. Compare with the hotspots below and classify each finding as **safe** (no downside),
**rebuild cost** (comes back slowly), or **check first** (the user decides).

### Measuring traps

- `~/Library/Developer/CoreDevice/DeviceFS` is a connected iPhone's file system mounted on the Mac (`mount | grep
  devicefs`): not local data, ignore it.
- `du` counts APFS clones in full: Chrome's 52 clones showed 77 GB but freed ~3 GB.
- A Time Machine local snapshot keeps deleted files' space until macOS drops it (~24 h, or under pressure);
  `tmutil deletelocalsnapshots <date>` frees it now. Mention it, let the user decide.
- Docker's VM disk may keep pruned space: with Docker Desktop, until it restarts;
  OrbStack and Colima give it back on their own. `docker context show` tells which engine is active.

## 2. Hotspots

| # | Item | Where | Class | How |
|---|---|---|---|---|
| 1 | Chrome code-sign clones | `${TMPDIR%/T/}/X/com.google.Chrome.code_sign_clone/code_sign_clone.*` | safe once Chrome is **quit** (⌘Q) | `pgrep -x "Google Chrome"` must be empty, then delete the `code_sign_clone.*` dirs. Piles up when Chrome runs for days across updates: advise relaunching after updates. |
| 2 | Merged Claude worktrees | `~/workspace/*/.claude/worktrees/*` | safe if PR merged/closed and clean | Per worktree: `gh pr list --head <branch> --state all`, `git status --short` empty → `git worktree remove <path>`, `git branch -D <branch>`, `git worktree prune`. Tell the user which Claude sessions pointed there (they can archive them). |
| 3 | Rails test Active Storage | `<app>/tmp/storage` when `config/storage.yml`'s `test:` service roots there (passport-terroir backend) | safe if no `rspec` running | Delete its contents. Specs never purge uploads, so it grows by GBs. |
| 4 | Rails tmp caches | `<app>/tmp/cache`, `<app>/log` | safe | `bin/rails tmp:clear log:clear` in the app dir. |
| 5 | Docker | build cache, unused images | safe | `docker builder prune -a -f`, `docker image prune -a -f`. Not volumes. |
| 5b | Docker Desktop itself | `/Applications/Docker.app`, `~/Library/Containers/com.docker.docker` (several GB) | check first | A local Docker engine is still needed for Kamal deploys (passport-terroir). Suggest switching to OrbStack (`brew install --cask orbstack`, then a `kamal deploy` to check) before uninstalling Docker Desktop; never remove it with no replacement. |
| 6 | Dev caches | `~/.npm`, `~/Library/Caches/{Yarn,CocoaPods,Homebrew}`, `~/.cache/*` | safe | `npm cache clean --force`, `yarn cache clean`, `pod cache clean --all`, `brew cleanup -s`, delete `~/.cache/<tool>`. |
| 7 | Build outputs | `~/Library/Developer/Xcode/DerivedData`, `~/.gradle/caches`, Expo `mobile/{ios,android}` (gitignored) | rebuild cost | Next native build is slow (prebuild: `npx expo prebuild`). |
| 8 | App caches | `~/Library/Caches/{com.spotify.client,Google/Chrome,Firefox,…}` | safe if the app is closed | Delete the folder; offline downloads live elsewhere. |
| 9 | Unavailable simulators | CoreSimulator | safe | `xcrun simctl delete unavailable`. Keep the runtime and devices in use. |
| 10 | Unused Ruby versions | `~/.rbenv/versions/*` | check first | Collect `.ruby-version` / `Gemfile` `ruby` of the **active** projects (ask which are active), keep those and `rbenv global`; `rbenv uninstall -f <v>`. Globally installed gems go with a version. |
| 11 | Leftovers of uninstalled apps | `~/Library/{Application Support,Caches}/<app>`, `~/.<app>` | safe if the app is not in `/Applications` | List exact paths with sizes, delete after approval. |
| 12 | Claude Code transcripts | `~/.claude/projects/*/<uuid>.jsonl` and `<uuid>/` | check first | `cleanupPeriodDays` (7) in `~/.claude/settings.json` prunes them already; manual purge only on request. Keep the current session, any session the user names, and every `memory/` dir. Map an app session to its file via `cliSessionId` in `~/Library/Application Support/Claude/claude-code-sessions/*/*/local_<id>.json`. Dry-run the list (count, size) first. |

Leave alone unless asked: `node_modules` of active projects, Android emulator/SDK, iOS runtimes in use, Xcode,
Homebrew formulae, `~/Library/Application Support/Claude/vm_bundles` (Claude's VM image).

## 3. Propose

One table per class (safe / rebuild cost / check first) with size and the one-line reason, then a "leave alone" line.
Ask which items to remove; wait for the answer.

## 4. Delete and report

Run the approved items one by one with the checks above. Then report a table of what was freed, `df` before/after,
and any trap that hides the gain (snapshot, Docker VM, APFS clones).
