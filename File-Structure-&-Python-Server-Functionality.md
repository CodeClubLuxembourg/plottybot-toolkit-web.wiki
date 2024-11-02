# File Structure & Python Server Functionality

## File Structure
The PlottyBot project follows a structured file organization for managing frontend and backend components:
- **/var/www/html**: Contains PHP and JavaScript files.
  - `command.php`: PHP file for handling plotter commands.
  - `calibration.php`: HTML file used for manual calibration (contains no PHP code).
  - `javascript.js`: JavaScript file for frontend interactions.
- **/usr/local/bin/plottybot.py**: The main Python script for the command server.
- **/root/variables.json**: JSON file for storing working variables across reboots.

## Python Server Functionality
The Python server plays a key role in handling commands and facilitating communication between the frontend and backend:
- **Listening Port**: Operates on port 1337 at address 127.0.0.1.
- **Sockets**: Utilizes socket communication to manage commands.
- **Multithreading**: Processes incoming commands through separate threads for efficient handling.
- **Libraries Used**:
  - `pigpio` for servo motor control.
  - `RPi.GPIO` for stepper motors and limit switches.

## Navigation
- [Previous: Introduction, System Requirements & Installation](Introduction,-System-Requirements-&-Installation)
- [Next: Starting at Boot & Key Components](Starting-at-Boot-&-Key-Components)
- [Overview](Home)
