# Strategy note — Drop It Like It's Prod

## The brief

A one-line excuse for dropping production: prod and staging shared name, password and data, so only the ability to tell them apart was deleted.

## Approach

- Studied the winning entries of earlier, already-decided make.fun
  competitions of the same kind and the published judge brief, and
  rebuilt this entry around what actually won: one mechanism carried
  through to the end, concrete checkable detail instead of adjectives,
  and the strongest beat placed last.
- Where earlier entries of ours spread two ideas side by side or
  reached for a generic line, this one commits to a single specific
  scene/claim and lets the detail do the work.
- The entry stays well inside the competition's format limits and is
  produced by a deterministic program: same bytes on every run.

## The program

The entry program at the repository root writes the entry artifact to
/output exactly as the competition requires. No network, no clock, no
randomness.
