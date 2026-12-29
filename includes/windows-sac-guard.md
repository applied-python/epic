<!-- markdownlint-disable-file MD041 -->
<!-- Snippet included by docs pages; not a standalone page. -->

<div class="ap-os ap-howto" data-os="windows" markdown>

**Windows: paste this first.** It prevents Smart App Control
from blocking Python, and does nothing when Smart App Control is off.

```powershell
if ((Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Control\CI\Policy -ErrorAction SilentlyContinue).VerifiedAndReputablePolicyState -in 1,2) { $env:UV_PYTHON_PREFERENCE = "only-system"; "Smart App Control is on: uv will use Python from python.org. If uv finds no Python, install it from https://www.python.org/downloads/windows/ and reopen the terminal." }
```

Paste it again in each new terminal.
If Python is still blocked, see
[Windows Smart App Control](https://professional-analytics.github.io/epic/known-issues/windows-smart-app-control/).

</div>
