<!-- markdownlint-disable-file MD041 -->
<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

Each uv-managed project has its own Python environment in a **.venv** folder.
If something breaks, the **.venv** folder can be deleted and created again.

## 1. Open a VS Code Terminal

--8<-- "open-vscode-terminal.md"

List (ls) the folder contents to check that you are in the project root:

```shell
ls
```

The list should include **pyproject.toml** and **README.md**.
If not, open the project folder itself in VS Code
(**File > Open Folder**) and open a new terminal.

## 2. Create the Environment

--8<-- "windows-sac-guard.md"

Paste each command, one at a time, and press
<span class="ap-os" data-os="windows linux">**Enter**</span><span class="ap-os" data-os="mac">**Return**</span>:

```shell
uv python install
```

```shell
uv sync
```

These install the Python version the project requires
and the exact package versions recorded in **uv.lock**.

If VS Code asks "We noticed a new environment has been created.
Do you want to select it for the workspace folder?", click **Yes**.

A message that uv could not hardlink files and is copying them instead
is a performance note, not an error.

## 3. Verify the Environment

In the same VS Code terminal, paste this and press
<span class="ap-os" data-os="windows linux">**Enter**</span><span class="ap-os" data-os="mac">**Return**</span>:

```shell
uv run python -c "import sys; print(sys.executable)"
```

<span class="ap-os" data-os="windows">The path ends with **.venv\Scripts\python.exe**.</span>
<span class="ap-os" data-os="mac linux">The path ends with **.venv/bin/python**.</span>

## 4. Point VS Code at the Environment

1. Choose **View > Command Palette**.
2. Type and choose **Python: Select Interpreter**.
3. Choose the interpreter inside the project's **.venv** folder.

<!-- WHY: Images in includes/ must use full URLs to work in
both the link checker and the Zensical docs. -->

![Choose Python: Select Interpreter](https://professional-analytics.github.io/epic/images/Python-Select-Interpreter.png)

![Choose recommended local .venv](https://professional-analytics.github.io/epic/images/Python-Recommended-Local-Dot-venv.png)

Then choose **View > Command Palette** again,
type and choose **Developer: Reload Window**.

<details markdown>
<summary>If this step fails</summary>

- **uv: command not found:** close and reopen VS Code.
  If it still fails, repeat [Setup](https://professional-analytics.github.io/setup/).
- **A package fails to install:** read the last lines of the error,
  delete the **.venv** folder, and run **uv sync** again.
- **Windows reports "An Application Control policy has blocked this file":**
  see [Windows Smart App Control](https://professional-analytics.github.io/epic/known-issues/windows-smart-app-control/).

</details>

## Verification

- [ ] The project has a **.venv** folder.
- [ ] The Python path above is inside **.venv**.
- [ ] VS Code uses the **.venv** interpreter without warnings.

<details markdown>
<summary>What is this .venv folder?</summary>

**.venv** is a private folder of Python packages for this project only.
It keeps this project separate from every other project,
and **uv sync** can rebuild it at any time.

--8<-- "learn-more.md"

</details>

<details markdown>
<summary>What is uv.lock?</summary>

**uv.lock** records the exact version of every package,
so everyone who runs the project gets the same ones.

--8<-- "learn-more.md"

</details>
