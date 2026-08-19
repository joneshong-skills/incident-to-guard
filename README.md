<h1 align="center">incident-to-guard</h1>

<p align="center">
  <a href="README.md"><b>English</b></a> |
  <a href="README.zh.md">繁體中文</a>
</p>

<p align="center">
  <a href="https://github.com/joneshong-skills/incident-to-guard/blob/main/LICENSE"><img src="https://img.shields.io/github/license/joneshong-skills/incident-to-guard?style=flat-square" alt="License"></a>
  <a href="https://github.com/joneshong-skills/incident-to-guard/stargazers"><img src="https://img.shields.io/github/stars/joneshong-skills/incident-to-guard?style=flat-square" alt="Stars"></a>
  <img src="https://img.shields.io/badge/version-1.0.0-blue?style=flat-square" alt="Version">
</p>

<p align="center">Turn a postmortem into a check script that runs on its own. A written rule gets forgotten; a guard does not.</p>

---

## The problem

You hit an incident, you understand it, you write it down — in a rules file, a memory note, a postmortem doc. Six weeks later someone (often you) does the same thing again, because prose does not run.

This skill converts a lesson into a `check_<topic>` script and, crucially, **mounts it** somewhere that executes without anyone remembering to.

## The workflow

Six steps, and two of them are gates you can fail:

1. **Intake** — reduce the incident to one sentence: *what pattern, if present, means a violation?* If you cannot write that sentence, the incident is not yet understood well enough to guard.
2. **Grep-ability gate** — can a static scan catch it? Regex-expressible, file locations known, no runtime state needed. If not, write a rule or a runtime hook instead. Forcing an unguardable invariant into a guard produces false positives that drown the real signal.
3. **Author** — three required parts: an incident epitaph in the header (date, what happened, what it cost, where the fix lives), three-level output (`[PASS]` / `[WARN]` / `[FAIL]`, where FAIL points at the canonical fix rather than just complaining), and an allowlist ratchet if you have pre-existing debt.
4. **Negative test (mandatory)** — inject a violation and confirm the guard turns red, then restore. A guard only ever tested against a passing state proves nothing.
5. **Mount** — pick the execution path: a scheduled health runner, `make check`, a CI job, a commit-time gate. *Written but not mounted is the same as not written.*
6. **Register** — commit with the incident source in the message, and rebuild whatever index makes it discoverable.

## The allowlist ratchet

The pattern worth stealing on its own. When a guard goes red on day one because of existing debt, do not raise the threshold and do not switch it off. List the current offenders in a file that is **delete-only, never append**: existing violations are tolerated, new ones fail immediately. The guard stays honest about reality without crying wolf every day, and the list shrinks as a visible record of progress.

## Anti-patterns

- **A guard that lies about reality** — red from day one with nobody acting on it. Use a ratchet.
- **One guard, many incidents** — split it. One script, one incident, one epitaph.
- **Prose-only guard** — no negative test means it is a placebo.
- **Mount deferred** — "I'll wire it up later" is how the last one died.

## Credit

The check-script family and the philosophy behind it — every script corresponds to one real incident, and the header comment is its epitaph — is adapted from [garrytan/gbrain](https://github.com/garrytan/gbrain) (MIT).
