<!-- markdownlint-disable-file MD041 -->
<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

## 1. Copy the Repository Address

Open the repository's main page on GitHub.
Click in the browser address bar, then copy the address:
<span class="ap-os" data-os="windows linux">press **Ctrl** + **A** to select all, then **Ctrl** + **C** to copy.</span>
<span class="ap-os" data-os="mac">press **Cmd** + **A** to select all, then **Cmd** + **C** to copy.</span>

## 2. Open a Machine Terminal

--8<-- "open-terminal.md"

## 3. Go to Your Repos Folder

Paste this command and run it:

<div class="ap-os" data-os="windows" markdown>

```powershell
cd C:\Repos
```

</div>

<div class="ap-os" data-os="mac linux" markdown>

```shell
cd ~/Repos
```

</div>

## 4. Clone the Repository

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

Git creates a folder inside **Repos** with the repository's name.

## Verification

- [ ] The repository folder appears inside **Repos**.
- [ ] The terminal shows no errors.
