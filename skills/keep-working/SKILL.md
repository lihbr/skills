---
name: keep-working
description: Use when the user says "keep working until <time>", "keep going until", or "for the next N hours", or leaves for the night or the day and wants work to continue.
---

# keep-working

The user is away until a deadline. Work alone until then, and report when they
come back.

## Start

1. **Agree on the terms.** Ask in one message for whatever the user didn't
   say, and start the agreed work without waiting for the answer:
   - **Deadline:** a time or a duration. Use `date` to turn it into local time.
   - **Formula:** **finish** (complete the agreed work, then stop, even if
     early) or **continue** (when that is done, pick more work that serves the
     goal). "Don't invent new things" means finish. Until they answer, finish.
     Put a late answer in the plan file.
2. **Check usage.** Run `scripts/usage-left` from this skill's directory. On
   Windows, use `uv run --no-project python <path>`. It prints the weekly
   percent left. The stop value is 5 unless the user names another. At or below
   it, don't start. If the script fails, get the number another way. Never work
   without it.
3. **Write a plan file** in a gitignored folder or the scratchpad: deadline,
   formula, stop value, watchdog id, work queue, log, and **For the user**.
4. **Start the watchdog.** Use `CronCreate` every 30 minutes until the
   deadline, for example `"13,43 23,0-6 * * *"` until 07:00. If it is missing,
   tell the user and keep working. The next turn remembers nothing, so the
   prompt must stand alone:

   ```
   keep-working watchdog. Deadline <time>, stop at <n>%.
   Read <plan file> for the queue and the formula. Run <abs path>/usage-left.
   At or below <n>, or within 30 min of the deadline: stop (keep-working skill).
   Check finished work. Queue empty and all work checked: under finish, stop. Under continue, add work that serves the goal.
   If you didn't stop, restart agents stuck for 30+ min and start the next item if a slot is free.
   Commit. Log one line. Reply in one line.
   ```
5. **Tell the user** the terms and the first items, and that the watchdog dies
   if the session closes.

## Work

- Run work in agents. Check each result, then start the next item.
- Put questions under **For the user** and move on. Never wait.
- Under **continue**, add items only when the queue is empty and all work is
  checked, and log why.
- Commit. Push, merge, or deploy only if the user said so.
- Background commands die after 2 hours. Start servers the user will need with
  `nohup` or `Start-Process`, and log the PID and URL.
- If Sol or Codex hit their limits, use Claude agents only.

## Stop

Stop at the stop value, 30 minutes before the deadline, when the user says so,
or, under **finish**, when the agreed work is done and checked. Going 1% past
the stop value is fine.

Cancel agents that won't finish, commit, and delete the watchdog. Then publish
a brief with the `Artifact` tool, or give the file path without it. The user
won't read the run's messages, so it must stand alone:

- the main result, commits, and whether you pushed
- what changed, by item, with before and after images for visual work
- **Needs you**: each parked question with your recommendation
- next steps, usage left, and why you stopped

Reply with the link and the main result in two or three lines.
