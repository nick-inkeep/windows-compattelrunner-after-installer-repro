# CompatTelRunner.exe after an installer on GitHub's Windows images

Run the workflow `CompatTelRunner after an installer`. Each job logs every process start (security event 4688), runs an installer, waits 16 minutes, and prints which service started `CompatTelRunner.exe`.

| Job | What differs |
| --- | --- |
| `PcaSvc running, then an installer` | the Program Compatibility Assistant service is started first, then `actions/setup-python` installs a version that the image does not hold |
| `… no audit` | the same without the log of process starts; it only looks for the process every 10 seconds |
| `installer one minute into the job`, `installer at once` | the service is left as the job finds it |
| `PcaSvc disabled, then an installer` | the service is off |
| `PcaSvc running, no installer` | nothing is installed |

Everything here is synthetic.
