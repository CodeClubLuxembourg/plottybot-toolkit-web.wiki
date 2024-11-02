# Starting at Boot

## Overview
The PlottyBot Python server is configured to start automatically during boot. This is set up using the `/etc/rc.local` file. Key components include:
- **pigpiod**: Raspberry Pi GPIO daemon, initiated at boot.
- **Logging**: Error output from `plottybot.py` is logged to `/var/log/plottybot.stderr.log`.
- **Screen Session**: The server runs in a detached screen session named "plottybot."

## Navigation
- [Previous: Python Server Functionality](Python-Server-Functionality)
- [Next: Debugging and Management](Debugging-and-Management)
- [Overview](Home)
