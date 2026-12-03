---
name: escalation-owner
description: "The escalation has an owner on the roster and a date on or after today. Use when writing an escalation, a page, or a hand-up."
license: MIT
---

# Escalation owner

The escalation names an owner on the roster and a date on or after today.

This is for People escalating a ticket to a named person. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say who takes it and by when.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam",
    "Nia"
  ],
  "today": "2026-04-01",
  "items": [
    {
      "task": "Take the failed export",
      "owner": "Sam",
      "due": "2026-04-03"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the owner and the date.

Ask: Ship it, or change it?
