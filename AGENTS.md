# AGENTS.md

If you have access to Ryan's private context repo (`arnaudin/context`, on his Mac at `~/Documents/Claude/context`), read these first:

1. `AGENTS.md` there: how to work on Ryan's projects (writing style, git, secrets).
2. `projects/breathe.md` there: this project's commands, rules, gotchas and current state.

## Essentials

- `index.html` starts with lowercase `<!doctype html>` and has no front matter, or the site sync refuses it.
- `index.html` and `fonts.css` ship together. No runtime network requests; keep fonts embedded.
- No audio files: all sound is Web Audio synthesis.
- Never edit the copy on ryanarnaudin.com; push here and the workflow syncs it.
- Write in American English, plainly, with no em dashes.

## Before you finish

If you learned something the next agent needs, update `projects/breathe.md` in the context repo too. Commit it straight to `main` there and push; no branch or pull request needed.
