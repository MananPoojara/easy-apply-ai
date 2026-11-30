# Running to a target

Use this flow for a campaign with an application target. Keep the candidate’s requested criteria and account permissions in effect for the entire run.

## Ask during first-time setup

If the user wants to apply for jobs and hasn’t chosen how the run should work, include this in the first setup Q&A alongside missing interests and résumé details:

> How many applications should I aim for today? Should I keep going until I reach that number, or do one batch and check in?

If they already gave a number, ask only about how to run it. If they already chose a run mode, ask only for the missing count. Offer to use 60 if they don’t have a number in mind. A clear choice to keep going until the target is the user’s request to use a persistent goal where available. A count by itself leaves the mode undecided. While waiting for a choice, continue authorized research or other independent work in the current session. Skip this question for a shortlist, a single application, an inbox check, or a run with a clear saved choice. Record the answer in the private handoff and reuse it when resuming that run.

## Start or resume

1. Resolve the target, date and timezone from the user’s request and saved profile. Use 60 when they request an application campaign without a count. Use a confirmed timezone or the host’s established local timezone. If it is unknown, ask or use the calendar date the user supplied. Resolve or create the private tracker before recording its path. Record the target, actual calendar date, timezone and tracker path in the private handoff so a continuation after midnight preserves the original objective. A new day needs its own run, unless the user explicitly set up a recurring schedule.
2. If the user asks to set a goal, use goal mode, or keep a persistent run going until the target is reached, check for native goal tools before asking anyone to type a command. In Codex environments exposing `get_goal` and `create_goal`, read the current goal, reuse a matching active goal, or create it when authorized and no other unfinished goal exists. Use the equivalent official controls in other hosts when available. Never replace an unrelated unfinished goal or treat an inbox check or a shortlist as permission to start a goal. When the host requires an explicit request and the user only asked for a batch, work through the batch in the current session.
3. In interactive Codex CLI, if the agent cannot create a goal itself, show the command below with the actual date, count, timezone and private tracker path substituted. Use only values established for the run. If the date, timezone, or tracker path is still unknown, use a visible placeholder for that value and explain what to supply. Give the fallback once and begin or continue the current batch. The CLI must receive the command as a user action. If neither tool nor a native goal command is available, execute the same batch loop in the current session with the durable handoff. [Codex CLI goal controls](https://learn.chatgpt.com/docs/developer-commands?surface=cli#set-or-view-a-task-goal-with-goal)

```text
/goal Use easy-apply-ai to submit 20 unique, authorized job applications on YYYY-MM-DD in Asia/Kolkata. Resume from the private tracker at PATH, count only confirmed submissions, and honor my saved preferences and checkpoints.
```

## Execute and verify

- Run the batch loop in [the application workflow](application-workflow.md). After each batch, reconcile confirmed submissions for the target date and write the count, evidence, remaining scope, and blockers to the private handoff. For a keep-going run, continue directly into the next batch after each progress update. For a one-batch run, check in after the agreed batch. If a single form or email needs the user, set it aside and pursue other suitable jobs.
- Keep one writer per submission and check the tracker before retrying any uncertain attempt. Reconcile known bounces and duplicate evidence before declaring success. Stop at the target, at a user-defined checkpoint, or when a real blocker or host limit prevents further progress. A checkpoint can require waiting for a new user instruction.
- If native goal controls exist, verify the reported state and mark complete only when the tracker and submission evidence support the exact objective. Leave incomplete work resumable. Use the host’s pause, resume and blocked-state rules. On hosts without native goals, resume by asking `Use easy-apply-ai to resume my current run from the private handoff`.
- Session limits, approvals and access restrictions still apply. Running tomorrow or while the machine or chat is unavailable requires an explicitly configured and verified scheduler that can access the same tracker and tools. Do not create a schedule, hook or second agent session just to simulate an active native goal.
