<!-- markdownlint-disable-file MD041 -->
<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

## Save to GitHub

In a VS Code terminal in the project root,
paste one command at a time.
Replace **your message here** with what changed and why,
keeping the double quotes:

```shell
git add .
git commit -m "your message here"
git push -u origin main
```

- **git add .** stages every change, including deleted files.
- **git commit** records the staged changes with your message.
- **git push** sends the commit to GitHub.

After the first push, **git push** alone is enough.

<details markdown>
<summary>If the commit stops or fails</summary>

Git hooks run when you commit.
If they **changed files**, run **git add .** and the same
**git commit** command again.
If they **report errors**, read the message, fix the problem, and try again.

</details>

## Verification

- [ ] The push finishes without an error.
- [ ] Your commit message appears under **Commits** on GitHub.
- [ ] After a few minutes, the **Actions** tab shows green checks (if the project uses Actions).
