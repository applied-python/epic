<p class="ap-step">🟡 Perform · Step 8 of 9</p>

# Make It Yours

<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

> Point the project to your account and add your name.

Your copy still names the original account in places.
This is a small, safe change and a good first commit.

## 1. Turn on Autosave

In VS Code, click **File** in the menu bar and look for **Auto Save**.
If it does not have a check mark next to it, click it to enable **automatic saving**.
With Auto Save enabled, VS Code automatically saves your edits.
Otherwise, you must select **File > Save** after each change.

## 2. Find the Original Account Name

In VS Code, open **Find in Files**:
<span class="ap-os" data-os="windows linux">press **Ctrl** + **Shift** + **F**.</span>
<span class="ap-os" data-os="mac">press **Cmd** + **Shift** + **F**.</span>

Search for the original account name.
Open each match and change links
that should point to **your** account.

Your repository has the same name as the original,
so only the account name changes.

## 3. Add Your Name

This is your project now.
Make it something only you would make.

Choose one. Both are welcome:

- **Replace (easier):** change the original author's name to yours.
- **Add (more advanced):** keep the original author's name and add yours.

Use your name or alias in these files:

- **README.md:** update the author and the date.
- **pyproject.toml:** update **description** and **authors** (if present).
- **Code files you will change:** update the author
  and the year and month at the top.
- **LICENSE:** if it says **MIT No Attribution (MIT-0)**,
  you may replace the original author's name or add yours.
  For any other license, keep the original notice and add yours.
- **CITATION.cff** (if present): set yourself as author
  and update **repository-code** and **url**, or delete the file.

Keep **name** in **pyproject.toml** and the folder name inside **src/**.
The project's commands and checks depend on them.

## 4. Run the Project

Run it the same way as before. It should still match the baseline.

## 5. Save to GitHub

Suggested commit message: **Make the project mine**

--8<-- "git-add-commit-push.md"
