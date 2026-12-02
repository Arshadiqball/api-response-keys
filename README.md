# api-response-keys

People writing an example response from a schema.

Every response key is in the schema.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/api-response-keys
```

Manual:

```bash
cp -r skills/api-response-keys ~/.claude/skills/api-response-keys
```

## Command

```bash
python skills/api-response-keys/scripts/check.py check skills/api-response-keys/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
