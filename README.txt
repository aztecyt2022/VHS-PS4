VSH PS4 V2.9.5 - PS3-style VSH menu for the PS4 home screen
===========================================================

Needs: GoldHEN (tested on fw 9.00 and 14.02).

INSTALL
  1. Copy VSH_PS4_V2.9.5.bin to /data/payloads/ on the PS4 (FTP or USB).
  2. Start it: GoldHEN -> Payloads -> VSH_PS4_V2.9.5.bin
     To start it at every boot, add VSH_PS4_V2.9.5.bin to GoldHEN Autorun.
  3. Wait for "VSH PS4 ... ready - press L3+R3" (a few seconds;
     about 25 seconds right after boot), then press L3 + R3.

  VSH_PS4_V2.9.5.bin is the only file you need: it writes the menu module to
  /data/R3DVSH/ by itself and keeps it loaded, even after a ShellUI restart.
  It also carries PS4 A.U.B 1.36 and keeps /data/payloads/PS4AUB.bin up to
  date, so their
  start / stop options in the menu work without separate installs.

CONTROLS
  L3 + R3   open / close        Up / Down  move
  X         select              O          back
  In Games / Homebrew:  [] favorite   /\ game info
  In Menu settings:     Left / Right change a value
  (The open button can be changed in Menu settings.)

MENU
  Quick payloads    your own list, see quick.ini below
  VSH Control       Update blocking: PS4 A.U.B, game / firmware updates
                    Fan settings: fan start temperature, apply at startup
                    Web panel: on / off
                    Dump kernel: save the kernel to /data (needs ps4debug)
  Games, Homebrew   launch installed titles; favorites first, then the
                    5 most recently played, then A-Z
  GoldHEN           Plugins (load at game start) and Cheats (auto-apply)
  System shortcuts  Settings, Notifications, Downloads, Storage, ...
  Tools             Recent payloads (send again), Storage by game,
                    Back up / Restore saves (USB, FAT32/exFAT),
                    Log viewer, Restart ShellUI
  Load payload      any .bin / .elf in /data/payloads
  System info       firmware, temperatures, storage, IP, uptime, user
  Menu settings     colors/theme, position, size, open button, clock,
                    CPU temperature warning
  Power settings    rest mode, restart, power off (with confirm)
  Close running game

  The menu closes by itself while a game is running.

SAVE BACKUPS
  Saves go to USB:/R3DVSH/saves/<user>/<TITLEID>/. They are encrypted for
  this console and user, so restore them on the same console and user.
  Before a restore, the current save is copied to /data/R3DVSH/save_safety/.

QUICK PAYLOADS
  Put quick.ini in /data/R3DVSH/, one payload per line:
      FTP server=/data/payloads/ftp.bin
  (quick.ini.example in this folder.) Payloads must suit your firmware.

FILES ON THE PS4
  /data/payloads/VSH_PS4_V2.9.5.bin      the payload you start
  /data/R3DVSH/                  menu module, logs, quick.ini
  Create /data/R3DVSH/stop to stop the loader (the menu goes away
  after the next restart).

WEB PANEL (V2.6B1)
  VSH Control -> Web panel switches it on/off (saved as web=1 in settings.ini,
  off by default). When on, open http://<console ip>:8080 in a browser on the
  same network. The menu row shows the address.
  Status: services, update blocking toggles, close game, FTP link (GoldHEN 2121)
  Files: browse anything, download; upload / new folder / delete under /data
         and USB drives only
  Games: list installed games and launch them
  Payloads: send anything in /data/payloads, upload new ones
  Logs: A.U.B, loader and menu logs
  There is no password: only turn it on on a network you trust.


R3DCtl (retired)
  R3DCtl and its remote commands are gone. The web panel keeps the basics:
  launch / close games and "Send notification" to the TV. An old R3DCtl
  payload still running is stopped and its files are removed.

R3DLog (retired)
  R3DLog is gone from VSH PS4. A running copy is asked to stop and
  /data/payloads/R3DLog.bin is removed; logs it saved in /data/R3DLog stay.
  There is one build again (no separate public build).

UPDATING
  Only one copy of the menu ever goes into ShellUI. If you load a newer
  version while an older one is already running, the old one stays in use
  and you get a notification: restart the PS4 (or Tools > Restart ShellUI)
  to switch. Loading copies on top of each other is what crashed ShellUI.

FAN SETTINGS (VSH Control > Fan settings)
  Pick the temperature the fan starts at: 15, 25, 30, 40, 45, 50 or 60 C
  (60 is what the ps4-fan-threshold payload uses by default). Lower = the
  fan spins up sooner and the console runs cooler but louder. The setting
  lasts until the PS4 restarts; turn on "Apply at startup" to set it again
  every time VSH PS4 starts. The fan payload is built into VSH PS4.

loader.bin (all in one)
  loader.bin is the same file as VSH_PS4_V<ver>.bin under a fixed name, for
  manual loading (payload sender, USB, GoldHEN autoload): it always holds
  the newest build. It contains the loader, the VSH PS4 menu, the web
  panel, PS4 A.U.B and the fan control - nothing else to copy.


