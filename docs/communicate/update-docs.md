<p class="ap-step">🟢 Communicate · Step 1 of 3</p>

# Update the Documentation

> Tell the story of the project in docs/index.md.

## 1. Write the Sections

Open **docs/index.md**.
It has sections chosen for that project.

- Replace each "Replace this with" line with your own words.
- Before you finish, delete any sections you did not use
  and add any you need to tell your story well.
- **Remove example text** that does not describe your work.

Together, your sections should answer these questions:

- What did you want to find out or build?
- What did you start with?
- What did you do, and what did you change?
- What happened, and how do you know?
- What does it mean, and what are the limits?

Show evidence that fits your project,
such as a chart, a table, a screenshot, or program output.

If your **docs/index.md** does not have suggested sections,
use these questions to create your own.

Write for a reader who has never seen the project.
Use short paragraphs and lists.

## 2. Add an Image (If It Helps)

If a chart or screenshot helps tell your story,
save the image in **docs/images/** and add it to **docs/index.md**,
with alt text that says what it shows:

```markdown
![What the image shows](images/image-name.png)
```

## 3. Preview

--8<-- "open-vscode-terminal.md"

--8<-- "windows-sac-guard.md"

Build the documentation with the command in README.md.

For a Zensical documentation site, preview it with:

```shell
uv run python -m zensical serve --open
```

Check that the documentation opens in your browser
and that any images display correctly.

When finished, press **Ctrl** + **C** in the terminal
to stop the preview server.

## Verification

- [ ] Every section has content.
- [ ] Each conclusion is tied to evidence.
- [ ] Any images display, with alt text.
