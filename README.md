# CompatTelRunner.exe after an installer on GitHub's Windows images

Run the workflow `CompatTelRunner after an installer`. Each job waits until the machine has been up for the given time, installs a Python version that the image does not hold, and then looks for `CompatTelRunner.exe` for 14 minutes. If it starts, the job prints when, which service started it, and how much it read.

It is the age of the Program Compatibility Assistant service (`PcaSvc`) that counts, not the age of the machine. The service starts a little over two minutes after boot. Two jobs show it: on a machine that has been up for 15 minutes, the service is restarted 1 minute or 5 minutes before the installer.

Three more jobs do the same on `windows-2025`, with `PcaSvc` disabled, and without an installer.

The workflow `What a fix could change` tries a policy instead of disabling the service. `WSL2 with PcaSvc disabled` installs and starts a WSL2 distribution without the service.

Everything here is synthetic.
