<!-- markdownlint-disable-file MD041 -->
<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

Print working directory (pwd) to show the folder you are in:

```shell
pwd
```

The path should end with the repository's name.
Do not continue if you are in the wrong folder.

Now open the project in VS Code:

```shell
code .
```

**code .** (code dot) opens the current folder as the project in VS Code.

If VS Code asks whether you trust the authors of the files,
confirm only if you trust the source of the project.

<span class="ap-os" data-os="mac">If **code** is not found, see the
**Add the code command** instructions in
[Install VS Code](https://professional-analytics.github.io/setup/install-vscode/),
then open a new machine terminal and repeat this step.</span>

If **code .** still does not work, start VS Code,
choose **File > Open Folder**, and select the repository folder.

From this point forward, use the terminal inside VS Code
for commands related to this project.

<details markdown>
<summary>Why open the project folder itself?</summary>

Opening exactly the project folder means:

- the VS Code terminal starts in the project root
- VS Code finds the project's environment
- Git commands run in the right repository

Use one VS Code window per project.

</details>

## 2. Install Recommended Extensions

If VS Code shows a **Recommended Extensions** popup, click **Install All**.

## Verification

- [ ] The project is open in VS Code.
- [ ] The Explorer shows the project's files at the top level,
      not the parent **Repos** folder.
