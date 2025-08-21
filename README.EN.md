> **Language**: [中文](README.md) | [English](README.EN.md)

# LED Control
## Introduction
Control Linux LEDs with simple commands, including turning them on and off. The utility is implemented in Python.

## How to Use
1. First install the LED toolkit by entering the following command in the terminal:
    ```
    pip install led_ctl
    ```
2. Use the `led` command in the terminal:
   - List available LEDs:
       ```
       led list
       ```
   - Get LED status:
       ```
       led get <led_name>
       ```
   - Set LED state(on/off):
       ```
       led set <led_name> on|off
       ```
   - Control LEDs via Web interface:
       > Executing this command starts a web server(default: <http://IP:8082>). Use `--host` and `--port` parameters to specify IP address and port
       ```
       led web [--host <host>] [--port <port>]
       ```
