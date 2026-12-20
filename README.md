# Pi-lomar 3D Printed Miniature Observatory with Raspberry Pi

![Photo of the Pi-lomar observatory on a green cutting mat: a white printed dome with its doors open showing the camera and lens on their black mount inside, on a black printed base with an adjustable foot](images/cover.jpg)

A working miniature observatory you can print. The Raspberry Pi High Quality Camera with a 16 mm lens is the telescope; it sits in a printed alt-azimuth mount under a printed dome. You pick a target from the planet, Messier, NGC or star catalogues over an SSH session, and the Raspberry Pi works out where it is, turns the mount with two NEMA 17 steppers, keeps tracking it and takes a batch of exposures (JPG and raw DNG) that you stack on your computer afterwards.

Remix of [Pi-lomar - 3D Printed Working Miniature Observatory Using Raspberry Pi](https://www.instructables.com/Pi-lomar-3D-Printed-Working-Miniature-Observatory-/) by MattHh, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The software the guide installs is the open source Pi-lomar project (Python and CircuitPython, GPL-3.0) by MattHh. The guide downloads it from its own repository at a pinned commit; the same files are in `source/upstream/github/`, with the author's 125-page manual and wiring guide in `source/upstream/github/docs/` and the optional circuit board (Gerber files) in `source/upstream/github/gerber/PCB-2023-12-14/`. The 43 print files are in `print-files/`. The files attached to the original Instructable (STL, the 3D printing guide, the schematic and the step photos) are in `source/upstream/files/` and `source/upstream/images/`.

Pi-lomar is a small printed observatory. A Raspberry Pi High Quality Camera with a 16 mm lens is the telescope. It sits
in a cradle that tilts up and down (altitude) inside a tower that turns left and right on a Lazy Susan bearing
(azimuth). Two NEMA 17 stepper motors drive the two axes through brass worm gears and printed herringbone gears. A
Raspberry Pi 4 runs the Pi-lomar software: you pick a target over SSH, it works out where the target is, moves the
mount, keeps tracking it and takes a batch of exposures that you stack later on your computer. A small Pimoroni
Tiny2350 microcontroller with two DRV8825 driver boards produces the exact step timing for the motors.

The software is open source (GPL-3.0) by the original designer and is used unchanged. It is not weatherproof: use it
outside only in dry weather and bring it in afterwards. Plan several weekends; the print alone takes a few days.

### What you need

- The printed parts (section 3): about 2 kg of black PLA and 2 kg of white PLA for the original look.
- Everything in the Bill of Material: Raspberry Pi 4 with its 5.1 V 3 A USB-C supply and a 32 GB microSD card, the HQ
  Camera (C/CS mount), a 16 mm C- or CS-mount lens, a 30 cm camera cable, two DRV8825 drivers, two 0.9 degree NEMA 17 motors
  (4-wire), a 12 V 3 A adapter with a barrel jack to screw terminal adapter, the motor board parts (perfboard, headers,
  BC548 transistor, 680 ohm and 10k resistors, three 47 uF capacitors, screw terminals), a 250 mm Lazy Susan bearing,
  two 1:60 worm gear sets, 635 and 626 ball bearings, 5 mm and 6 mm steel rod, shaft collars, a 6 mm flange coupling,
  M5 / M4 / M3 / M2.5 screws and nuts, super glue and cable ties.
- One **Pimoroni Tiny2350** microcontroller (the original used the Tiny2040, which also works). Neither shop on the Bill
  of Material sells it; order it from Pimoroni or an electronics distributor (Adafruit, DigiKey). Pick the version with
  headers, or solder pin headers to it.
- Tools: soldering iron, multimeter, metric hex keys, a junior hacksaw and needle files. A small screwdriver for the
  driver potentiometers and side cutters help.
- A computer with Raspberry Pi Imager, an SSH terminal (and optionally a VNC viewer), and Wi-Fi for the Pi.

Optional: instead of the hand-wired motor board you can order the original printed circuit board. Its Gerber files are
in this repository (folder `source/upstream/github/gerber/PCB-2023-12-14`, the Tiny + DRV8825 board).
The other folder, `PCB-2025-12-15`, is a different design for a Pico 2 with TMC2209 drivers and does not fit the parts
in this guide.

### 1. Set up the Raspberry Pi

The original designer recommends getting the software and electronics working first; you can run the whole program
before printing anything.

1. In Raspberry Pi Imager choose Raspberry Pi 4 and **Raspberry Pi OS (64-bit) with desktop** based on **Bookworm**
   (Debian 12). If a newer release is the default, Bookworm is under Raspberry Pi OS (other) / Legacy.
2. In the Imager settings set the hostname `pilomar`, the user name **`pi`** with a password of your choice, your Wi-Fi
   and time zone, and enable SSH. The software expects the user `pi`: its folders are fixed at `/home/pi/pilomar`.
3. Boot the Pi and log in with `ssh pi@pilomar.local`. Run `sudo raspi-config` and under Interface Options enable
   **VNC** and the **Serial Port**; when asked, say **No** to a login shell over serial and **Yes** to the serial
   hardware. Keep the Pi booting to the desktop. Reboot.
4. Download the tested version of Pi-lomar into your home folder and unpack it:
   `cd ~`, then
   `wget https://github.com/Short-bus/pilomar/archive/df60a73d44b24ad3944f541ead750af348743187.zip -O pilomar.zip`,
   then `unzip pilomar.zip`, then `mv pilomar-df60a73d44b24ad3944f541ead750af348743187 pilomar`.
   The same files are in `source/upstream/github` of this repository.
5. Read the build script first (always check scripts from the internet), then run it:
   `cd /home/pi/pilomar/scripts`, `chmod +x *`, `./buildpilomar_bookworm64`. It updates the system and installs
   skyfield, OpenCV, astroalign, pandas and astropy from the Raspberry Pi OS packages. It takes a while.
6. Do not start Pi-lomar yet; it stops when the microcontroller is missing.

### 2. Camera and focus

1. With the Pi switched off, connect the HQ Camera to the Pi camera socket with the 30 cm cable (contacts towards the
   board on both ends). Screw the 16 mm lens on. A C-mount lens needs the C-CS adapter ring that
   comes with the camera; a CS-mount lens screws on without it.
2. The software is set up for this 16 mm lens (about 21 degrees field of view). Other lenses need parameter changes.
3. Focus once and leave it: open the Pi desktop (VNC) and run `rpicam-hello -t 0` for a live picture. Point the camera
   at something very far away in daylight (or the Moon at night) and turn the focus ring until it is sharpest, then lock
   the ring screw. Set the aperture to about f/2.8 or a little smaller.

### 3. Print the parts

PLA, 0.2 mm layers for most parts and about 0.12 mm for the parts with gear teeth (ring gear, drive wheels, altitude
hubs) and the adjustable feet; 3 to 4 walls, floors and roofs and 20 to 40 % infill. The original structure is black
and the walls and dome white. Pegs are good for using up the ends of spools.

| File | Print | Notes |
|---|---|---|
| A.13.6.Foundation | 9 | Foundation ring |
| AC.13.6.AdjustableFoundation | 3 | Foundation pieces with a threaded foot socket |
| AB.13.2.AdjustableFoot | 3 | Screw into the AC pieces |
| AG.13.6.RingGear | 1 | Fine layers; has a lip on one side |
| AE.13.7 FootRing | 1 | Cable ring in the centre |
| B.13.2.AzimuthDriveM6 | 1 | Use the M5 file instead if your worm wheel has a 5 mm bore |
| D.13.5.DomeBase | 10 | Platform segments |
| E.13.6.DomeBearingBase | 1 | Double platform segment for the azimuth drive |
| DaM4 / DaM5 | 4 / 1 | Nut holders for the platform |
| G.13.1.WallMount | 2 | Brackets that carry the tower |
| P.13.6.InnerWall or P.14.0.InnerWall | 4 | 13.6 has more mounting holes; 14.0 is lower |
| R.13.3.AltitudeHub | 2 | Fine layers |
| W.13.1.CameraCradle, WL.13.2.LensCradle | 1 each | Camera holder |
| Y.13.1.CableRing, L.13.4.AzimuthBrace, GA.13.1.Brace | 1 each | Tower braces |
| JB.13.7.AzimuthMotor | 1 | Looks like JA but is not the same |
| JA.13.7.AltitudeMotor, JC.13.1.TensionArm, T.13.8.AltitudeBracket | 1 each | Altitude gearbox |
| S.13.2.12TM1-6mm | 1 | Small herringbone gear; use the 5mm file for a 5 mm shaft |
| N.14.3.PiMount, NA.14.3.MicrocontrollerHolder | 1 each | Electronics plates |
| Wall.13.2 | 8 | Two wall layers of four |
| Dome.13.1.Segment | 8 | Dome |
| Dome.13.1.SideA1, SideA2, SideB1, SideB2 | 1 each | Dome doorway pieces |
| Dome.13.3.CapAL, CapAR | 1 each | Dome lid |
| 13.2.DoorA1, DoorA2, DoorB1, DoorB2 | 1 each | Decorative doors |
| 18mmPeg | 76 | 12 foundation, 44 platform, 20 dome |
| 38mmPeg | 94 | 48 foundation, 46 dome |
| 78mmPeg | 24 | Finned pegs for the walls |

### 4. Prepare the Tiny2350

1. Download CircuitPython **9.2 or newer** for the Pimoroni Tiny2350 from circuitpython.org (board page
   `pimoroni_tiny2350`). Version 9.2 is the first that supports the Tiny2350 fully.
2. Hold the BOOT button on the Tiny2350 while you plug it into the Pi with the USB cable. A drive appears; copy the
   `.uf2` file onto it. The board restarts as a drive called `CIRCUITPY`.
3. Copy `/home/pi/pilomar/circuitpython/tiny2350/code.py` onto `CIRCUITPY` and make sure the copy is executable
   (the manual notes this fixed install problems with CircuitPython 9.2). The LED shows pink for a moment and then
   flashes blue now and then: the program runs and is looking for the Pi.
4. Unplug the USB cable. From now on the Tiny2350 is powered and talks through the motor board. **Never** connect the
   USB cable while the board sits on the Pi: the two supplies would fight.
5. If you use a Tiny2040 instead: it needs CircuitPython 7.2 to 8.2 (not 9.x) and the `circuitpython/tiny2040/code.py`.

### 5. Build the motor board

Build it on the double-sided perfboard as a small hat: the 2 x 20 female header plugs onto the Pi GPIO pins, the
Tiny2350 and the two DRV8825 drivers sit in female header sockets. Try it on a breadboard with jumper wires first if
you like. Pi pin numbers are the physical pins of the 40-pin header.

| From | To | Note |
|---|---|---|
| Pi pin 2 (5 V) | BC548 collector | Supply for the Tiny2350 |
| Pi pin 7 (GPIO4) | 680 ohm resistor to BC548 base | Pi-lomar switches the Tiny2350 on and off (reset) |
| BC548 base | 10k resistor to BC548 emitter | Holds the switch off when GPIO4 is idle |
| BC548 emitter | Tiny2350 VIN (5V pin) | Plus a 47 uF capacitor from VIN to GND |
| Pi pin 6 (GND) | Tiny2350 GND, both DRV8825 GND (pin 9) | Common ground |
| Pi pin 8 (TXD) | Tiny2350 GP1 (RX) | Serial, 115200 baud |
| Pi pin 10 (RXD) | Tiny2350 GP0 (TX) | Serial |
| Tiny2350 3V3 | RST and SLP of both drivers | Keeps both drivers awake |
| Tiny2350 GP2 | EN of both drivers | Enable |
| Tiny2350 GP3 / GP4 / GP5 | M0 / M1 / M2 of both drivers | Step mode |
| Tiny2350 GP27 | DIR of both drivers | Shared direction line |
| Tiny2350 GP29 | STEP of the azimuth driver | |
| Tiny2350 GP28 | STEP of the altitude driver | |
| Tiny2350 GP6 / GP7 | FAULT of the azimuth / altitude driver | |
| 12 V terminal + | VMOT of both drivers | 47 uF capacitor from VMOT to GND at each driver |
| 12 V terminal - | GND (pin 15) of both drivers | |
| Driver B2, B1, A1, A2 | 4-pin socket for that motor | One socket per motor |

Leave GPIO17, GPIO22 and GPIO27 of the Pi unconnected: Pi-lomar reads them to detect this board type (Tiny + DRV8825).
Put the electrolytic capacitors the right way round (stripe to GND) and check the DRV8825 orientation against its pin
labels before you plug it in: a reversed driver is destroyed at power-up.

The 12 V adapter plugs into the barrel jack adapter; two wires go from its screw terminals to the board terminal. Never
connect or disconnect a motor while 12 V is on.

### 6. Set the motor current and test

1. Plug the board onto the Pi (Pi off), connect the 12 V adapter and then the Pi supply.
2. Set the current limit of each DRV8825 to about **0.7 A**: measure the voltage between the small potentiometer and GND
   with the multimeter and turn it to about **0.35 V** (for these drivers the current limit is twice that voltage).
   The motors are rated 1.7 to 2 A; 0.7 A is the original setting and you can raise it later if a motor misses steps.
3. Connect the motors to their sockets. Run `cd /home/pi/pilomar/src` and `./pilomar`. The first run asks for your
   home location: pick a listed place, or quit, edit `/home/pi/pilomar/data/pilomar_params.json` with `nano` and set
   `HomeLat` and `HomeLon` as text with a compass letter, for example `"52.4224 N"` and `"0.4532 W"`, then start
   `./pilomar` again. You can change it later in the Miscellaneous Tools menu (Change Home Location).
4. The first start downloads catalogues from the internet. If the Hipparcos star catalogue download fails (the
   astronomy data centre in Strasbourg was offline in late 2026), download
   `https://web.archive.org/web/20250627160000if_/https://cdsarc.cds.unistra.fr/ftp/cats/I/239/hip_main.dat`,
   compress it with `gzip hip_main.dat` and put `hip_main.dat.gz` in `/home/pi/pilomar/data/`. Pi-lomar looks there
   first.
5. Pick a target that is above the horizon (a planet is fine in daylight). In the Motor Tools menu choose Tune Azimuth
   and enter 1000. The Tiny2350 LED flashes green while the azimuth motor turns. Enter x to go back. Do the
   same with Tune Altitude. If a motor only buzzes, swap the two wires of one coil in its socket. A message that the
   motor controller restarted is normal.

### 7. Build the foundation

1. Cut a 110 mm length of 6 mm rod (the azimuth drive shaft) and file a small flat along one end. Push it into the
   drive wheel B (its bore has a matching flat). Fix the 6 mm flange coupling to the wheel with the small self-tapping
   screws, or glue the shaft in with strong glue.
2. Put four 38 mm pegs and one 18 mm peg into each of the 12 foundation pieces (nine A, three AC). Space the three AC
   pieces evenly with three A pieces between each. Join them into two half rings, then into one ring.
3. Press the ring gear AG into the centre with its small lip **down**. It is a tight fit that locks the ring together;
   sand the inside lightly if it will not seat, and tap it flat with a soft mallet.
4. Rest the drive wheel in place against the ring gear, then fit the foot ring AE and screw it to the foundation from
   below with short M5 screws (a hex key reaches through the holes).
5. Make six support bearings: push a 22 mm piece of 5 mm rod through a 635 bearing. Drop them into the six evenly
   spaced pockets around the foundation; they need no fixing.
6. Pull the plastic feet off the Lazy Susan bearing. Lay it in the groove on the foundation and bolt its outer ring down
   with four M4 x 25 countersunk screws from the top and M4 nylock nuts below. The heads must sit below the bearing
   face. A helper is useful when you turn it over.
7. Screw in the three adjustable feet AB.

### 8. Build the platform

1. Make three quarter sections of three D pieces each: four 18 mm pegs per D piece and a DaM4 nut holder with an M4 nut
   in the right-hand piece of each quarter.
2. The fourth quarter is one D piece plus the double E piece. Put an M5 nut into the DaM5 holder and press it into the
   slot in the front of E, so the nut lines up with the hole. Fit the two G wall mounts to the E piece. Put one more
   DaM4 with its M4 nut into this quarter as well.
3. Push the four quarters together. With a helper, lower the platform onto the Lazy Susan so the drive shaft passes
   through its hole, and bolt the platform to the inner ring with four M4 x 25 countersunk screws from below into the
   DaM4 nuts.
4. Press a 626 bearing into the recess round the drive shaft. Turning the shaft should now turn the platform.

### 9. Build the camera tower

1. Each tower wall is two P pieces with an R hub between them. Put three 635 bearings into the groove of the wall so the
   hub runs on them, close the wall with the second P piece and push an M5 x 25 screw through each bearing, with an M5
   nylock nut on the other side. Sand the groove first: the hub must turn smoothly without catching.
2. Add four more M5 screws through each wall (two at the top, two lower down). The two at the back get no nut yet.
3. Bolt the camera cradle W between the two hubs (two M5 screws and nuts per side). Check the cradle tilts firmly but
   without effort.
4. The side marked by the drive shaft is the back. Slide the tower onto the two G brackets of the platform, then fit the
   cable ring Y across the bottom of the walls (holes to the front, groove to the back) and bolt it through the walls,
   brackets and platform. If the cradle is too stiff, loosen the wall screws slightly; if it is loose, tighten them.
5. On the drive shaft fit a 6 mm collar down against the 626 bearing, then the worm wheel (grub screw on the flat of the
   shaft), a second collar above it, and the L brace with a 626 bearing over the top of the shaft. Leave the grub screws
   loose for now.

### 10. Build the azimuth gearbox

1. Fix a motor into the JB housing with four M3 x 10 screws.
2. Slide a worm onto the motor shaft with its grub screw on the D flat. Cut a short piece of 5 mm rod as a support
   axle, put it through a 635 bearing in the housing into the end of the worm and hold it with a 5 mm collar.
3. Fit the ring on the bottom of JB into the receiving hole in the platform. Turn the housing until the worm meshes
   with the worm wheel, adjust the wheel height and the collars, then tighten all grub screws.
4. Fix the housing with an M5 screw through its slot into the captive nut in the platform. Turning the housing a little
   changes how firmly the worm presses on the wheel: firm, but not stiff. Bolt the brace GA along the top.

### 11. Build the altitude gearbox

1. Cut an 80 mm length of 6 mm rod and push the small herringbone gear S onto one end. Check its direction against the
   teeth inside the R hub before you fix it: turned the wrong way round it will not mesh.
2. Press two 626 bearings (635 if you use a 5 mm shaft) into the recesses of the T bracket, slide the shaft through and add a
   collar, the worm wheel and a second collar. Leave them loose.
3. Fit the second motor and worm into the JA housing as in section 10. Clip JA and the T bracket together and add the
   tension arm JC if needed.
4. Push the T bracket into the round hole in the tower wall so the herringbone gear meshes with the hub; the cradle
   locks in place when it engages. Set the worm wheel and collars, tighten the grub screws, and bolt the gearbox through
   its top and bottom slots.

### 12. Fit the electronics

1. Mount the camera with the lens on the cradle with four M2.5 nylon screws.
2. Screw the Pi to the N plate (line up its power socket with the PWR mark) and the motor board to the NA plate or your
   own plate, and bolt them to the tower using its spare M5 holes.
3. Plug in the camera cable and the motor leads. Route the 12 V lead and the Pi USB-C lead up through the centre of the
   foundation so they do not twist, and tie them to the tower above the opening, clear of all gear teeth.
4. Start Pi-lomar and use Home Motor and the Tune options in Motor Tools so the camera points level at the horizon.

### 13. Build the dome

1. Join four Wall pieces into a ring with 38 mm pegs; make a second ring. Push a finned 78 mm peg into every second hole
   round the edge of the platform and slide the rings down over them, the second ring with its joints offset.
2. Join the eight dome segments and the four doorway side pieces with pegs (two 38 mm below, one 18 mm above) and glue
   the seams. Let the glue dry with the dome sitting on the walls so it stays round. Do not glue the dome to the walls.
3. Peg the two cap halves together and set the cap on top without glue, so you can lift it off later.
4. Glue the lower door halves to the dome with three small pegs each and the upper halves to the cap, with a peg at the
   top and two 38 mm pegs at the bottom. Keep glue off those two big pegs so the cap still comes off.

### 14. First observation

1. Put the observatory on a flat surface outside in dry weather, level it with the feet, and turn the body so the
   camera looks due **south** and horizontal. This is the home position. The software was written and used in the
   northern hemisphere; the original designer says southern use may need software changes.
2. From your computer connect with SSH (a UTF-8 terminal) or VNC, run `cd /home/pi/pilomar/src` and `./pilomar`.
3. Choose a target, for example Messier objects, target M42. Choose Begin observation. The telescope moves to the
   target, tracks it and takes a series of exposures (JPG and raw DNG). Press x to stop early.
4. Copy the observation folder to your computer and stack the DNG images with a free stacking program such as
   DeepSkyStacker.

### Troubleshooting

- **The software says the microcontroller is missing:** check TX to RX and RX to TX, that the serial port is enabled and
  the serial console disabled, and that the Tiny2350 LED flashes blue. The Pi-lomar menu can list and try serial ports.
- **No light on the Tiny2350:** reinstall CircuitPython and `code.py` with the board off the motor board.
- **A motor buzzes but does not turn:** one coil is swapped; check the motor's coil pairs with the multimeter.
- **A motor misses steps or the mount sticks:** adjust the worm meshing (sections 10 and 11) before raising the current.
- **Condensation:** at night things get wet; the dome helps but bring the observatory in after use.
- The full manual (125 pages) and wiring guide are in `source/upstream/github/docs` of this repository.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-pi-lomar-miniature-observatory/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=pi-lomar-miniature-observatory)
- [Bill of Material (PDF)](docs/Pi-lomar%203D%20Printed%20Miniature%20Observatory%20with%20Raspberry%20Pi%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Pi-lomar%203D%20Printed%20Miniature%20Observatory%20with%20Raspberry%20Pi%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 43 print files (STL) this build uses or offers as alternatives: foundation ring and adjustable feet, ring gear, platform segments, camera tower walls and altitude hubs, camera and lens cradles, azimuth and altitude motor housings and drive wheels (5 mm and 6 mm bore versions), braces, Pi and controller mounts, observatory walls, dome segments, cap and doors, and the pegs, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2023-11-13`): the STL files, the 3D printing guide and the circuit schematic in `files/`, and the author's step photos in `images/`; and in `github/` the Pi-lomar software repository (GPL-3.0, pinned commit df60a73d, unchanged) with the manual in `docs/` and the Gerber files in `gerber/`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: MattHh, Pi-lomar - 3D Printed Working Miniature Observatory Using Raspberry Pi - https://www.instructables.com/Pi-lomar-3D-Printed-Working-Miniature-Observatory-/ (Instructable `Instructable, published 2023-11-13`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, PDFs and photos were published by MattHh under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms. Exception: the Pi-lomar software repository in `source/upstream/github/` (the Raspberry Pi software, the CircuitPython motor controller code, the manual and wiring guide, and the circuit board Gerber files) is licensed under the GNU General Public License v3.0 (GPL-3.0) by its author; its `LICENSE` file is kept next to it. The Asap fonts in it are under the SIL Open Font Licence 1.1 (`source/upstream/github/fonts/Asap/OFL.txt`).

Changes in this repository: install steps for the current upstream software on Raspberry Pi OS 64-bit (Bookworm) with the Pimoroni Tiny2350 (the Tiny2040 still works); the mechanical assembly written out step by step; a plug-in 12 V adapter for the motors; a Bill of Material with US-available parts and every screw size and bearing on its own row; and a rewritten build guide. Print files unchanged.
