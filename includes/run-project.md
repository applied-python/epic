<!-- markdownlint-disable-file MD041 -->
<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

## 1. Find the Run Command

Open **README.md** and find the command(s) that run the project.
Only run code from sources you trust.

## 2. Run It

--8<-- "open-vscode-terminal.md"

Paste each command, one at a time, and press
<span class="ap-os" data-os="windows linux">**Enter**</span><span class="ap-os" data-os="mac">**Return**</span>.

If a chart window opens, examine the results before closing it.
For a program that continues running, follow the README's
instructions for stopping it, or press **Ctrl** + **C** in the terminal.

Wait for the terminal prompt to return before running another command.

## 3. Check the Results

- The terminal shows no errors.
- The outputs the README describes were created or updated.
- The results match what the README says to expect.

If something fails, read the error starting from the last lines.
They usually name the file and line.
On Windows, "An Application Control policy has blocked this file" is a
[known issue](https://professional-analytics.github.io/epic/known-issues/windows-smart-app-control/).

## Verification

- [ ] The project runs without errors.
- [ ] The expected results are produced.
