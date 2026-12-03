# privilege-review

People reviewing database or API privileges.

Every privilege is on the approved list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/privilege-review
```

Manual:

```bash
cp -r skills/privilege-review ~/.claude/skills/privilege-review
```

## Command

```bash
python skills/privilege-review/scripts/check.py check skills/privilege-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
