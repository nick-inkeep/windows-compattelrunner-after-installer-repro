# CompatTelRunner.exe after an installer on GitHub's Windows images

Run the workflow `CompatTelRunner after an installer`. Each job waits until the machine has been up for the given time, installs a Python version that the image does not hold, and then looks for `CompatTelRunner.exe` for 14 minutes. If it starts, the job prints when, which service started it, and how much it read.

Two more jobs do the same with the Program Compatibility Assistant service (`PcaSvc`) disabled, and without an installer.

Everything here is synthetic.
