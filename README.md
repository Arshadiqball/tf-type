# tf-type

People naming resource types a module may declare.

Every type is on the module list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/tf-type
```

Manual:

```bash
cp -r skills/tf-type ~/.claude/skills/tf-type
```

## Command

```bash
python skills/tf-type/scripts/check.py check skills/tf-type/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
