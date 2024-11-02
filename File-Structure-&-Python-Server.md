# File Structure & Python Server

## File Structure
- **/var/www/html**: Contains PHP and JavaScript files.
  - `command.php`: PHP file for plotter commands.
  - `calibration.php`: HTML file (no PHP code) for calibration.
  - `javascript.js`: JavaScript file for frontend interactions.
- **/usr/local/bin/plottybot.py**: Python script for the command server.
- **/root/variables.json**: JSON file for saving working variables across reboots.

## Python Server Functionality
- **Port**: Listens on port 1337 at address 127.0.0.1.
- **Communication**: Utilizes sockets for command handling.
- **Multithreading**: Manages frontend commands via a separate thread.
- **Libraries**: Uses `pigpio` for servo motor control and `RPi.GPIO` for stepper motors and limit switches.

## Navigation
- [Previous: Introduction & Setup](Introduction-&-Setup)
- [Next: Starting at Boot](Starting-at-Boot)
- [Overview](Home)
