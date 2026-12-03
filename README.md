# escalation-owner

People escalating a ticket to a named person.

The escalation names an owner on the roster and a date on or after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/escalation-owner
```

Manual:

```bash
cp -r skills/escalation-owner ~/.claude/skills/escalation-owner
```

## Command

```bash
python skills/escalation-owner/scripts/check.py check skills/escalation-owner/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
