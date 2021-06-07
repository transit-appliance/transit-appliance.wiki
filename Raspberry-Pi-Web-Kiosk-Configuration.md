# Raspberry Pi Web Kiosk Configuration

In order to effectively use the Raspberry Pi as a display we need to:

* launch a web browser in full screen mode
* determine the URL of a single-page JavaScript application to run for display and load that URL
* recover from browser crashes, power failures or network outages
* minimize wear on the SD card, to avoid period replacement


Chris Smith <chris@chrissmith.us>
Nov 21, 2020, 2:46 PM
to Chris

- start from standard desktop OS
- add packages:
apt-get install unclutter
apt-get install lwp-perl
apt-get install libjson-perl
- add the following to the end of /etc/xdg/lxsession/LXDE-pi|autostart

xset -dpms
xset s off
xset s noblank

unclutter -idle 0 &
/etc/raspbian-loader/transit-appliance-loader/startup.sh

- turn on overlay via raspi-config