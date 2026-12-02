# semver-bump

People tagging a release.

The bump matches the level you named. No skipped numbers.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/semver-bump
```

Manual:

```bash
cp -r skills/semver-bump ~/.claude/skills/semver-bump
```

## Command

```bash
python skills/semver-bump/scripts/check.py check skills/semver-bump/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
