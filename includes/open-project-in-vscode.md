<!-- markdownlint-disable-file MD041 -->
<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

## 1. Open the Project Folder

In the same terminal, go into the repository folder
and open it in VS Code.
Replace **repo-name** with the repository's exact name:

```shell
cd repo-name
code .
```

**code .** (code dot) opens the current folder as the project in VS Code.

If **code .** does not work, start VS Code,
choose **File > Open Folder**, and select the repository folder.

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
