VSH PS4 V4.2  (loader 3.17)
===========================
- plugins.ini, reading: the menu could get stuck on "Reading plugins.ini - try
  again". The loader now reads the file for the menu. If that ever fails, the
  menu says why.
- plugins.ini, writing: all changes go through one place in the loader, for the
  menu and the web panel.
    - A new line copies the style of your file: plain path, or path=true.
    - A plugin goes under its game's [CUSAxxxxx]. [default] is never added.
    - Only that one line changes. Order, comments and spacing stay the same.
    - If the file cannot be read whole, nothing is written.
    - The file as it was before the last change: /data/R3DVSH/plugins.ini.bak
- Load > PRX files: shows which game each file is on for. X opens the list of
  games to switch it on or off for each one. Before, it only looked at
  [default], so plugins set per game showed as off.
- Web panel: new Klog tab, live PS4 klog with pause, clear, filter and save.
  Works while the web panel is on.
- Built-in Black Ops menus updated:
    - BO1 1.09: MP V0.88.4 / ZM V1.1.3 (closed Zombies ESP boxes, ammo refill
      for both guns of a pair)
    - BO2 1.11: MP V3.88 / ZM V2.0.8 (ammo refill for both guns of a pair)
Installed on the PS4 Pro 2026-12-29. Menu screens not tested by hand yet.

VSH PS4 V4.1.2  (loader 3.16)
=============================
- Firmware 14.05: PS4 A.U.B is off. On that firmware:
    - Update blocking, its three options and the A.U.B log are greyed out.
    - PS4AUB.bin is not installed, not listed under Payloads and not sent.
    - If A.U.B is already running, it is asked to stop.
    - The web page buttons for A.U.B are off too.
  Other firmwares work as before. The check also reads the version from a
  system file, so a faked version number does not hide 14.05.
- Built-in Black Ops menus updated:
    - BO1 1.09: MP V0.88.3 / ZM V1.1.2 (was V0.85.3)
    - BO2 1.11: MP V3.87 / ZM V2.0.7 (was V3.80)
  Before, starting VSH put the old versions back.

VSH PS4 V4.1  (loader 3.15)
===========================
- The menu opens while a game is open: press the PS button to go to the home
  screen, then L3 + R3. It never opens over the game itself, and it lets go of
  the controller as soon as you go back into the game.
- While a game is open, everything that loads or changes a file is greyed out
  ("Close the game first"): the whole Load menu (.bin/.elf/.prx/.sprx and the
  builIMImjivXZR8Es.png
