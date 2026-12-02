# nps-theme-words

People summarizing survey comments.

At most three themes. Each theme word appears in two or more verbatims.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/nps-theme-words
```

Manual:

```bash
cp -r skills/nps-theme-words ~/.claude/skills/nps-theme-words
```

## Command

```bash
python skills/nps-theme-words/scripts/check.py check skills/nps-theme-words/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
