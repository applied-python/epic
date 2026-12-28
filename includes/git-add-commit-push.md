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

<details markdown>
<summary>If push fails due to email privacy restrictions (GH007)</summary>

GitHub may reject your push if a commit uses your private email address.
This can happen when returning to an older project.

Check the email address Git is using for this repository:

```shell
git config --show-origin --get user.email
```

Follow [Configure Git](https://professional-analytics.github.io/setup/configure-git/)
to find and configure your GitHub noreply email address.

If this repository still uses the wrong address,
replace the example address below with your own GitHub noreply address:

```shell
git config --local user.email "ID+USERNAME@users.noreply.github.com"
```

Changing your Git configuration affects future commits,
not existing commits.

If the rejected commit is your own most recent commit,
has not been pushed, and you have no uncommitted changes,
update its author information and push again:

```shell
git commit --amend --no-edit --reset-author
git push -u origin main
```

Keep GitHub's email privacy protection enabled.
If several unpushed commits contain your private email address,
ask for help before proceeding.
Do not force-push or rewrite previously published commits.

</details>

## Verification

- [ ] The push finishes without an error.
- [ ] Your commit message appears under **Commits** on GitHub.
- [ ] After a few minutes, the **Actions** tab shows green checks (if the project uses Actions).

## Verification

- [ ] The push finishes without an error.
- [ ] Your commit message appears under **Commits** on GitHub.
- [ ] After a few minutes, the **Actions** tab shows green checks (if the project uses Actions).
