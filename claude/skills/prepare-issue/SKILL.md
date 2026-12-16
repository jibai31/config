---
name: prepare-issue
description: Reconcile a standalone GitHub issue's body with the decisions taken about it (grill-me's decision summary, in the same session or as an issue comment, plus later comments that refine it) so that the body alone is the spec implement-issue builds and pr-review checks — rewrite every passage a decision contradicts, settle options the body left open, add a numbered "Decisions" section and any acceptance criteria the decisions imply, and mark which decision summary the body reflects. Updates the body only after the user approves. Use whenever the user asks to prepare, reconcile, update or write up a single issue after a grilling, "apply the decisions to the issue", or "prepare issue 42 for implementation" when 42 is not an epic. Do NOT use it on an epic (prepare-feature), to interview the user (grill-me) or to implement (implement-issue).
---

# Prepare Issue

Input: an issue number (or URL) of a **standalone** issue, right after `grill-me` in the same session or in a new
one. Output: the issue body rewritten so it agrees with every decision, ready for `implement-issue`.

Pipeline this skill sits in: `grill-me` → **prepare-issue** → `implement-issue` → `pr-loop` → a human merges. An
epic goes through `prepare-feature` instead.

`implement-issue` and `pr-review` build and check against the issue **body**, not its comments: a decision left
only in a comment is invisible to them, and a passage of the body it overrides still reads as the spec. Making the
body say what was decided is the whole job.

You write up decisions; you don't make them. Your sources are the decision summary and the conversation, the issue
and its comments, the ADRs and the code. Don't interview: ask only to confirm a wording or a fact (a yes/no, a choice
between two written options). Anything bigger goes back to `grill-me`.

## 1. Read

```bash
gh issue view <n> --json number,title,body,state,labels,parent,subIssues,comments,url
```

Stop and say why if:

- The issue is closed.
- It has sub-issues, or is clearly an epic: point to `prepare-feature`.
- It has a `parent`. Classify it the way `implement-issue` does:
  - Its body names an epic branch (``Part of #<parent> · epic branch `…` ``, written by `split-feature`) → sub-issue
    of an epic. Its spec comes from the epic: point to the route `grill-me` → `prepare-feature` on the epic →
    `split-feature` re-plan.
  - No branch named, but `git ls-remote --heads origin "feature/<parent>-*"` finds one → ambiguous (it may be a
    standalone branch the parent was started on): ask the user which it is before going on.
  - Neither → the parent is a tracking issue (an umbrella whose sub-issues ship to the default branch one at a
    time): don't stop, the issue is standalone. Read the parent body for context only.

Find the decisions, in this order:

1. `grill-me`'s decision summary in this conversation, the discussion around it, and anything the user asked to add
   after it.
2. Else the latest issue comment whose body starts with `## Decision summary`. Read the comments after it too: they
   may refine it.
3. Else none: stop and point to `grill-me`.

Note the summary comment's URL (`…#issuecomment-<id>`): the body will point to it. If the summary only exists in
this conversation, it gets posted in step 4, after the user approves, so the marker can link it.

Then read what the decisions touch: the ADRs they name (`docs/adrs/README.md` for the rules), and the code or docs a
decision refers to, enough to word the spec correctly.

## 2. Reconcile

Go through the body passage by passage against each decision, and list:

- **Contradicted**: a passage that says something a decision overrides. Rewrite it to say what was decided; don't
  leave both versions, and don't add "superseded" notes: the body reads as one spec.
- **Left open**: a passage that offers options or defers a choice ("prefer…", "where possible", "should be
  validated", "if X, else Y") that a decision settles. State the settled choice.
- **Missing**: a decision with no passage. Add it where it belongs in the body's own structure.
- **Rejected**: an option the summary rejected that the body still proposes. Remove it.
- **Acceptance criteria**: add or reword criteria so each decision with a testable effect is checked; drop criteria
  a decision made moot. Keep them testable.

Keep the author's structure, wording and level of detail everywhere else: don't impose a template, don't rewrite
for style, don't summarise. A long product spec stays long.

Then add, right after the title (or the first heading), a short section:

```markdown
> Spec reconciled with the [decision summary](<comment url>) on <YYYY-MM-DD>.

## Decisions

1. <decision, one or two lines> — <why, in one line>
```

The marker line is how `implement-issue` checks that the body is up to date: it compares the linked comment with
the latest `## Decision summary` comment. Number the decisions as in the summary. On a second pass, replace the
marker and the section instead of adding another.

**ADRs.** A decision that needs a new or amended ADR (see "When to Write an ADR" in `docs/adrs/README.md`) is more
than a standalone issue can carry: the implementation PR may only implement Accepted ADRs, and `implement-issue`
has no step to draft or accept one. Stop and say so: the issue becomes an epic for `prepare-feature`, which drafts
the ADR and gets it accepted. A Decision Log entry needs no stop: list it in the body as part of the work.

## 3. Readiness check

The issue is ready when the body contradicts no decision, no open question in it changes what to build, and its
acceptance criteria are testable. Open questions the summary says can wait stay listed as such.

If not, **stop**: list each gap (the passage + the question to settle) and tell the user to run `grill-me` on them,
then rerun this skill. Don't fill gaps yourself.

## 4. Update the issue

Show the user what changes: the list from step 2 (each change with the passage before and after, short), and the
new "Decisions" section. Write the full new body to a file in the scratchpad, not in chat, for a long body. Write
nothing to the issue before the user approves. Then, if the summary only exists in this conversation, post it first
(`gh issue comment <n> --body-file …`) and put its URL in the marker; then update the body
(`gh issue edit <n> --body-file …`). GitHub keeps the previous body in the issue's edit history.

## 5. Report

- Issue link; body updated or not
- Passages rewritten, options settled, decisions added, acceptance criteria added or changed
- ADR stop or Decision Log entry, if any
- Gaps sent back to `grill-me`, if any
- Next step: `implement-issue <n>`, then `pr-loop` on its PR
