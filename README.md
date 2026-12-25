# CompatTelRunner.exe after an installer on GitHub's Windows images

Run the workflow `CompatTelRunner after an installer`. Each job logs every process start (security event 4688), waits 20 minutes, and prints which service started `CompatTelRunner.exe`.

| Job | What differs |
| --- | --- |
| `installer 3.14.10`, `installer 3.12.3` | `actions/setup-python` installs a version that the image does not hold |
| `no installer` | nothing is installed |
| `installer, PcaSvc disabled 3.14.10` | the Program Compatibility Assistant service is off |

Everything here is synthetic.
