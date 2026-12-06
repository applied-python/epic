# Windows Smart App Control

> Windows blocks Python, with "An Application Control policy has blocked this file."

This is a common, known issue.
Windows **Smart App Control** can block the Python that uv downloads.
Python from **python.org** is allowed, so tell uv to use it.

## 1. Paste This First

In the terminal where the error appeared, paste:

```powershell
if ((Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Control\CI\Policy -ErrorAction SilentlyContinue).VerifiedAndReputablePolicyState -in 1,2) { $env:UV_PYTHON_PREFERENCE = "only-system"; "Smart App Control is on: uv will use Python from python.org. If uv finds no Python, install it from https://www.python.org/downloads/windows/ and reopen the terminal." }
```

It does nothing when Smart App Control is off.
It applies to this terminal only, so paste it again in each new terminal.

## 2. Install Python from python.org (if needed)

If uv then reports that no Python was found:

1. Open [python.org/downloads/windows](https://www.python.org/downloads/windows/).
2. Install the version named in the project's **.python-version** file
   (or the latest release if there is none), 64-bit.
3. Close and reopen the terminal, and paste the command above again.

## 3. Recreate the Environment

In the project root, delete the **.venv** folder, then:

```powershell
uv sync
uv run python -c "import sys; print(sys.executable)"
```

The path shown is inside the project's **.venv** folder.

## On an Organization-Managed Computer

Security policy may block Python even from python.org.
Ask your organization's IT team for help.
