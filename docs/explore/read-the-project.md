<p class="ap-step">🔵 Explore · Step 1 of 6</p>

# Read the Project on GitHub

<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

> Understand the purpose and organization of the project
> before running it.

Focus on the overall flow and purpose.
Understanding every line is not necessary.

## 1. Read the README

Open the repository on GitHub and scroll down to **README.md**.

- What does the project do?
- What problem does it address?
- How is it run?

If the project has **docs/project-instructions.md**, read it, too.
It explains what to do with this project.

## 2. Check the About Section

On the right side of the repository page, the **About** section
may include a description, a website link, and topics.
If there is a website link, open it and read the documentation home page.

## 3. Check the Activity

- Click **Commits**: how many are there, and how recent is the latest?
  What do the messages say about how the project developed?
- Open the **Actions** tab, if present: are the checks passing?

## 4. Look at the Organization

Open the folders and files that are present.
Common ones:

- **pyproject.toml**: the project's configuration,
  required Python version, and dependencies
- **src/**: the Python source code (**.py** files)
- **tests/**: automated tests
- **docs/**: documentation, often published as a website
- **data/**: input data

<details markdown>
<summary>Reading the source code</summary>

- Find the command that runs the project in README.md.
- Find the file it runs and its **main()** function.
- Follow which functions **main()** calls, what each receives
  (inside the parentheses), and what each returns.
- Note how function names explain their purpose.

</details>

## Verification

- [ ] You can explain the purpose of the project.
- [ ] You can describe how it is organized.
- [ ] You know the command that runs it.

<details markdown>
<summary>What is pyproject.toml?</summary>

**pyproject.toml** describes the whole project in one file:
its name, the Python version it needs, the packages it uses,
and the settings for its tools.

--8<-- "learn-more.md"

</details>

<details markdown>
<summary>Why is the code in a src folder?</summary>

Keeping the code in **src/** separates it from the tests, data, and documentation.
When you run **uv sync**, the project itself is installed into **.venv**,
just like the other packages it uses.
That is how commands and tests can find the code by name.

--8<-- "learn-more.md"

</details>
