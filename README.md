# The Elements of Style

An agent skill based on William Strunk Jr.'s *The Elements of Style* (1918). Use it to write and edit documentation, commit messages, error messages, and other prose.

## Install

```sh
npx skills add nickplee/nickplint --skill writing-clearly-and-concisely
```

The [skills CLI](https://www.skills.sh/) installs into the current project by default. Add `-g` to install for your user account.

## Usage

Ask your agent to use `writing-clearly-and-concisely` when drafting or reviewing prose. The [skill](skills/writing-clearly-and-concisely/SKILL.md) summarizes Strunk's rules and links to the [full reference](skills/writing-clearly-and-concisely/elements-of-style.md).

## Develop

From the repository root, run `npx skills add . --list` to check discovery. Use `npx skills add . --skill writing-clearly-and-concisely` to test installation from a local checkout.

## Source

The 1918 edition is in the public domain. The Markdown reference comes from [Project Gutenberg #37134](https://www.gutenberg.org/files/37134/37134-h/37134-h.htm).
