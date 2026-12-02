# accessibility-link

People writing click here.

Two to eight words. The banned link words are rejected.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/accessibility-link
```

Manual:

```bash
cp -r skills/accessibility-link ~/.claude/skills/accessibility-link
```

## Command

```bash
python skills/accessibility-link/scripts/check.py check skills/accessibility-link/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
