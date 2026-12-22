# Skill inventory summary

ECC contains 157 canonical skill directories in this revision. Count one entry
per `SKILL.md` under `skills/`. Reference files, aliases, and deployment copies
have separate roles and do not add to the canonical count.

## What changed

- Added the `grill-with-docs` skill.
- Moved personal workflow skills to a separate repository. Keep the canonical
  instructions for the remaining skills under `skills/` and check deployed
  copies before replacing them.
- Record whether usage evidence exists separately from the last observed read.
  A missing record leaves usage unknown.

## How to repeat the inventory

Run `npm run catalog:check` to verify repository counts. Use the
`skill-stocktake` workflow to review skill entries, aliases, and read evidence.
