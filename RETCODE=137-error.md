When a Linux command (for example, "date") exits, it has an exit code, also called a "return code" or "RETCODE".  A code of 0 means the command was successful and a non-zero code means there was some problem.  It's up to the developer of the command to specify what each non-zero code means.  When Allsky commands detect an issue, like a required file not found, they print an error message then exit with a non-zero code.

An exit code of 137 usually means the command was forcefully killed by an outside source, often the Linux kernel. Basically, the command got its head chopped off so wasn't able to output any message.  It just stopped with no warning.  When this happens to an Allsky command, the log file will usually contain a message with **Killed** in it, and often with **RETCODE=137** in it.

If you are using a RPiHQ camera and get a notification message saying `ERROR  See /var/log/allsky.log for details` and the log file contains entries similar to the following:
~~~
Jan 20 18:45:50 allsky allsky.sh[4480]: /home/pi/allsky/allsky.sh: line 225:  4562 Killed "${ALLSKY_HOME}/${CAPTURE}" "${ARGUMENTS[@]}"
Jan 20 18:45:50 allsky allsky.sh[4480]: 'capture_RPiHQ' exited with RETCODE=137
~~~

that usually means the Linux kernel killed the command because it was using more memory than was available.
This can also happen when [a timelapse is being created](https://github.com/thomasjacquin/allsky/wiki/Troubleshooting:-timelapse), and the solution is the same - [increase swap space](https://github.com/thomasjacquin/allsky/wiki/Increase-swap-space). Start with 1 GB (1024 MB) of swap and if that doesn't help, try 2 GB (2048 MB).

This problem happens more often on Pi's with small amounts of memory such as the Pi Zero with only 512 MB.  It's less likely (although still possible) on a Pi 4 with 4 or 8 GB of memory.