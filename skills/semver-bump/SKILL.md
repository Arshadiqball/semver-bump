---
name: semver-bump
description: "The next version must be the major, minor, or patch step from the current one. Use when choosing a version number or a release tag."
license: MIT
---

# Semver bump

The bump matches the level you named. No skipped numbers.

This is for People tagging a release. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the current version and the level.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "current": "1.4.2",
  "level": "patch",
  "next": "1.4.3"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the current version, the level, and the next version.

Ask: Ship it, or change it?
