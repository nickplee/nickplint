# nickplint: my personal evolving prose linter

Claude spends six paragraphs explaining what “surprised” it and where the “load-bearing insight lands,” then replaces “idempotent” with “a promise the system keeps.” Now you have to translate the documentation back into English.

[nickplint](skills/nickplint/SKILL.md) is an agent skill that uses Strunk’s rules and the [Claudisms banlist](skills/nickplint/claudisms.md) to cut filler and keep technical language precise.

| Before | After |
| --- | --- |
| It’s worth noting that the client retries failed requests up to three times. | The client retries failed requests up to three times. |
| Let’s dive into how you can enable webhooks in Settings. | Enable webhooks in Settings. |
| Authentication was unsuccessful due to the fact that your token has expired. | Authentication failed because your token expired. |

## Install

```sh
npx skills add nickplee/nickplint --skill nickplint
```

The [skills CLI](https://skills.sh/) installs the skill in the current project. Add `-g` to use it across projects.

## Try it

Ask your agent:

> Use `nickplint` to edit the release notes in `CHANGELOG.md`. Keep the version numbers, code samples, and links intact. Show me the diff.

Your agent does the editing. There’s no separate linter to run.

## What it checks

The skill includes two references your agent can read offline:

- [The Elements of Style](skills/nickplint/elements-of-style.md) by William Strunk Jr. covers grammar, sentence structure, and how to cut needless words. The 1918 edition is in the public domain. The text comes from [Project Gutenberg](https://www.gutenberg.org/files/37134/37134-h/37134-h.htm).
- [Claudisms](skills/nickplint/claudisms.md) lists phrases and sentence patterns that Claude and other models overuse. The [original banlist](https://claudisms.ai/claudisms.md) is free to copy and adapt.

Keep literal instructions; replace vague metaphors. If a draft says “double-click on the problem,” the agent should say what to investigate. If a dialog says “double-click the file,” the reader needs both clicks.

## Test a local checkout

From the repository root, run `npx skills add . --list` to check discovery or `npx skills add . --skill nickplint` to install your local copy.
