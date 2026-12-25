# CompatTelRunner.exe after an installer on GitHub's Windows images

Run the workflow `CompatTelRunner after an installer`. Each job logs every process start (security event 4688), waits 20 minutes, and prints which service started `CompatTelRunner.exe`.

| Job | What differs |
| --- | --- |
| `windows-latest, installer` | `actions/setup-python` installs a version that the image does not hold |
| `windows-latest, no installer` | nothing is installed |
| `windows-latest, installer, PcaSvc disabled` | the Program Compatibility Assistant service is off |
| `windows-2022, installer` | an image where that service is disabled |

Everything here is synthetic.
