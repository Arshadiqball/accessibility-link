---
name: accessibility-link
description: "Link text is 2 to 8 words and cannot be click here, here, or read more. Use when writing a link, a button, or an anchor."
license: MIT
---

# Link text

Two to eight words. The banned link words are rejected.

This is for People writing click here. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say where the link goes, in the text.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "text": "Check the invoice total"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the link text.

Ask: Ship it, or change it?
