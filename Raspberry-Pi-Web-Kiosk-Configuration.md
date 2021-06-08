# Raspberry Pi Web Kiosk Configuration

In order to effectively use the Raspberry Pi as a display we need to:

* launch a web browser in full screen mode
* determine the URL of a single-page JavaScript application to run for display and load that URL
* recover from browser crashes, power failures or network outages
* minimize wear on the SD card, to avoid period replacement

Our most recent version of the kiosk stack is based on the Raspberry Pi OS (based on Debian Buster) provided by the Raspberry Pi Foundation. This version has the advantage of including support for the Overlay File System which allows us to make the SD card read-only. Prior versions our stack were based on the older Raspbian OS and required more gymnastics to make the SD card read-only.

## Added functionality

The following modules are added to the base OS:

apt-get install unclutter
apt-get install lwp-perl
apt-get install libjson-perl

unclutter allows the cursor to be hidden when inactive. The Perl modules are used as part of the startup script.

## Autostart process

The kiosk autostarts by adding the following lines to /etc/xdg/lxsession/LXDE-pi/autostart

    xset -dpms
    xset s off
    xset s noblank

    unclutter -idle 0 &
    /etc/raspbian-loader/transit-appliance-loader/startup.sh

## startup.sh

The startup.sh process uses Perl to obtain the MAC address for the processor's hardware connection (ETH0), which is used as a unique identifier for the device's configuration. This is written out to a JavaScript file to make it available to the [[JavaScript Bootloader]] (discussed separately). The startup script then launches the Chromium web browser in a loop (so that if it crashes it is relaunched) loading an HTML file from disk which initiates the bootloader.

## cron jobs and recoverability

Our kiosk configuration also adds three cron jobs:

    \# regularly check network connectivity and reboot if we have issues
    0,10,20,30,40,50 * * * * /etc/raspbian-loader/transit-appliance-loader/check_network.pl

    \# communicate healthcheck ping from OS level
    0,30 * * * * /etc/raspbian-loader/transit-appliance-loader/oshealth.pl

    \# reboot daily
    0 3 * * * /sbin/shutdown -r now

The first script tests network connectivity every 10 minutes and reboots the device if connectivity has been lost.

The second script is part of a heartbeat process that both reports OS status and queries whether application level heartbeats are healthy. If the heartbeat server reports that the device is not running correctly, the device reboots.

The final script reboots the device daily in the early morning. This is intended to head off any issues (e.g., memory leaks) from long-running processes.
