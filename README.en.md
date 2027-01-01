# Mika-Lox Display 10

🇩🇪 [Deutsche Fassung](README.md) · 🇬🇧 English

**The 10.1" wall display for Loxone.** Firmware for the Elecrow CrowPanel Advanced 10.1" (ESP32-P4), board V1.2 or V1.3: works like the Loxone app, connected directly to your Miniserver. 10-day free trial.

<p align="center">
  <a href="https://michi202020.github.io/Mika-Lox-Display-10/en/">
    <img src="docs/img/en/uebersicht.jpg" alt="Mika-Lox Display 10: the display with Zigbee module and PoE adapter to plug in; microphone, speakers and Wi-Fi built in" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://michi202020.github.io/Mika-Lox-Display-10/en/"><b>🌐 Website with all features and pictures</b></a>
  &nbsp;·&nbsp;
  <a href="https://michi202020.github.io/Mika-Lox-Display-10/en/#installieren"><b>⚡ Install straight from your browser</b></a>
</p>

The screenshots in this guide show the English interface; the display also runs in German (you pick the language in the first setup step). Menu names below are given as they appear in English on the display.

---

## Contents

1. [What the display can do](#what-the-display-can-do)
2. [What you need](#what-you-need)
3. [Installing the firmware](#installing-the-firmware)
4. [Setup on the display](#setup-on-the-display)
5. [Using the display](#using-the-display)
6. [UniFi cameras](#unifi-cameras)
7. [Zigbee (with the add-on module)](#zigbee-with-the-add-on-module)
8. [Floor plan](#floor-plan)
9. [License and 10-day trial](#license-and-10-day-trial)
10. [Updates](#updates)
11. [Crash report](#crash-report)
12. [Troubleshooting](#troubleshooting)
13. [Private project](#private-project)

---

## What the display can do

- **Works like the Loxone app:** favorites, rooms, categories and menu in the bar on the left. Tiles with the same status texts as the Loxone web interface, live values in real time.
- **Lighting:** Lighting Controller with moods, lighting circuits, dimmers and color picker, edit moods, Central Lighting Controller.
- **Room climate:** Intelligent Room Controller with schedule and switching times as a weekly calendar, old room controller, air conditioner, climate controller.
- **Shading and access:** blinds, roller shutters, venetian blinds, gate, alarm system, tracker.
- **Energy:** Energy Flow Monitor, Energy Manager, wallbox, meters and statistics.
- **Music:** audio zones with favorites, playlists, radio, Spotify, library, inputs, groups and announcements.
- **Intercom with two-way talk:** Loxone Intercom (Gen. 2) with live image, chime on the display and talking through the built-in microphone and speaker.
- **Cameras:** cameras of a UniFi Protect system, plus the picture of your Loxone Intercom as a tile and in the floor plan.
- **Floor plan:** your own picture per floor with the Loxone blocks on it, editor as a web page inside the display.
- **Zigbee:** with the ESP32-H2 radio module, the display becomes a Zigbee hub and connects Zigbee devices to Loxone.
- **Network via Wi-Fi or cable:** with a PoE adapter on USB, network and power come over one cable.
- **Microphone and speakers built in:** for two-way talk with the Loxone Intercom, the chime and the sound of the UniFi cameras.
- **Updates over the network**, **English and German**, license with a **10-day trial**.

| | | |
|---|---|---|
| ![Rooms](docs/img/en/raeume.png) | ![Lighting](docs/img/en/licht.png) | ![Room climate](docs/img/en/raumklima.png) |
| ![Energy flow](docs/img/en/energiefluss.png) | ![Music](docs/img/en/musik.png) | ![Floor plan](docs/img/en/grundriss-eg.jpg) |
| ![UniFi cameras](docs/img/en/unifi-4-uebersicht.jpg) | ![Zigbee network](docs/img/en/zigbee-karte.png) | ![Heating diagram](docs/img/en/grundriss-vorf-heizung.jpg) |

All pictures come from the firmware itself, with a made-up model house. More pictures on the [website](https://michi202020.github.io/Mika-Lox-Display-10/en/#galerie).

---

## What you need

- **Elecrow CrowPanel Advanced 10.1" ESP32-P4** (1024 × 600, touch). Available from [Elecrow](https://www.elecrow.com/crowpanel-advanced-10-1inch-esp32-p4-hmi-ai-display-1024x600-ips-touch-screen-wifi-6.html). **Board V1.2 or V1.3**, both have the same layout; the version is printed on the board. Other displays and a later V2 board are not supported.
- A **USB data cable** (a charge-only cable does not work).
- A **PC or Mac with Google Chrome or Microsoft Edge**. Safari does not work.
- A **Loxone Miniserver** on the same network. Tip: create a separate user for the display in Loxone Config, for example "Display". **Important:** give this user the **FTP** right under user rights in Loxone Config. The display uses it to load the icons from the Miniserver. Without the FTP right, the icons are missing.
- For operation, a **5 V, 2 A power supply** (the display needs up to 10 W), or power over PoE (see below).
- Only for Zigbee: the Elecrow **Wireless Module (ESP32-H2)**, available from [Elecrow](https://www.elecrow.com/wireless-module-for-crowpanel-advanced-series.html). Select the ESP32-H2 version there, or add the module as an accessory when ordering the display.
- Only for a network cable: a **USB-C to RJ45 PoE adapter** and a switch with PoE.

### Network cable with PoE

Instead of Wi-Fi, the display can also connect by network cable. For this, a PoE adapter (USB-C to RJ45) goes into the **"USB 2.0"** socket on the back of the display. Only this tested adapter is supported: **InLine® USB-C to RJ45 PoE adapter with surge protection**, item number **33380J** (EAN 4043718341030, 10 W, 10/100 Mbit, PoE per 802.3af, manufacturer INTOS Electronic AG). [View at the manufacturer](https://www.inline-info.com/InLine-USB-C-zu-RJ45-PoE-Adapter-mit-UEberspannungsschutz) · [Search on Google](https://www.google.com/search?q=InLine+33380J). Other adapters are not supported. It draws power from the network cable (from a PoE switch or PoE injector) and powers the display too, so no power supply is needed.

- Just plug it in, even while the display is running. No restart, no settings: the router assigns the address, shown under **Menu › Network**.
- With the cable, Wi-Fi is always off. If you unplug the cable, the display returns to the saved Wi-Fi by itself after a few seconds.
- Updates, license, crash report, floor plan editor and setup also work with the cable only.
- In setup, step 2 then shows "Connected by cable" with the IP address. Wi-Fi is not needed, just tap **Next**.
- Set static IP addresses for cable and Wi-Fi under **Menu › Network › IP settings**, or right in setup with the **IP settings** button.

| | |
|---|---|
| ![Setup by cable](docs/img/en/setup-2-wlan.png) | ![IP settings](docs/img/en/ip-einstellungen.png) |

> **Important:** the "USB 2.0" socket does not supply power itself. A simple USB network adapter without PoE therefore does not work there. For the first installation the USB cable also goes into "USB 2.0"; the "UART0" socket stays empty.
>
> **Power is tight:** PoE per 802.3af delivers up to 10 W through the adapter, and the display needs 8 to 10 W at full brightness.

### 3D-printed housing

![Wall frame for the display](docs/img/en/gehaeuse-explosion.jpg)

There is a matching black wall frame with room for the PoE adapter, the Zigbee module and two speakers. The microphone has a hole to the front, and the on/off switch can be operated from the left side. The animation, pictures and installation guide are on the [website](https://michi202020.github.io/Mika-Lox-Display-10/en/#gehaeuse). The print files (STL) are coming soon.

> **Important:** a USB-C angle plug (plug to socket), **angled sideways**, is required between the display and the PoE adapter. With a straight plug it does not fit in the housing. [Example at BerryBase](https://www.berrybase.de/usb-c-900-winkeladapter-40-gbps-bidirektionale-datenuebertragung-vertikal-links-rechts) (version "vertical, left/right", item no. 14-05036): right type, not tested, no more than 13 mm wide at the side.

![Angle plug in the housing](docs/img/gehaeuse-winkel.jpg)

---

## Installing the firmware

You do this right in the browser on the [installer page](https://michi202020.github.io/Mika-Lox-Display-10/en/#installieren). Which file goes to which address is already set there.

### 1. Connect the display

1. Plug the USB data cable into the display's **"USB 2.0"** socket, not into "UART0", and connect it to your PC or Mac.
2. Switch on the **POWER** switch on the display.
3. Hold down the **BOOT** button, press **RST** (reset) very briefly while holding it, and release BOOT **only after that**. This is always required for the first installation.
4. Close other programs that are using the port (for example Arduino IDE or a serial monitor).

![Sockets and buttons on the back](docs/img/aufspielen-anschluesse.jpg)

1 = "USB 2.0" socket (the cable goes in here) · 2 = BOOT button · 3 = RST button · 4 = "UART0" socket (stays empty)

### 2. Install

1. Open the [installer page](https://michi202020.github.io/Mika-Lox-Display-10/en/#installieren) in Chrome or Edge. On a Mac, do not use Safari; it does not work.
2. Click **Install**.
3. Select the display's entry in the window. On a Mac it is called **"ESP32-P4"**, on Windows it is followed by the COM number, for example **"ESP32-P4 (COM8)"**. If the entry is missing, press BOOT and RST again as described above. If you see several entries: unplug the display briefly, plug it back in, press BOOT and RST as described above and take the entry that newly appears.
4. Click **Connect**. The installer then asks whether to erase the device: tick **"Erase device"** and confirm the installation.
5. Wait until it is finished (about 2 to 3 minutes). Do not unplug the cable or close the browser during this time.
6. The display then restarts and shows the language selection. If not: press **RST** briefly once, or disconnect the power for a moment.

> **Important:** installing over USB is meant for the first installation. It erases Wi-Fi and IP settings, the Miniserver login and any license already entered. Install new versions later on the display under **Menu › Updates**, where everything is kept.

### Alternative: install by hand

If you prefer your own tool (for example esptool or Espressif's Flash Download Tool): write the file `Mika-Lox-Display-10-komplett.bin` from the [Releases](https://github.com/Michi202020/Mika-Lox-Display-10/releases) to address **`0x0`**, chip **ESP32-P4**. Here too, plug the cable into "USB 2.0" and press BOOT and RST first as described above.

```
esptool --chip esp32p4 write-flash 0x0 Mika-Lox-Display-10-komplett.bin
```

The file `Mika-Lox-Display-10.bin` is only for updates over the network (Wi-Fi or cable), not for installing over USB.

---

## Setup on the display

After the first start, a wizard guides you through setup in 9 steps.

| Step | What happens |
|---|---|
| 1. Language | English is the default. A tap on "Deutsch" switches to German right away. |
| 2. Wi-Fi | Choose a network and enter the password. The display must be on the same network as the Miniserver. If a network cable (PoE adapter) is plugged in, it shows "Connected by cable"; just tap **Next**. |
| 3. Miniserver | The display searches for the Miniserver on the network by itself. If it is not found: "Enter manually". |
| 4. Log in | Log in with the Loxone user and give the display a name (for example "Living room"). |
| 5. Time | The time comes from the Miniserver; no internet is needed. |
| 6. License | **Try for 10 days** starts the trial. If you already have a license, you can activate it here right away. |
| 7. Structure file | Rooms, categories and blocks are loaded from the Miniserver. |
| 8. Icons | The icons come as a ZIP file from the Miniserver (FTP). Enter the password once more for this. |
| 9. Done | Summary, then "Let's go". |

| | |
|---|---|
| ![Language](docs/img/setup-1-sprache-en.png) | ![Wi-Fi](docs/img/en/setup-2-wlan.png) |
| ![Miniserver](docs/img/en/setup-3-miniserver.png) | ![Done](docs/img/en/setup-9-fertig.png) |

**Finding it on the network:** in the router, the display is called "MiKaLoxDisplay10-" plus its Wi-Fi MAC address (12 characters, e.g. `MiKaLoxDisplay10-a1b2c3d4e5f6`). This also lets you tell several displays apart. On the display, the name is under **Menu › Network › Network name**, together with the IP address.

You can go through the whole setup again later under **Menu › Open setup**. If you change your project in Loxone Config, the display reloads the structure by itself the next time it connects.

---

## Using the display

- **Bar on the left:** favorites, rooms, categories and floor plan at the top, the menu at the very bottom.
- **Tapping a tile** opens the block's detail page. Switches, push buttons and roller shutters can be operated right on the tile.
- **Holding a tile for 5 seconds** opens a small menu: add to the main favorites, add to the room or category favorites, or **adjust the order**. When sorting, each row shows its position and arrows on the right to move it, **OK** applies. Moods and lighting circuits offer the main favorites entry. All of this applies to this display only. Without your own favorites, the display shows the favorites from Loxone.
- **Menu:** in three sections.
  - *Functions:* UniFi cameras, Intercom (ringtone and volumes, if there is an Intercom), Zigbee, floor plan editor.
  - *Display:* start page (Loxone style or floor plan), language, brightness, screensaver.
  - *System:* network (cable and Wi-Fi, IP settings), Miniserver, license, updates, about this device, crash report, open setup and restart.
- **Screensaver** (Menu › Display): after 1 to 60 minutes without touch, the display shows a large clock with the date, dims, or turns the screen off. The clock moves to a different spot every minute so no image burns in. Plus a **night time** per weekday (for example Friday 23:00 to 08:00 = Friday night to Saturday morning): the screensaver then starts after just 30 seconds. A separate slider sets the brightness of the clock and the dimmed screen, down to almost dark, just right for a bedroom. **Screen off when nobody is home:** pick an on/off value from Loxone, for example a presence detector, the alarm system or your own virtual input "someone is home". When everyone is away, the screen turns off at once, also during the day, and when someone comes home it turns on again by itself. The first tap only wakes the display; it doesn't operate anything yet. When the Intercom rings, the display wakes up by itself.
- **No connection:** if there is neither Wi-Fi nor cable, "No network connection (Wi-Fi or cable)" appears at the top.

| | |
|---|---|
| ![Menu top](docs/img/en/unifi-1-menue.png) | ![Menu system](docs/img/en/menue.png) |
| ![Screensaver](docs/img/en/bildschirmschoner.png) | ![Night time per weekday](docs/img/en/bildschirmschoner-tage.png) |

### Some blocks in detail

- **Lighting Controller:** moods as cards, the active one is bright. Under "More", the lighting circuits with switches, dimmers (small sun −10 %, large sun +10 %) and color picker.
- **Intelligent Room Controller:** current temperature, target with − and + in 0.5° steps, timeline of the day. A tap on the timeline opens the switching times as a weekly calendar, where you create, change and delete entries.
- **Wallbox:** start or pause charging, choose the mode, settings per mode, last charging session and statistics.
- **Energy Manager:** loads with their state, change the order, minimum charge and charging power of the battery.
- **Meter:** power, day, week, month, year and lifetime, meter reading for any day.
- **Audio zone:** player with cover and volume, favorites, playlists, radio, Spotify, library, inputs, search, grouping and announcements.
- **Intercom (Gen. 2):** when it rings, the page opens by itself with the doorbell photo and the live image, and the display plays a chime (10 ringtones, volumes in the menu). With **Talk** you speak to the person at the door through the built-in microphone and speaker, **Hang up** ends the call, **Microphone** mutes. Plus **Ignore**, ready-made **replies**, the Intercom's outputs (for example the outdoor light) and recent activity with pictures. To be honest: the live image only comes at about 2 frames per second. To avoid echo, the microphone is turned down while the person outside is speaking, so take turns talking.

  | | |
  |---|---|
  | ![Intercom: ringing](docs/img/en/intercom-klingel.jpg) | ![Intercom: call](docs/img/en/intercom-sprechen.jpg) |
- **Door controller camera:** outputs, bell times and settings. **Web page block:** shows the address; opening it isn't possible because the display has no browser.

---

## UniFi cameras

With a UniFi console running **UniFi Protect** on the same network, the display shows all cameras: overview with snapshots, live image with sound, and recordings.

| | | | |
|---|---|---|---|
| ![Menu](docs/img/en/unifi-1-menue.png) | ![Console](docs/img/en/unifi-2-konsole.png) | ![API key](docs/img/en/unifi-3-schluessel.png) | ![Overview](docs/img/en/unifi-4-uebersicht.jpg) |

**Setup**
Tap **Menu › UniFi cameras**. An assistant guides you through three steps:
1. **Choose the console:** the display searches for it by itself. If there is only one, it is already selected. If it isn't found, enter the address under "Enter address manually".
2. **Create an API key:** on your PC, open `https://<console address>/protect/integrations` in the browser (the display shows the link), click **Create New API Key**, enter a name (e.g. Display) and copy the key. It is shown only once.
3. **Enter the key:** easiest on the PC: open `http://<display IP>/unifi` (shown on the display), paste the key, click **Send to the display** and tap **Use key** on the display. Or type the key on the display.

**Picture quality, to be honest:** the display's processor cannot decode high-resolution video. The display therefore takes the camera's small video stream at **640 × 360 pixels** and up to about 20 frames per second; the picture may stutter briefly. Recordings also come in 640 × 360 (clips up to 2 minutes). That's plenty for a quick look at the door; for details, use the UniFi app. The camera must send H.264, so "Enhanced encoding" (H.265) must be off in Protect.

**Loxone Intercom as a camera:** on the **Cameras** page, tap **Add** and pick the Intercoms from your Loxone structure. They appear as their own tiles next to the UniFi cameras, and this works without UniFi as well. In the floor plan editor, **Camera picture** places an Intercom picture anywhere on the plan, size up to you. You set the frame rate (as fast as possible, every second, every 5 or every 30 seconds). Tapping opens the Intercom with door opener and two-way audio. The display always keeps enough processing time free, so operation and Zigbee stay smooth.

**Using it:** tap a camera to see the live image, with the volume below. **Recordings** shows the latest events with their type (person, package, vehicle, motion, animal, doorbell); tap to play.

**Unlock recordings once:** UniFi Protect only hands out recordings to a logged-in user. For this, create a user just for the display in the console under `https://<console address>/network/default/admins` with **Add New Person**: local access only, its own user name and password, "View Only" for Protect. Enter this user on the display under Recordings › **Enter account**.

| | |
|---|---|
| ![Live image](docs/img/en/unifi-live.jpg) | ![Recordings](docs/img/en/unifi-aufnahmen.jpg) |

---

## Zigbee (with the add-on module)

With the Elecrow **Wireless Module (ESP32-H2)** in the module slot, the display itself becomes a Zigbee hub. It recognizes about 4,770 devices from many manufacturers (device database of Zigbee2MQTT) and connects each value to a Loxone block.

| | | |
|---|---|---|
| ![Module found](docs/img/en/zigbee-1-modul.png) | ![Search for devices](docs/img/en/zigbee-2-suchen.png) | ![Device list](docs/img/en/zigbee.png) |
| ![Device](docs/img/en/zigbee-3-geraet.png) | ![Choose a block](docs/img/en/zigbee-4-baustein.png) | ![Connected](docs/img/en/zigbee-5-verbunden.png) |

![Zigbee network overview](docs/img/en/zigbee-karte.png)

**Once: set up the Zigbee module (from the browser)**

From the factory, the module runs Thread instead of Zigbee. It needs the `ot_rcp` radio firmware once (Espressif, ESP-IDF 5.5.6). Just like the display, this works right from the browser on the [website](https://michi202020.github.io/Mika-Lox-Display-10/en/#zigbee-modul).

> **Important:** the module is set up **on its own** at the PC, not in the display. Switch off the display and pull out the module before you plug the USB-C cable into the module. Never connect the module via USB while it is in the display.

1. Switch off the display (POWER off) and pull the radio module out of the module slot.
2. Plug a USB-C data cable into the USB-C port **on the module** and connect it to the PC.
3. On the website, under "Set up the Zigbee module", click **Set up module**, select "USB JTAG/serial debug unit" and confirm erasing. It's done after about a minute.
4. Unplug the cable, put the module into the slot of the switched-off display, switch the display on. **Menu › Zigbee** then shows "ESP32-H2 found" and "Network: Ready, channel 15".

This replaces the module's factory Thread firmware; the display doesn't need it. The Zigbee network and the paired devices are stored in the display, not in the module. The radio firmware is Espressif's unmodified `ot_rcp` example from ESP-IDF 5.5.6 (example code public domain or CC0, ESP-IDF under Apache-2.0). You can also do it by hand: `esptool --chip esp32h2 write-flash 0x0 Zigbee-Modul-ot_rcp.bin` (file under [docs/zigbee-modul](docs/zigbee-modul)).

**Pairing a device:** Menu › Zigbee › **Search for devices**, then put the device into pairing mode (usually hold the button for 5 to 10 seconds until the light blinks fast).

**Connecting to Loxone:** tap the device, tap a value, and pick the matching Loxone block under "Choose a block".

| Value on the device | Matching block in Loxone | Direction |
|---|---|---|
| Measurement (temperature, power …) | Virtual input analog or analog memory flag, with matching min/max | device → Loxone |
| Yes/no (door open, motion, water) | Virtual input digital or digital memory flag | device → Loxone |
| On/off (plug, switch) | Switch | both directions |
| Thermostat target temperature | Intelligent Room Controller | Loxone → device |
| Button of a remote | Push button, switch, digital memory flag or Lighting Controller | device → Loxone |
| Roller shutter position | Analog block 0 to 100 | both directions |
| Lamp color | Color picker | Loxone → device |

Good to know: values outside the min/max of the Loxone input are not sent (default 0 to 100; adjust for 230 V or below-zero temperatures). Battery devices usually sleep, so changes only arrive when they wake up. Connections and names are kept during updates.

To be honest: the display evaluates about 78 % of all values in the device database, including the common ones. Mainly lamp effects and special functions are missing. Settings defined by the Zigbee standard (for example "after power loss" on some plugs) are shown but not changed. Pure repeaters, Green Power switches and very old devices show no values or only raw values.

---

## Floor plan

The floor plan is a second view next to the Loxone interface: one picture per floor, with the Loxone blocks on it.

| | |
|---|---|
| ![Ground floor](docs/img/en/grundriss-eg.jpg) | ![Upper floor](docs/img/en/grundriss-og.jpg) |
| ![Heating demo](docs/img/en/grundriss-vorf-heizung.jpg) | ![Hot water demo](docs/img/en/grundriss-vorf-warmwasser.jpg) |
| ![Controls in the plan](docs/img/en/grundriss-details.jpg) | |

The plans above are examples of a made-up model house. Rooms light up when the light is on, and the flow moves along the pipes while the water flows.

**On the display**
- **Tapping** a symbol switches it directly (light, switch, push button). Blocks without a switch open their details.
- **Details** (top right) or **press and hold** opens the detail page as a window over the floor plan.
- Swipe left or right to change floors. Under **Menu › Display › Start page**, the floor plan can become the start page.

**Editor in the browser**
1. On a PC or tablet on the same network, open `http://<display IP>/plan`, or scan the QR code under **Menu › Floor plan editor** with your phone. The IP is also shown under **Menu › Network**.
2. Create a floor with **+ Floor** and upload a picture with **Change picture** (JPG, PNG, SVG or WebP; please save a PDF as an image first). **Fill** or **Show all**, choose the section with zoom, optionally **Dark (night)** or **Dimmed**.
3. Drag blocks from the left onto the plan. On the right, you set symbol, label, value, rules and what happens on tap.
4. **Save to display**. Only then does the display see the change.

![Floor plan editor](docs/img/en/grundriss-editor.jpg)

**Element types:** symbol, picture by value, room area (lights up when the light is on), pipe, text or value, bar (also with color gradient), flame.

- **Pipes:** the flow moves in drawing direction while the block is on (for example the pump). Flow as dots or dashes, speed 1 to 5 or by value (for example pump speed). "Reverse flow direction" turns it around.
- **Symbols:** over 30 for heating and technology (pump, mixing valve, valves, check valve, tank, boiler, heat pump, radiator, underfloor heating, solar and more), plus 388 standard symbols per ISO 10628-2, DIN 2429 and DIN 1946 (ventilation), searchable in English and German. Your own symbols as SVG. Rotate in 90° steps, mirror, line width.
- **Tanks:** fill with color by charge level or by the sensors at the top and bottom.
- **Paint bucket:** fills areas in a symbol, fixed, like the symbol (on/off) or as tank fill, optionally only visible when on.
- **Flame:** for the burner, color for gas, oil or wood, flickers, length optionally by burner output.
- **Rules:** color elements by value, change the picture, make them blink or hide them, for example "temperature below 18° blue". Plus "only visible if".
- **Drawing:** zoom with the mouse wheel, snapping to pipes and symbols with guide lines; a symbol placed on a pipe splits it there; label and value can be moved freely.
- **Simulation:** shows everything with made-up values without switching Loxone.
- **Demo page:** mark a floor as a demo page. All elements on it without a block then run on the display with fixed demo values, good for showing it off without a real system.
- **Download backup** downloads a file with the floor plan, pictures and your own symbols; **Load backup** restores it, also onto another display.

Limits: up to 10 floors, up to 96 elements per floor, up to 10 rules per element. Pictures and symbols share 5.8 MB of storage with the Loxone structure and the icons. How much stays free depends on your installation; on our test device with a real installation it is 2.6 MB. The editor shows the free space. Each floor picture is scaled down to 848 × 488 pixels and saved as JPG. A lot of animation costs computing time, but the display stays usable. The editor can be reached without login on your own network and can only change the floor plan.

**Demo in motion:** a heating system with gas boiler and mixing valve, and a hot water tank with circulation.

![Demo: heating and hot water in the floor plan](docs/img/en/grundriss-vorfuehrung.gif)

---

## License and 10-day trial

You can test the display **for 10 days with all features**. After that, a license is needed for further use: **€64 one-time per display, incl. VAT.** **Sales start soon**, you can already test it now. If the trial ends before sales start, operation stays locked until you can buy a license.

**Good to know:** you pay through Paddle.com, our sales partner. Paddle is the seller, sends you the invoice and pays the VAT. That is why your invoice and bank statement say "Paddle".

[Price and license](https://michi202020.github.io/Mika-Lox-Display-10/en/#lizenz) · [Terms](https://michi202020.github.io/Mika-Lox-Display-10/en/terms/) · [Refund policy](https://michi202020.github.io/Mika-Lox-Display-10/en/refund/) · [Privacy](https://michi202020.github.io/Mika-Lox-Display-10/en/privacy/) · [Legal notice](https://michi202020.github.io/Mika-Lox-Display-10/en/legal-notice/)

![License](docs/img/en/lizenz.png)

1. In setup (step 6), tap **Try for 10 days**. The remaining time is shown in the bar at the bottom. A tap on it opens the license page; it is also under **Menu › License**.
2. **Scan the QR code with your phone** (the phone must be on the same network as the display). The purchase page opens with the device number already filled in. You can pay with PayPal or card, for example.
3. The license arrives by **email**, automatically and usually within a few minutes. **Please also check your spam folder**; some providers sort the email there. Open the activation link in the email on your home Wi-Fi, done. Or open the license page, paste the text of the email and tap to activate. The whole email text may go in.
4. The display is then permanently activated. The license applies only to this one device and survives restarts and updates.

> **Please keep the license email.** If the display's memory is completely erased (for example by reinstalling over USB), simply paste the same license in again.

When the trial has ended, the display only shows "Activate display" with a QR code and "Change Wi-Fi". Operation, the Zigbee bridge to Loxone and the floor plan editor are then paused; your settings are kept. Erasing the memory does not start a new trial.

---

## Updates

![Updates](docs/img/en/updates.png)

1. The display checks for a new version by itself every few days. If there is one, a **blue dot** appears on the menu and at "Updates".
2. **Menu › Updates** shows the installed and the new version and what's new.
3. **Install** downloads the new version and restarts the display. This takes one to two minutes. Settings, license and floor plan are kept.
4. If there is nothing new, the button is called **Check now**.

Nothing is ever installed automatically. If something goes wrong (network gone, file damaged), the old version simply keeps running. If a new version doesn't start properly, the old one comes back by itself. Please don't disconnect the power in the first 30 seconds after the restart.

---

## Crash report

If the display ever crashes, it shows the **Crash report** page after the restart.

- **Send report** sends the report to the developer. An email address for questions is optional.
- **Later** closes the page; the report stays under **Menu › Crash report**.
- **Discard** deletes it.

The report contains technical data and the latest log messages. Passwords, keys and commands to the Miniserver are not included; network addresses and device names may appear. The report is sent unencrypted.

---

## Troubleshooting

**The installer doesn't find the display**
1. Only use Chrome or Edge on a PC or Mac, not Safari and not a phone.
2. Try another USB cable. Many cables can only charge.
3. Check that the cable is in the **"USB 2.0"** socket, not in "UART0".
4. Use another USB port on the PC and close other programs that use the port.
5. Hold **BOOT**, press **RST** briefly, release BOOT only after that. Then click **Install** again.

**The display goes black or keeps restarting while installing**
The USB port on the PC doesn't supply enough power. Connect a power supply (5 V, 2 A) as well.

**The Miniserver is not found**
Display and Miniserver must be on the same network. Otherwise use "Enter manually" and type in the Miniserver's IP address.

**The icons are missing**
Run step 8 again under **Menu › Open setup**. FTP must be reachable on the Miniserver for this (port 21, same login).

---

## Private project

Mika-Lox Display 10 is a privately developed project. It is not an official product of Loxone or Elecrow, is not affiliated with these companies and includes no official Loxone support. Loxone is a trademark of Loxone Electronics GmbH.

**© 2026 Michi202020 (Mika-Lox). All rights reserved.** The firmware, pictures and texts of this project may not be copied, modified or redistributed (except the camera photos from Unsplash, which belong to their photographers). The firmware may be installed on your own displays and used with a valid license.

From the same developer there is also the small display [Mika Lox Control](https://github.com/Michi202020/Mika-Lox-Control) for 4" displays.
