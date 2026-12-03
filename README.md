# hmac-check

People choosing the hash a request signature uses.

The hash is sha256 or sha384.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/hmac-check
```

Manual:

```bash
cp -r skills/hmac-check ~/.claude/skills/hmac-check
```

## Command

```bash
python skills/hmac-check/scripts/check.py check skills/hmac-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
