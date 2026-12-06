<p class="ap-step">🟡 Perform · Step 9 of 9</p>

# Make a Technical Modification

<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

> Change one thing, predict the effect, and check it.

## 1. Choose One Small Change

If the project's README suggests modifications, choose one of those.
Otherwise, change one setting, input, calculation, or output label.

Change **only one thing**,
so any difference in the results can be traced to it.

## 2. Predict the Effect

Write one sentence:

> If I change **x**, I expect **y** because **z**.

## 3. Make the Change

Edit the file in VS Code, then check that Git sees only that change:

```shell
git status
git diff
```

## 4. Run and Compare

Run the project the same way as the baseline and compare.

- **Changed as predicted:** the modification worked.
- **No difference:** check the file was saved and the setting is actually used.
- **Changed differently than predicted:** note what happened.
  An unexpected result is useful information.
- **An error:** read it from the last lines; it names the file and line.

<details markdown>
<summary>To undo everything since the last commit</summary>

```shell
git restore .
```

This discards all uncommitted changes and returns to the last saved version.

</details>

## 5. Record It

Keep short notes: what changed, why, what you predicted,
and what happened.
They become part of your project documentation later.

## 6. Save to GitHub

--8<-- "git-add-commit-push.md"

Suggested message: **Change x to see y**
