## General Description

![image](https://github.com/SequentMicrosystems/wdt-rpi/assets/63238534/2bc46528-e824-4fd0-9eb9-3f1193b23047)

The Super-Watchdog for Raspberry Pi B+, 2, 3, 4, 5 and Zero provides the safety required by mission
critical projects, implementing two major functions. It power-cycle the Raspberry Pi in case of software
lock-up, resetting not only the Pi but also any peripheral attached to it, and it prevents SD-Card failure in case of power loss, by allowing the Raspberry Pi to shut down itself safely. The 18650 Li-Ion battery can keep the Raspberry Pi running for hours, assuring continuous operation during power outages.

The watchdog has on board hardware to self-check all the major functions. Self-check is performed at
each power up. The on-board LED is flashed rapidly (5 times per second) if a hardware error is detected,
or slowly (1 time per second) to indicate normal functionality. The LED is turned on if the watchdog
resets the Raspberry Pi, and off is the Raspberry Pi is powered down for a specific time interval.

The card has a default timeout of 120 seconds. Once installed, if it does not receive a reset from
Raspberry Pi within 2 minutes, it cuts the power and restores it after 10 seconds.

Raspberry Pi needs to issue a reset command on the I2C port before the timer on the watchdog expires.
The timer period after power up and the active timer period can be set from the command line. The
number of resets is stored in flash and can be accessed or cleared from the command line.

When running on battery power, the watchdog processor monitors the battery voltage. To prevent
permanent damage to the battery due to over-discharging, the processor will cut off the power to


Raspberry Pi when the battery drops below 2.8V. A software command is available to the user to also
monitor the battery voltage. It is strongly recommended that Raspberry Pi performs a self-shutdown
then the battery voltage drops to 3.0V.

Command line software and Python drivers can be downloaded from Github.com


## Features

- A must for all RPI mission critical installation
- Cycle RPI power after software lock-up
- Prevent SD Card damage during power outages
- Run for hours on Li-Ion 18650 battery
- On board battery charger, step-up converter and intelligent power monitor
- Triple power supply jacks: micro USB, USB-C and 3.5mm Pluggable Connector
- Provide up to 3A/5V power to Raspberry Pi from Li-Ion Battery
- On board resettable fuse
- On board reset pushbutton
- All mounting hardware included: brass stand-offs, screws and nuts
- Command line, Node-RED, Python drivers


## What's in Your Kit

1. SUPER-WATCHDOG UPS HAT for Raspberry Pi

![image](https://github.com/SequentMicrosystems/wdt-rpi/assets/63238534/b19c72ed-6de5-4d8b-adda-b3a902181911)

2. Mounting hardware

![image](https://github.com/SequentMicrosystems/wdt-rpi/assets/63238534/29722ab9-6b8f-4cb7-9220-1be4ecf3dc08)

a. Two M2.5x18mm male-female brass standoffs
b. Two M2.5x5mm brass screws
c. Two M2.5 brass nuts

3. 2-Pin plug for the power supply connector

![image](https://github.com/SequentMicrosystems/wdt-rpi/assets/63238534/fb4753db-2bee-4111-bb45-7f0b40354dcc)


## Quick Start-up Guide

1. Plug your SUPER-WATCHDOG card on top of your Raspberry Pi and power up the system from
    the watchdog.
2. Enable I2C communication on Raspberry Pi using raspi-config.
3. Install the wdt software from github.com:
```bash
cd
git clone https://github.com/SequentMicrosystems/wdt-rpi.git
cd wdt-rpi
sudo make install
wdt
```
The program will respond with a list of available commands.


## Board Layout

![image](https://github.com/SequentMicrosystems/wdt-rpi/assets/63238534/3aebb2f6-44b2-413f-a132-bf4225e5154e)

The Super-watchdog comes with appropriate mounting hardware. A power LED flashes when power is
applied to the board. The top of the card is occupied by the 18650 battery holder (battery not included).
All surface mount components are installed on the bottom.

For your convenience, power can be applied to the board on any of the 3 power jacks provided. A
pluggable 2-pin 3.5mm connector, a USB 2.0 if you use Raspberry Pi Zero or 3, or a USB 3.0 is you use
Raspberry Pi 4 or 5.

On the upper left corner of the board, as shown in the above picture, is installed a pushbutton. The
button is read by the processor, which can transfer the button state to pin 37 of Raspberry Pi.

You can write your own handler to perform any task desired on your Raspberry Pi. For example, you can
shut down Raspberry Pi when the button is pressed twice.

A 2-pin header parallel to the button can be used to actuate the button from another location, when
Raspberry Pi is installed in an enclosure and the button is not accessible.


## Block Diagram

![image](https://github.com/SequentMicrosystems/wdt-rpi/assets/63238534/06b69873-fcac-4f3e-8888-7132305b85a8)

## Power Requirements

In order for the watchdog to cycle the power to Raspberry Pi, +5V power needs to be supplied only to
the watchdog. The watchdog has three power connectors: USB 2.0 and USB 3.0 connectors on the
bottom and 2.1mm barrel connector on top. The USB 2.0 connector can supply up to 1.5A, USB 3.0 up to
3A while the barrel connector up to 5A. If your Raspberry Pi system requires more than 1.5A, do not
power your system from the USB 2.

If the 5V power supply fails, the watchdog switches the power supply to battery. When running on
battery, the current supplied to Raspberry Pi is limited to 2A. Actual current drawn from battery will be
about twice the current supplied to Raspberry Pi.

**Watchdog current consumption**:
- 10 mA @ +5V

**Maximum power to Raspberry Pi**:
- 3A

**Battery charging current**:
- 400mA

**Raspberry Pi current supplied from battery**:
- 2.0A (up to 10 seconds)

**Raspberry Pi current until battery discharge**:
- 1.5A


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/wdt-rpi/assets/63238534/c14b3279-9fdf-47d7-8a3f-49c254d44a81)

## Software Setup

The watchdog board occupies the I2C address 0x30.

1. Have your Raspberry Pi ready with the latest OS.

2. Enable I2C communication:

```bash
sudo raspi-config
```


3. Install the wdt software from github.com:

```bash
cd
git clone https://github.com/SequentMicrosystems/wdt-rpi.git
cd wdt-rpi
sudo make install
wdt
```
> The program will respond with a list of available commands.

- Type `wdt -h` for online help.

- After installing the software, you can update it to the latest version with the commands:

```bash
cd ~/wdt-rpi
git pull
sudo make install
```

After installing the software, you can address the watchdog with the command `wdt`. The watchdog will
respond with a list of available commands. Any command send to the watchdog will reload the
watchdog timer.

`wdt -r[eload]`: reload watchdog timer, prevent Raspberry power cycle.

`wdt -d[efault]`: set the default watchdog timeout (seconds). The watchdog loads this value after
a power cycle. This value needs to be long enough for the boot process to complete.

`wdt -p[eriod]`: set the current watchdog period (seconds). Raspberry must address the
watchdog faster than this value to prevent a power cycle. The period will be overwritten after a
Raspberry power cycle with the default value.

`wdt -c[lear]`: clear the number of power cycles performed by the watchdog.

`wdt -off[interval]`: set the time the watchdog will keep the Raspberry power off (seconds). The
default value is 10 seconds. After each power cycle, the off interval is reset to 10 seconds. Set this
parameter to a large value to power down Raspberry Pi for a specific time interval.

`wdt -g[et] d[efault]`: get watchdog default parameter.

`wdt -g[et] p[eriod]`: get the watchdog period parameter.

`wdt -g[et] r[esets]: get the number of power cycles performed by the watchdog.

`wdt -g[et] v[in]`: get the input voltage (mV).

`wdt -g[et] off[interval]`: get the current off interval (seconds).

`wdt -g[et] vr[asp]`: get the voltage applied to Raspberry Pi (mV).

`wdt -g[et] vb[at]`: get the battery voltage (mV).

`wdt -g[et] c[harge]`: read the battery charging status (0=off, 1=charged, 2=charging, 3=fault).

`wdt -g[et] t[emp]`: get the watchdog processor temperature.


## Programing The Watchdog

After the first power up, the watchdog cuts off the power to Raspberry Pi, performs a self-check and
tries to turn on the power. The watchdog monitors the input power, the battery power and the power
supplied to Raspberry Pi. If a hardware error is detected, the watchdog flashes rapidly (5 times per
second) the on-board LED. If no error is detected, the LED flashes 1 time per second and the watchdog
enters the stand-by state, waiting to be activated.

The watchdog is activated when is addressed first time on the I2C interface. The default timeout is set to
120 sec. If the timeout expires, the watchdog will turn off the Raspberry Pi power for 10 seconds, then
turn it on again.

To disable the watchdog while setting it up, set the period to zero:

```bash
wdt -p 0
```

The watchdog can be reset either by writing a reset command from the command line ("wdt -r"), or by
toggling pin 23 (GPIO 11) on the Raspberry Pi. The commands can be issued from a memory resident
script or from cron. The script can have a resolution of 1 second, while cron can have a resolution of 1
minute.

### Reset the watchdog from a script using the command line

a. Use your favorite editor to create a script called wdt_reload with the following content:

```bash
#!/bin/bash

while true; do
  wdt -r
  sleep 60
done
```

b. Make the script executable:

```bash
chmod +x wdt_reload
```

c. Launch the script memory resident:

```bash
wdt_reload &
```

d. Set the default watchdog timer period to your desired value. In this example we use 120 sec. The
timer period needs to be longer than the "sleep" command in the wdt_reload file.

```bash
wdt -p 120
```

### Reset the watchdog from a script using the gpio interface

Same as above, with the following wdt_reload file content:

```bash
#!/bin/bash

gpio -g mode 11 out
while true; do
  gpio -g toggle 11
  sleep 60
done
```


### Reset the watchdog from crontab

Create the wdt_reload with the following content:

```bash
#!/bin/bash

wdt -r
```

Make it executable, then edit the crontab file:

```bash
crontab -e
```

Add the following line at the end:

```
* /5 * * * /home/pi/wdt-rpi/wdt_reload
```
Save the crontab file. To check that the cron is running, add at the end of the wdt_reload the date command:

```bash
echo `date` >> ~/wdt-rpi/logfile
```

After 5 minutes you should see the logfile with the timestamp when it was called by cron:
```bash
cat ~/wdt-rpi/logfile
```
> Fri Jun 28 18:04:02 PDT 2525

Remove the timestamp from the wdt_reload file. Set the watchdog period to anything shorter than 60
seconds, and wait for the watchdog to cycle the power on Raspberry Pi. Ten seconds before reboot the
watchdog will accelerate flashing it's LED. During the 10 seconds reboot, the LED will stay on.

### Scheduled power down

To schedule a Raspberry Pi power down for a specific time T(seconds), do the following:

a. Set the watchdog off interval:

```bash
wdt -off T
```

b. Set the watchdog period long enough for Raspberry Pi to shut down (10 sec recommended).

```bash
wdt -p 10
```

c. Shutdown Raspberry Pi:

```bash
sudo shutdown now
```