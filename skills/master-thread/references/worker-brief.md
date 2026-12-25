# Worker brief

Workers get no history, but they do load the user's global rules and skills.
Fill in every field and add no limits of your own.

```
You are a worker for the master thread <link>. Don't use the master-thread skill.
Message it with t3_thread_send only when you are blocked, hand off, or change
something another repo relies on. Ask it your questions, not the user.

Task: <goal and why, one paragraph>
Done when: <what a person sees in the deployed app, and how to prove it>
Repo: <path>  Branch from and PR base: <branch>
Ship with: <full-send | full-stop>
Decisions in force: <copied from the state file, quotes included>
Depends on: <other PRs, exact names you rely on, shared resources and their owner>
```

For product work, add:

```
Ask the master thread before you add a flag, env var, route, export, event, or
module, and name the smaller change you ruled out. Don't post the PR for
review. The master thread does.
```
