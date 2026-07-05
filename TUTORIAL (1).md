# Building a Portable Thermal-Print Photobooth

A build guide for a battery-powered photobooth on a Raspberry Pi 3B; i.e.
wait for a button press, countdown, capture, process the image, print it,
then back to waiting. That's the entire behavior of the device, and every
part below exists to make one piece of that loop work.

---

## Parts List

| Part | Notes |
|---|---|
| Raspberry Pi 3B / 3B+ | Self explanatory |
| microSD card, 16GB+ | Holds the OS and code |
| USB power bank, 5V/2.5A+, 10,000mAh+ | Needs to actually sustain 2.5A. Cheaper banks throttle down and can cause reboots once the screen and printer are both drawing power |
| Pi Camera Module v2 | Connects via ribbon cable, not USB |
| Official 7" touchscreen (DSI) | Ribbon cable plus GPIO power, a different setup than a plug-in HDMI monitor |
| USB thermal printer, ESC/POS compatible | ESC/POS is the command language most receipt printers speak. Worth confirming before you buy |
| Arcade push button | Any momentary switch works |
| Jumper wires | For connecting the button to GPIO |
| Enclosure material | Needs to fit the power bank in there too |

---

## 1. Flash and Update the OS

Grab **Raspberry Pi Imager** from raspberrypi.com/software, choose
**Raspberry Pi OS (64-bit), Bookworm**, and before you flash, click the
gear icon to set up Wi-Fi and turn on SSH. That way you can control the
Pi remotely later without hunting down a spare keyboard.

Once it's booted:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

A lot of older photobooth tutorials online were written for an ancient OS
version, and in my opinion half the errors people run into come from
following steps that don't match what's actually installed. Updating
first sidesteps most of that.

---

## 2. Camera

Connect the ribbon cable carefully, lift the plastic tab on the camera
port, slide the cable in with the contacts facing the right way, then
push the tab back down. Touch something grounded first since the camera
sensor is sensitive to static.

Check that the Pi sees it:

```bash
rpicam-hello --list-cameras
```

If it's not showing up, there are two usual suspects: the ribbon isn't
seated right (power off, reseat, try again), or `camera_auto_detect=1` is
missing from `/boot/firmware/config.txt`.

Install the library:

```bash
sudo apt install -y python3-picamera2
```

---

## 3. Button

Wire one leg to a **Ground** pin, and the other to a **GPIO pin** (this
guide uses GPIO 16). [pinout.xyz](https://pinout.xyz) is the fastest way
to find exactly where those pins live on your board.

`gpiozero`, the library that reads the button in code, comes preinstalled
on Raspberry Pi OS, so there's nothing extra to install here.

---

## 4. Thermal Printer

Plug it in over USB, then find its ID:

```bash
lsusb
```

You're looking for something like:
```
Bus 001 Device 004: ID 0416:5011 Winbond Electronics Corp.
```
`0416:5011` is the vendor ID and product ID. Keep those handy for the
script.

Install the library that talks to it:

```bash
pip install python-escpos pillow --break-system-packages
```

(That flag is needed because Bookworm blocks plain system-wide pip
installs by default. A virtual environment works too if you'd rather
avoid it.)

To use the printer without typing `sudo` every time, add a permissions
rule:

```bash
sudo nano /etc/udev/rules.d/99-thermalprinter.rules
```
```
SUBSYSTEM=="usb", ATTR{idVendor}=="0416", ATTR{idProduct}=="5011", MODE="0666"
```
```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

---

## 5. The Script

`photobooth.py` does five things in order: it sets up the camera, button,
and printer once at startup, waits for a button press, runs a countdown,
takes the photo, then processes and prints it.

The processing step is worth understanding, not just running. Thermal
printers can only print black or nothing, no gray. So the photo gets
resized to fit the paper width, converted to grayscale, then **dithered**:
turned into black-and-white dots arranged to look gray from a normal
viewing distance, the same trick old newspaper photos used.

Run it manually first:

```bash
python3 photobooth.py
```

Watching it run in the terminal makes it much easier to catch problems
than debugging blind after it's set to autostart.

---

## 6. Start on Boot

Once it's working reliably, set it up as a **systemd service** so it
launches automatically and restarts itself if it ever crashes:

```bash
sudo nano /etc/systemd/system/photobooth.service
```

```ini
[Unit]
Description=Photobooth
After=multi-user.target

[Service]
ExecStart=/usr/bin/python3 /home/pi/photobooth/photobooth.py
WorkingDirectory=/home/pi/photobooth
User=pi
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable photobooth.service
sudo systemctl start photobooth.service
```

If it's misbehaving, check the logs:

```bash
journalctl -u photobooth.service -f
```

---

## 7. Power (Since It's Portable)

The power bank needs to hold 2.5A+ steady. Thermal printers pull a short
current spike while actually printing, and a weak bank can brown out
right in the middle of one. If your printer has its own barrel-plug power
input rather than running purely off USB, it'll need its own tap from the
bank as well.

Test the real runtime under full load, with the screen, camera, and
printer all running, before you trust it at an actual event. The
battery's rated capacity on the box rarely matches real-world hours.

---

## Troubleshooting

| Problem | Likely cause |
|---|---|
| Camera not detected | Ribbon not seated, or `camera_auto_detect=1` missing |
| Printer throws a USB error | Wrong vendor/product ID, or endpoints don't match your printer |
| Random reboots or crashes | Power bank can't sustain 2.5A+ under load |
| Doesn't launch on boot | Check `journalctl -u photobooth.service -f` for the actual error |
