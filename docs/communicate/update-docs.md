<p class="ap-step">🟢 Communicate · Step 1 of 3</p>

# Update the Documentation

> Tell the story of the project in docs/index.md.

## 1. Write the Sections

Open **docs/index.md**.
If it already defines sections, use those.
Otherwise, use these, in order:

| Section | Contains |
| --- | --- |
| Opening | Title, your name or alias, year and month, short summary |
| Data | The data, its source, and what one record represents |
| Techniques | The techniques and tools applied, and where each is used |
| Modifications | What you changed, why, and the observed effect |
| Methods and Settings | Methods and the settings that affect results |
| Verification | The checks performed and what they showed |
| Results | Numeric results and at least one chart |
| Observations | What the results show |
| Interpretation | What the observations mean |
| Limitations | Limitations and assumptions |
| Next Steps | What could be done next |

Write for a reader who has never seen the project.
Use short paragraphs and lists.

## 2. Add a Chart

Save a chart image in **docs/images/** and add it to **docs/index.md**,
with alt text that says what it shows:

```markdown
![What the chart shows](images/chart-name.png)
```

## 3. Preview

--8<-- "windows-sac-guard.md"

Build or preview the documentation with the command in README.md.

## Verification

- [ ] Every section has content.
- [ ] At least one chart displays, with alt text.
- [ ] Each conclusion is tied to a result or chart.
