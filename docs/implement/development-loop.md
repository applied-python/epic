<p class="ap-step">🟣 Implement · The development loop</p>

# The Development Loop

<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

> Repeat after every change: change, run, check, save.

Open only your project folder in VS Code.
Use the commands in the project's **README.md**.
Save edited files before running commands.

--8<-- "open-vscode-terminal.md"

--8<-- "windows-sac-guard.md"

## 1. Change

Make one small change.

If you changed the dependencies in **pyproject.toml**, run:

```shell
uv sync
```

## 2. Run

Run the project with the command in README.md.

## 3. Check

Run the project's checks, one command at a time:

```shell
git add .
```

```shell
uvx prek run --all-files
```

(Skip if the project has no **prek.toml**.)
Also run any other checks or tests listed in README.md.

## 4. Save

--8<-- "git-add-commit-push.md"

<details markdown>
<summary>Why can't Python find my package?</summary>

If Python reports **ModuleNotFoundError**, it cannot find a package.
The usual reasons are that the package is not listed in **pyproject.toml**,
or that **uv sync** has not been run since it was added.

--8<-- "learn-more.md"

</details>
