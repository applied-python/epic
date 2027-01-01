<!-- markdownlint-disable-file MD041 -->
<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

--8<-- "open-vscode-terminal.md"

Paste one command at a time.

Check which repository you are working in:

```shell
git remote -v
```

The origin URLs should point to your GitHub repository,
not the original project.

Check which files you changed:

```shell
git status
```

Review the listed files.
Do not commit secrets, private data, environment folders,
unexpected files, or very large files.

Stage your changes:

```shell
git add .
```

Check what will be committed:

```shell
git status
```

If everything is correct, commit your changes.
Paste this, but **do not press Enter yet**:

```shell
git commit -m "your message here"
```

1. Press the **Left Arrow** key once to move before the closing quote.
2. Use **Backspace** to delete **your message here**, keeping both quotes.
3. Type what changed and why.
4. Press <span class="ap-os" data-os="windows linux">**Enter**</span><span class="ap-os" data-os="mac">**Return**</span>.

After the commit succeeds, send it to GitHub:

```shell
git push -u origin main
```

If **git status** showed a branch other than **main**,
use that branch's name instead.

- **git add .** stages changes, including deleted files.
- **git commit** records the staged changes with your message.
- **git push** sends the commit to GitHub.

After the first push, **git push** alone is enough.

<details markdown>
<summary>If GitHub asks you to sign in</summary>

Your Git name and email identify your commits
but do not sign you in to GitHub.

If a browser sign-in prompt appears, follow it using your GitHub account.

If Git asks for your GitHub password or authentication fails,
see [Caching your GitHub credentials in Git](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git).

Do not enter your GitHub account password as a Git terminal password.
Never save access tokens in your project files.

</details>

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
- [ ] After a few minutes, the **Actions** tab shows green checks for your new commit (if the project uses Actions).
