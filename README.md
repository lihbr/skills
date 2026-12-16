# skills

- `10x-simpler-code`: make code radically simpler
- `10x-simpler-prose`: make writing radically shorter
- `babysit-pr`: watch a PR through CI and review[^tstack]
- `council`: review a change with three models from different providers[^tstack]
- `file-pr`: open a concise PR[^tstack]
- `free-disk-space`: free space on a full Mac without losing work
- `full-send`: take a change to a merged PR, unattended[^tstack]
- `full-stop`: same as `full-send`, but stop before merging[^tstack]
- `keep-working`: keep working until a set time
- `leaving-pr-comments`: write GitHub comments[^tstack]
- `luciebot`: post to Slack
- `master-thread`: run the master thread that launches and tracks workers
- `modernize`: bring an old PR up to date[^tstack]
- `simple-english`: write docs in Simplified Technical English
- `sol-loop`: review a change with GPT Sol in a loop[^tstack]
- `takeover`: finish someone else's PR, branch, or thread[^tstack]
- `unslop`: remove AI tells from writing[^unslop]

```sh
npx skills add lihbr/skills

# Update
npx skills update

# Stop claude.ai skills from syncing into Claude Code as duplicates
# add "syncClaudeAiSkills": false to ~/.claude/settings.json

# Build .skill zips to upload on claude.ai, from a clone of this repo
(cd skills && for s in */; do rm -f "../${s%/}.skill"; zip -qr "../${s%/}.skill" "$s" -x '*.DS_Store'; done)

# Link the global rules, from a clone of this repo
ln -s "$PWD/global/CLAUDE.md" ~/.claude/CLAUDE.md

# Link the Prismic rules into the folder that holds the Prismic clones
ln -s "$PWD/prismic/AGENTS.md" ~/projects/prismic/AGENTS.md
```

code is [mit](./LICENSE)

[^tstack]: from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) at `b4260d8` (mit, copyright (c) 2026 Theo Browne), with edits to `babysit-pr`, `file-pr`, `full-send`, `full-stop`, and `sol-loop`
[^unslop]: from [cursor/plugins](https://github.com/cursor/plugins) (`pstack/skills/unslop`) at `2f87c85`, with our own description
