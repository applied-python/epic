# Windows Smart App Control

Windows 11 **Smart App Control** can block Python downloaded by uv
with the following error:

```text
An Application Control policy has blocked this file.
```

Astral is working on a solution:
[uv issue #22869](https://github.com/astral-sh/uv/issues/22869).

Follow these instructions only if you see this error.
This is the only reason to install Python yourself.
Do not disable Windows security features.

## 1. Install Python from python.org

1. In VS Code, open your project's **.python-version** file
   to see the required Python version, such as **3.14**.
   If the project does not contain this file, ask which version to install.
2. Open <https://www.python.org/downloads/windows/>.
3. Find the newest release that starts with the required version.
4. Open Windows **Settings > System > About** to check your **System type**.
5. Download the **Windows installer (64-bit)** for an x64-based processor
   or the **Windows installer (ARM64)** for an ARM-based processor.
6. Open the downloaded installer and complete the installation.

If the required Python version does not have a Windows installer available,
ask for help.

## 2. Configure uv Once

**Open PowerShell:** press the **Windows** key, type **PowerShell**,
and press **Enter**.

Paste this and press **Enter**:

```powershell
setx UV_PYTHON_PREFERENCE only-system
```

This setting tells uv to use Python already installed on your computer.
The setting is saved for future sessions.
You do not need to run the command again.

Close all open terminal windows and VS Code.
A terminal that was already open does not see the new setting.

## 3. Rebuild the Project Environment

1. Open your project folder in File Explorer.
2. If the project contains a **.venv** folder, delete only the **.venv** folder.
   uv will recreate the environment.
3. Open VS Code. Choose **File > Open Folder** and open your project folder.
4. Choose **Terminal > New Terminal**.
   Use PowerShell, not Command Prompt, Git Bash, or WSL.

In the same PowerShell window, paste this and press **Enter**:

```powershell
uv sync
```

## 4. Verify

In the same PowerShell window, paste this and press **Enter**:

```powershell
uv run python --version
```

- [ ] A Python version number appears.

If the error appears again, ask for help.
Include the exact error message from PowerShell and a screenshot.

If a version number appears, continue with your project instructions.
uv still manages your project's packages and virtual environment.

You may need to install another Python version from python.org
if a future project requires a different version.

## On an Organization-Managed Computer

Security policy may block Python even from python.org.
Ask your organization's IT team for help.
