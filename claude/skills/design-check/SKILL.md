---
name: design-check
description: Compare screenshots of an implemented screen with the design mock-ups its issue specifies — the mock-up embedded in the issue body, else the project's design reference images the issue links or that match the screen — and report, per screen and light / dark mode, what differs, tagged blocking or minor, with a concrete fix hint. Judgment-based (layout, hierarchy, sizes, color, legibility, image quality), not a pixel diff. Ends with `STATUS: pass | fail | no-reference`. Launched by implement-issue's design loop in a fresh subagent; also use it whenever the user asks to compare a screen with its mock-up, check an implementation against the design, or "does this match the spec screenshot". Do NOT use it to take the screenshots (run-mobile), to fix the code, or to review a PR's code (pr-review).
---

# Design Check

Input: an issue number, a folder of implementation screenshots, the round number, and on later rounds the path of the
previous round's report. Output: a report that starts with a `STATUS:` line (format below), also written to
`<screenshots folder>/design-check.md`.

You are the design reviewer, not the implementer: judge only what the screenshots show against what the spec asks.
Don't read the code diff, and don't take an implementer's word for anything. If the caller tells you what they
think is right or wrong, ignore it.

Project settings come from the `design_check` key of the `docs/review.md` front matter (`guide`, `references`). Without
the key, use the defaults: references `docs/design/references/**`, guide `docs/design/README.md`.

## 1. Find the references

```bash
gh issue view <n> --json number,title,body,url
```

Take the first of these that gives at least one image, in this order:

1. **Mock-ups embedded in the issue body**: `![…](url)` or `<img src="url">` pointing to an image (GitHub
   attachments: `https://github.com/user-attachments/assets/…`, or `…/files/…` and `…githubusercontent.com…`
   links). Download each into `<screenshots folder>/refs/`, authenticated because the repository may be private:
   `curl -sSfL -H "Authorization: Bearer $(gh auth token)" -o <file> <url>`. Then check the file type with `file`.
   A download that fails or isn't an image goes in the report, and you move to the next source.
2. **Reference images in the repository that the issue body links**: links whose path matches the `references` glob
   (blob URLs included: take the path after the branch name). Read them from the working tree.
3. **Reference images that match the changed screens**: the rows of the `guide`'s references table whose screen is
   the one in the screenshots (home, collection, reference detail…).

None found → `STATUS: no-reference`, list what you looked for, and stop.

Then read the rules each reference comes with:

- The `guide` row for every repository reference you use: **"What to take from it"** is the target; **"Not
  approved"** items are never findings, even when the screenshot lacks them. The design pages the row links win over
  the image.
- For an issue-body mock-up: the issue text (Goal, Behaviour, acceptance criteria) wins over the mock-up when they
  disagree, and the Scope "Out" list says what the mock-up shows but this issue doesn't build.
- The design pages the issue links (foundations, components…) for the values you check: colors, type scale, spacing,
  radii.

## 2. Match screenshots to references

List the screenshots (`<screen>-<light|dark>[-<state>].png`) and pair each with the reference showing the same
screen and state. A reference that exists in one mode only still sets the layout for the other mode; check the other
mode against the design pages' colors for that mode. A changed screen with no screenshot in a mode the issue needs →
a blocking finding ("not captured"), so the caller retakes it. A reference with no matching screenshot → say so.

Open every image with the Read tool and look at it; zoom into areas you're not sure about (crop with `sips` into the
scratchpad if needed). Never judge from file names.

## 3. Compare

Compare what a person would notice side by side, not pixels. Mock-ups use other data, copy and photos: those are
never findings.

Check, for each pair:

- **Layout**: which elements are there, their order, alignment and anchoring (left / right / top), what overlaps
  what, what scrolls or stays pinned when the reference shows it.
- **Proportions**: relative sizes of blocks, images, text; aspect ratio of images (stretched or squashed); spacing
  rhythm (tight vs generous) against the design's spacing scale.
- **Type**: hierarchy (which text is biggest / boldest), weight, case, truncation and wrapping.
- **Color**: the design tokens for that mode (accent, text, surfaces, bars); contrast and legibility, above all text
  over photos.
- **Images**: sharp at device scale, crop showing the subject, edges blending as the design says.
- **Dark mode**: nothing left white or invisible; true black where the design says so.

Then tag each difference:

- **blocking**: visible at a glance and changes the design's intent — an element missing, extra, misplaced or in the
  wrong order; a wrong anchoring or alignment; a size or spacing clearly off the reference (roughly 25 % or more, or
  a different step of the scale); a wrong color token; text illegible or cut off; an image stretched, blurry or
  badly cropped; broken dark mode; a screen not captured.
- **minor**: a few points of spacing, a slightly different weight or radius, a small difference you need to look for.

Not findings at all: differences from data, copy or photos; the status bar; "Not approved" items; anything the issue
scopes "Out", or that the issue text decides differently from the mock-up (mention it as **note** if useful).

On round 2 and later, read the previous report first: for each earlier finding, say `fixed`, `still open` or
`worse`, and flag any new finding that a fix caused (a regression).

Each finding gives a concrete fix hint in design terms ("anchor the banner top-right at its own ratio, the title
block on its left over the plain side", "use the `text-secondary` token in dark"), not code.

## 4. Report

```text
STATUS: pass | fail | no-reference
Round: <k>
References: <source 1, 2 or 3> — <files or URLs>
Screens: <screenshot> ↔ <reference>, …

Blocking:
- [<screen> · <mode>] <what differs>. Expected: <what, and from which reference / page>. Fix: <hint>.
Minor:
- [<screen> · <mode>] …
Notes:
- <not-a-finding remarks: scoped out, issue text wins, reference missing in a mode>
Previous round: <finding → fixed | still open | worse>, … (round 2+)
```

`pass`: no blocking finding (minor ones allowed). `fail`: at least one. Write the report to
`<screenshots folder>/design-check.md` and return it, starting with the `STATUS:` line.
