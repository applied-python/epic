<p class="ap-step">🟡 Perform · Step 8 of 9</p>

# Make It Yours

<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

> Point the project to your account and add your name.

Your copy still names the original account and repository in places.
This is a small, safe change and a good first commit.

## 1. Find the Original Names

In VS Code, open **Find in Files**:
<span class="ap-os" data-os="windows linux">press **Ctrl** + **Shift** + **F**.</span>
<span class="ap-os" data-os="mac">press **Cmd** + **Shift** + **F**.</span>

Search for the original account name, then the original repository name.
Open each match and change links and names
that should point to **your** account and **your** repository.
Leave credits to the original authors as they are.

## 2. Add Your Name

- **pyproject.toml:** update **description** and **authors** (if present).
- **Code files you will change:** add your name or alias
  and the year and month at the top.
- **LICENSE:** keep the original notices for code you keep;
  add your name for your own contributions.
- **CITATION.cff** (if present): set yourself as author
  and update **repository-code** and **url**, or delete the file.

Keep the existing package and folder names.
They do not need to match the repository name.

## 3. Run the Project

Run it the same way as before. It should still match the baseline.

## 4. Save to GitHub

--8<-- "git-add-commit-push.md"

Suggested message: **Make the project mine**
