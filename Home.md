# Rasp Pi Setup

Download both **bt_server_gpio** and **bt_gpio_config.cfg** to your raspberry pi desktop.

Make sure bt_server_gpio is executable
`chmod +x bt_server_gpio`

Follow the steps to [install retrogame](https://learn.adafruit.com/retro-gaming-with-raspberry-pi/adding-controls-software)


edit your /etc/rc.local file to look like the following
```bash
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# Print the IP address
_IP=$(hostname -I) || true
if [ "$_IP" ]; then
  printf "My IP address is %s\n" "$_IP"
fi

/usr/local/bin/retrogame /home/pi/Desktop/bt_gpio_config.cfg &
/home/pi/Desktop/bt_server_gpio &
exit 0
````

Connect your **GPIO** pins:
[Useful pinout](https://pinout.xyz/)
```LEFT     4  <-> 14
RIGHT    17 <-> 15
UP       27 <-> 18
DOWN     22 <-> 23
SELECT   9  <-> 25
START    11 <-> 8
A        0  <-> 1
B        6  <-> 12
X        19 <-> 16
Y        26 <-> 21
```

Then **REBOOT**, connect your app and configure the inputs (might need a keyboard for this).
