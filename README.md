# gbs-control

## About this fork
The GBS-Control project from @ramapcsx2 is great but had some issues and long time no updates. So I created this fork with the following changes:
- Updated and cleaned up platformio.ini to have a working build including OTA for development
- Dependency modernization: Replaced the copied dependencies with proper libraries, updated all dependencies and fixed breaking change compiler issues
- Migrated SPIFFS (deprecated) to LittleFS (unfortunately you have to completely erase your ESP8266 upfront and reupload the firmware)
- Web UI cleaned up and synced with static changes from webui.html
- Fixed problems with persisting WiFi networks before reboot
- Added configurable mDNS hostname setting to allow multiple GBS-Control devices on the same network
- Stabilized video output in general and specifically for csync RGB sources (Schneider/Amstrad CPC 464 and 6128 now work great)
- Enabled video output for ATARI 1040ST high-res monochrome mode (71.5Hz)
- Added a version number (displayed in system settings) for automated CI builds
- Added firmware update via file from web UI
- Fixed preset saving (sometimes data was corrupted)
- Cleanup of project files

## Connecting a CGA source (IBM PC CGA, RGBI)
CGA outputs digital TTL RGBI at 15.7 kHz with separate, active-high H and V sync on a DE-9 connector. You need a small adapter for two reasons:
- The GBS needs analog RGB, so the RGBI signals must be converted.
- The TV5725 cannot lock onto a 15 kHz source with separate H/V sync on the VGA HSync/VSync inputs. In normal mode it loses HSync. In sync-on-green/csync mode it ignores VSync, so the picture rolls. The two syncs must be combined into active-low composite sync (csync). The GBS then handles CGA through the same csync path as the Amstrad CPC.

### Colour: RGBI to analog RGB
The 75 Ω input termination of the GBS forms the voltage divider.

```
CGA pin 3 (R) ── 330 Ω ──●── VGA pin 1 (R)
CGA pin 4 (G) ── 330 Ω ──●── VGA pin 2 (G)
CGA pin 5 (B) ── 330 Ω ──●── VGA pin 3 (B)

CGA pin 6 (I) ── 330 Ω ──┬── 1N4148 ►|── to R (●)
                         ├── 1N4148 ►|── to G (●)
                         └── 1N4148 ►|── to B (●)

CGA pin 1, 2 (GND) ────────── VGA pins 5–8, 10 (GND)
```
The diode anodes face the intensity side. The diodes stop the colour signals from feeding back into each other through the shared intensity line. Dark yellow shows as dark yellow, not brown, because CGA monitors make brown with extra circuitry.

### Sync: 74LS02 as csync combiner (XNOR)
The four NOR gates of a 74LS02 are wired as an XNOR. The XNOR turns the two active-high syncs into active-low csync. A 74HC02 works the same way and has the same pinout.

```
CGA pin 8 (HSync) ── 74LS02 pins 2 + 5
CGA pin 9 (VSync) ── 74LS02 pins 3 + 8

74LS02 pin 1  ── pins 6 + 9
74LS02 pin 4  ── pin 11
74LS02 pin 10 ── pin 12
74LS02 pin 13 (CSync) ── 75 Ω ── VGA pin 13 (HSync)

74LS02 pin 14 ── +5 V (taken from the GBS board)
74LS02 pin 7  ── GND (common with CGA and GBS ground)
100 nF between pin 14 and pin 7
VGA pin 14 (VSync): leave unconnected
```
- **How it works:**
  - Gate 1 (pins 1–3) computes `NOR(H, V)`.
  - Gates 2 and 3 (pins 4–6 and 8–10) compute `NOR(H, gate 1)` and `NOR(V, gate 1)`.
  - Gate 4 (pins 11–13) combines them into `XNOR(H, V)`.
  - The result goes low on every HSync pulse. During VSync the sync is inverted, which is the usual XOR-style csync.
- **Why not diodes:** a passive diode OR gives active-high csync, but the firmware expects csync to be active low.
- **Checking the combiner:** feed it CGA sync and measure pin 13. A multimeter should read about 4.2–4.7 V DC on average with an HC part (lower with an LS part, whose high level is only about 3.5 V), or about 15.7 kHz if it has a frequency range.

## Original README.md

Documentation: https://ramapcsx2.github.io/gbs-control/

Gbscontrol is an alternative firmware for Tvia Trueview5725 based upscalers / video converter boards.  
Its growing list of features includes:   
- very low lag
- sharp and defined upscaling, comparing well to other -expensive- units
- no synchronization loss switching 240p/480i (output runs independent from input, sync to display never drops)
- on demand motion adaptive deinterlacer that engages automatically and only when needed
- works with almost anything: 8 bit consoles, 16/32 bit consoles, 2000s consoles, home computers, etc
- little compromise, eventhough the hardware is very affordable (less than $30 typically)
- lots of useful features and image enhancements
- optional control interface via web browser, utilizing the ESP8266 WiFi capabilities
- good color reproduction with auto gain and auto offset for the tripple 8 bit @ 160MHz ADC
- optional bypass capability to, for example, transcode Component to RGB/HV in high quality
 
Supported standards are NTSC / PAL, the EDTV and HD formats, as well as VGA from 192p to 1600x1200 (earliest DOS, home computers, PC).
Sources can be connected via RGB/HV (VGA), RGBS (game consoles, SCART) or Component Video (YUV).
Various variations are supported, such as the PlayStation 2's VGA modes that run over Component cables.

Gbscontrol is a continuation of previous work by dooklink, mybook4, Ian Stedman and others.  

Bob from RetroRGB did an overview video on the project. This is a highly recommended watch!   
https://www.youtube.com/watch?v=fmfR0XI5czI

Development threads:  
https://shmups.system11.org/viewtopic.php?f=6&t=52172   
https://circuit-board.de/forum/index.php/Thread/15601-GBS-8220-Custom-Firmware-in-Arbeit/   
