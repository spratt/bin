# Utility Scripts

A collection of simple utility scripts that I've found useful.

## brightness

A script for controlling Apple Studio Display brightness on Linux. It cycles through three preset brightness levels (600, 6000, 60000) each time it's run.

This script uses [asdcontrol](https://github.com/nikosdion/asdcontrol) to interface with the display.

### Installing asdcontrol

First, build and install asdcontrol:

```bash
make
sudo make install
```

### Setup for passwordless operation

To avoid needing sudo for brightness control, set the setuid bit on the asdcontrol binary:

```bash
sudo chown root:root /usr/local/bin/asdcontrol
sudo chmod 4755 /usr/local/bin/asdcontrol
```

This allows the binary to run with root privileges automatically when called by the script.