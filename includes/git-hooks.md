<!-- markdownlint-disable-file MD041 -->
<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

Git hooks run the project's automated checks every time you commit.
A fresh clone does not have them installed, so install them once per clone.

Skip this step if the project root has no **prek.toml** file.

## 1. Install the Hooks and Run the Checks

--8<-- "open-vscode-terminal.md"

Paste one command at a time:

```shell
uvx prek install --force
```

```shell
git add .
```

```shell
uvx prek run --all-files
```

If the checks changed any files, run the last two commands again
(press the **Up Arrow** key to repeat a command).

## Verification

- [ ] **uvx prek install --force** finishes without an error.
- [ ] **uvx prek run --all-files** finishes with all checks passing.

<details markdown>
<summary>If checks fail</summary>

1. Read the message. It usually names the file and line.
2. Fix the problem, then run the checks again.
3. If you are still stuck, ask for help.
   Include your operating system, the step you are on,
   the exact error text, and a
   [screenshot](https://professional-analytics.github.io/setup/help/taking-screenshots/).

</details>

<details markdown>
<summary>If hooks cannot be installed</summary>

Some managed computers do not allow Git hooks.
Continue without them, and run **uvx prek run --all-files** before each commit.

</details>
