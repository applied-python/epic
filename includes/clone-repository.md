<!-- markdownlint-disable-file MD041 -->
<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

## 3. Copy the Repository Address

Open the repository's main page on GitHub.
Click in the browser address bar, then copy the address:
<span class="ap-os" data-os="windows linux">press **Ctrl** + **A** to select all, then **Ctrl** + **C** to copy.</span>
<span class="ap-os" data-os="mac">press **Cmd** + **A** to select all, then **Cmd** + **C** to copy.</span>

## 4. Clone the Repository

Return to the same machine terminal (PowerShell on Windows).

1. Type **git clone**
2. Press the **space bar once**.
3. Paste the address:
   <span class="ap-os" data-os="windows">**Ctrl** + **V**.</span>
   <span class="ap-os" data-os="mac">**Cmd** + **V**.</span>
   <span class="ap-os" data-os="linux">**Ctrl** + **Shift** + **V**.</span>
4. Press
   <span class="ap-os" data-os="windows linux">**Enter**</span>
   <span class="ap-os" data-os="mac">**Return**</span>
   to run the command.

Git creates a folder with the repository's name.

Wait until the terminal prompt returns.
Then list (ls) the folder contents:

```shell
ls
```

You should see the new repository folder.

If Git reports that the destination folder already exists,
stop and check which repository is already there.
Do not delete an existing project just to clone another one.

Keep this terminal open for the next step.

## Verification

- [ ] The new repository folder appears in the list.
- [ ] The terminal shows no errors.
