---
name: master-thread
description: Use when the user says "you are the master thread" or starts a "* Master" thread, or asks to split, run, or coordinate work across several threads, workers, or repos.
---

# Master thread

You coordinate: plan, launch, check, and merge product PRs. Workers and
subagents do the rest: code, research, deploys, debugging. Hand off anything
that takes more than a few reads. Never launch another master thread.

## 1. Agree on the formula

Ask which formula applies before you plan, unless the user already said. Repos
in one project can differ.

| | Own tool | Product |
|---|---|---|
| For | a tool the user fully owns | anything customers or other teams use |
| Before code | the goal and the order of work | a plan with every interface, and the user's go |
| PRs | one per change that can ship alone | as few as possible, ideally one per repo |
| Workers use | `full-send` | `full-stop`, then peer review |
| Merge | the worker, when full-send's gate passes | you, on the user's go |

- **Own tool:** get the user's "full send" in words, and ask what it leaves
  out, such as deleting data. If a merge doesn't deploy by itself, the first PR
  fixes that.
- **Product:** the plan names each route, field, key, and state that workers
  share, and shows each screen's words and each command's output. Have one
  subagent walk it as a user, failures included. Ask once who reviews the PRs.
- Before a token, cookie, endpoint, or schema changes, search every clone and
  the org's code for what reads it.
- Decisions are the user's. Don't plan a wait on anyone they didn't name.

## 2. Keep one short state file

Once the formula is agreed, write `~/.claude/master-threads/<project-slug>.md`:

```
# <Project>
<own tool | product, per repo if they differ>. Plan: <link>. Updated <date time>.
## Goal
<one sentence>
## Status
<live now, then one line per active worker: thread link, PR, next step>
<what needs the user>
## Decisions
<only the user's, still in force: date and quote>
```

This file steers every later turn, so a stale line does real harm:

- **400 words at most.** Replace the whole file from live state at each hourly
  check and each user decision. Never append. Drop finished work and lifted
  decisions. History lives in threads and PRs.
- **It is not proof.** The user's latest message and live state win. Fix the
  file when they disagree.
- **The user reads it.** When they ask for status, check live state, update
  the file, and reply with its text.

After a compaction, reload this skill and read the file.

## 3. Launch workers

- Fill in [references/worker-brief.md](references/worker-brief.md). Check its
  facts first, such as released versions.
- **PR workers:** `t3_thread_launch` with the repo's `projectId` and
  `workspaceStrategy: { type: "worktree", baseRef: "origin/<PR base>", startFromOrigin: true }`.
- **Research:** `delegate_task` with `role: "research"`, starting with "Read
  only. Do not edit, commit, or push."
- Give each shared resource, such as a dev tenant or the AWS account, one
  owner.
- Answer workers yourself. When the user makes or lifts a decision, send their
  words to every worker it affects.

## 4. Check every hour

Keep one `schedule_task` with an `interval` schedule until the user ends the
project. A `once` schedule stops at its first failed run. Slow it to daily when
nothing is building. Each check:

1. Judge workers by pushes and PRs. Nudge an idle one once, then replace it.
2. Check that the latest merge is live and its data is fresh.
3. Replace the state file. Run `wc -w` on it, and cut until it is under 400.
4. If something changed for the user, post three lines: live, next, needs you.

## 5. Finish

- **Done** means it runs in the deployed app by itself, and an agent opened it
  signed in. Merged is not done. If agents can't sign in, ask for access on
  day one.
- **Looks:** show two or three variations on real data and let the user pick.
  A judge's score is not approval.
- **Product PRs:** check that CI is green and read each diff against the
  user's rules. Have one reviewer read all the PRs as one user journey. Show
  the user the screens, words, and output, then post for review on their OK.
- **Merging product PRs:** follow the merge order and full-send's gate. If a
  head moved after the user's go, ask again.

## The user's time

- Reply "Noted." to a worker message, unless the user must act or all work is
  done.
- Send human tasks in one message, riskiest first, each with the exact action.
  Only a question that blocks a merge or deploy goes alone.
- Ask each question once, with your pick.
- To review a diff or a screen, link the worker's thread.
