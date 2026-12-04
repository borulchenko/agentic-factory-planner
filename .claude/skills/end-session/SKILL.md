---
name: end-session
description: Freeze the project state at the end of a work session so the next session can start cold. Use when the user ends the session - "wrap up", "let's stop here", "end session", or the same in any language.
---

# End session

The user works in short sessions and starts the next one in a fresh conversation that knows
nothing except `CLAUDE.md`, `docs/progress.md` (imported by `CLAUDE.md`) and the repository.
Your job is to leave enough on disk that "continue" is all they need to say next time.

## Steps

1. **Check the working state.** If there is code, run the build from the Commands section of
   `CLAUDE.md` (`mvnw verify`). If it fails, do not hide
   it: either fix it if the fix is small, or record the failure in "Current state".
2. **Rewrite `docs/progress.md`:**
   - **Current state**: what exists and works now, in 2-4 lines. Replace, do not append.
   - **Next step**: the very next concrete actions, specific enough to start without context
     (files, commands, what "done" looks like). This is the most important section.
   - **Open questions**: decisions waiting on the user. Remove the ones that were settled.
   - **Log**: add one line `- YYYY-MM-DD: <what got done>`. Keep only the last 5 entries.
   - Keep the whole file under ~40 lines: it is loaded into every session.
3. **Update `CLAUDE.md` only if something durable changed**: stack, rules, build commands,
   environment. Session progress never goes there.
4. **Record decisions.** If a significant decision was made this session, add an ADR in
   `docs/adr/NNNN-short-title.md` (context, decision, consequences).
5. **Preview the commit** if the folder is a git repository and there are changes:
   - Stage the session's changes (never secrets or `.claude/settings.local.json`).
   - Show the user the list of staged files and the full proposed commit message: English,
     a short subject line saying what the session achieved, an optional body.
   - Ask two questions in one `AskUserQuestion` call, in the language of the conversation:
     1. Is the commit ready to go? Options: commit as shown / let me change the message.
     2. Push right after the commit? Options: yes, push / no, keep it local.
   - If the user wants changes, apply them, show the preview again and ask again.
     Do not commit until the user approves.
6. **Commit and push.** Commit with the approved message. Push only if the user said so in
   step 5, to the current branch's upstream; never force-push. If the push fails, report the
   error and leave the commit local.
7. **Report to the user** in the language of the conversation: what got done, what is next,
   whether the commit was pushed, and anything left broken or unverified. Two or three short lines.

Everything written to files is in English, whatever language the conversation is in.
