---
name: nps-theme-words
description: "Each theme word appears in at least two verbatims, and there are at most three themes. Use when reading NPS comments, reviews, or survey verbatims."
license: MIT
---

# NPS themes

At most three themes. Each theme word appears in two or more verbatims.

This is for People summarizing survey comments. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the verbatims. Theme words must be theirs.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "verbatims": [
    "Shipping was slow",
    "Shipping took two weeks",
    "The color was wrong",
    "Color looked green"
  ],
  "themes": [
    "shipping",
    "color"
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

Show the themes and stop. Do not invent a fourth.

Ask: Ship it, or change it?
