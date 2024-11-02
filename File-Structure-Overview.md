# File Structure & Python Server

## File Structure
- **/var/www/html**: Contains frontend files (PHP, JavaScript).
- **/usr/local/bin/plottybot.py**: Python script for the command server.
- **/root/variables.json**: Stores variables across reboots.

## Python Server Functionality
- Listens on port 1337.
- Uses `pigpio` and `RPi.GPIO` for motor control.
- Configured to start at boot via `/etc/rc.local`.

## Navigation
- [Previous: Introduction & Setup](Introduction-&-Setup)
- [Next: Debugging, Management & Frontend Overview](Debugging-Management-&-Frontend-Overview)
- [Overview](Home)
