
Pressing and holding the button for around 5 seconds reboots the plug between one of two setup modes, which you can differentiate by the rate at which the blue LED behind the switch flashes:

- Twice per second = "Quick Mode Configuration" (whatever that is)
- Once every 2 seconds = "Access Point Configuration", which starts up a WiFi hotspot you can connect to.

Holding the button in to switch between these two modes will restart the microcontroller, and you can hear the relay clicking off and on (or is it on and off?).

This page might be useful for someone who has worked out how the API works: https://github.com/codetheweb/tuyapi

## Access Point Configuration

The access point comes up with a name like "SmartLife-3C68" (in my example). I assume this takes part of the MAC address of the ESP.

I got the IP address `192.168.4.2`, and the gateway & DNS was at `192.168.4.1`.