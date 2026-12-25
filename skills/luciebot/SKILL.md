---
name: luciebot
description: 'Use when the user mentions luciebot or "lucie bot", asks to post, submit, or send something to Slack, such as a PR for review in #pull-requests, or asks for their team update.'
---

# luciebot

luciebot is Lucie's bot in the Prismic Slack workspace. Its MCP server posts as
@luciebot, and the Slack connector acts as Lucie.

## Tools

- **Read** with the Slack connector, as much as you need. luciebot's
  `read_thread` fails outside the few channels it joined. A failed read never
  blocks a post the user authorized.
- **Post, edit, and react** only with luciebot's `send_message`,
  `update_message`, and `react`. Never post or save a draft with the Slack
  connector. Fix a post with `update_message`, never delete and repost.
- Post only when the user asks, or when their CLAUDE.md says to post a review
  request. Run the text through `10x-simpler-prose` and `unslop` first. Reply
  with the permalink.

## Known IDs

- Lucie: `<@U014KACFM6K>`
- `#pull-requests`: `C0BFJ1YF61J`
- `#sre-requests`: `C06UQRLAQF3`
- `#team-devx`: `C014VAACCQL`

Find anyone else with the Slack connector's user search. Do not guess IDs.

## PR review request

Post to `#pull-requests` with this template:

```
:building_construction: A new PR has been submitted for review by <@U014KACFM6K>: [github.com/<org>/<repo>/pull/<n>](<url>)

:information_source: _What is the goal of this PR?_
[<repo>] <goal>
```

For several PRs, in any repos, list them in merge order:

```
:building_construction: New PRs have been submitted for review by <@U014KACFM6K>:
- [<repo>#<a>](<url>) / <PR title>
- [<repo>#<b>](<url>) / <PR title>

:information_source: _What is the goal of these PRs?_
<goal>
```

- **Always mention Lucie as the author (`<@U014KACFM6K>`).** "Don't tag
  anyone" means no reviewer. It never means plain-text "Lucie".
- Tag a reviewer only when the user names one, in a thread reply:
  `<@reviewer> could you have a look? <one-line reason, if any>`. If the user
  will tag someone, post only the request.
- The goal says what the change does and why it matters, in one to three
  sentences, for a reviewer who has not seen the PR. Leave out stacking notes,
  deploy effects, test lists, and file inventories. Link any Slack context the
  user gave you.
- For several PRs, keep each PR's title unchanged. The goal says what they have
  in common, for example: "Flakiness fixes. Each removes a cause of flaky e2e,
  in the tests themselves or upstream of them."
- Do not add a "Sent using Claude" line.

## Other messages

For a request in another channel, such as a deploy in `#sre-requests`:

- Read the channel's purpose and a few recent posts, and match how people
  write there.
- Keep it short: a greeting, why you need it in one sentence, the ask, and the
  one detail readers need, such as a commit, a PR link, or a risk. Add no side
  questions.
- For another team, say by when, name each environment, and send only once the
  user approves the draft.

## Team update

A short post in `#team-devx` on what Lucie shipped, about every two weeks.

- Read her last update there and match its shape: a greeting line, three to
  five groups with an emoji and a title, a few bullets each, and her closing
  line.
- Cover the time since that update. Sources: her merged PRs
  (`gh search prs --author @me --merged --merged-at ">=<date>"`), the
  master thread state files in `~/.claude/master-threads/`, and the status line of
  each plan they link.
- Group by project, not by repo or PR. Each bullet says what changed for
  users or the team, with one link at most.
- Leave out dependency updates, chores, her personal repos, and how the work
  was done.
- Show her the draft before posting.
