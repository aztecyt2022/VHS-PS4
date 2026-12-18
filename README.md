# VSH-PS4
The A.I.O tool for the ps4 system. 
----------------
No Source code in this repo.
Source is private
----------------




INSTALL
  1. Copy VSH_PS4_V2.9.3.bin to /data/payloads/ on the PS4 (FTP or USB).
  2. Start it: GoldHEN -> Payloads -> VSH_PS4_V2.9.3.bin
     To start it at every boot, add VSH_PS4_V2.9.3.bin to GoldHEN Autorun.
  3. Wait for "VSH PS4 ... ready - press L3+R3" (a few seconds;
     about 25 seconds right after boot), then press L3 + R3.
-----------------


<img width="299" height="332" alt="Screenshot_20261218_122606" src="https://github.com/user-attachments/assets/e5b9080f-2f88-4607-bf42-c3d55ac3bd89" />
<img width="301" height="333" alt="Screenshot_20261218_122536" src="https://github.com/user-attachments/assets/3a540762-d9a2-465b-830a-b95e153d18f8" />
<img width="290" height="325" alt="Screenshot_20261218_122427" src="https://github.com/user-attachments/assets/5776508f-8860-443d-bbda-fabfdf939d49" />
<img width="301" height="329" alt="dsfdsfdsfsfsd" src="https://github.com/user-attachments/assets/c6e09a48-5a85-4b90-8f4e-bbd83e2ee3ff" />




-----------------

<img width="1048" height="580" alt="Screenshot_20261218_122520" src="https://github.com/user-attachments/assets/76fa88bd-34cd-4ba8-bea2-13385ce25278" />
<img width="1047" height="579" alt="Screenshot_20261218_122500" src="https://github.com/user-attachments/assets/71cb067b-c009-4502-87d9-1ce3f6b766a7" />



-----------------




-----------------

New
- New name on screen: VSH PS4, in the menu title, header and pop-ups. Files on the console keep their names (/data/R3DVSH).
- Menu settings (new submenu; Left/Right changes a value; settings are saved between boots):
  - theme: Crimson, Blue, Green, Purple, Orange or Silver
  - position and size
  - open button: L3+R3,
  - clock in the header
  - CPU temperature warning: off, 70, 75, 80 or 85 °C
- Games / Homebrew:
  - Favorites: [] adds or removes a game. Favorites are listed first, marked with *.
  - Recently played: the 5 most recent games come next, then the rest A–Z.
  - Game info: /\ shows the title ID, version, installed update, sizes, A.U.B update status, favorite status and recently-played rank.
- Tools (new submenu):
  - Recent payloads: the last 10 payloads sent; X sends one again.
  - Storage by game: installed games sorted by size, with the total.
  - Back up saves to USB / Restore saves from USB (FAT32 or exFAT). Before a restore, the current save is copied to /data/R3DVSH/save_safety.
  - Log viewer: R3DLog, PS4 A.U.B, loader and menu logs, newest at the bottom.
  - Restart ShellUI, with a confirm step. The menu comes back about 25 seconds later.
- System shortcuts: Automatic downloads, for turning off update file downloads.
- Clock in the header, 12-hour format.
- CPU temperature warning pop-up, also while playing. The loader does the check.

Fixes
- ShellUI crash in game: the menu now does nothing at all while a game is running, and the loader never loads it into ShellUI while a game is up.
- Menu shown twice: older copies left in ShellUI could take control again. Now only the version the loader names can be active.
- Menu stuck on screen: a copy that has to step aside now closes instantly.
- Loader stopping after loading the menu: caused by a broken text table in the loader, now fixed.
- The menu log is now kept across ShellUI restarts, which helps after a crash.

Changes
- 12 rows on screen instead of 10. The main menu adds Tools and Menu settings.
- The payload in the PS4_Ready folder is now named VSH_PS4_V<version>.bin.

Known limits / not yet tested
- Not yet tested on a console: below 9.00. or above 14.02.
- Save backups are encrypted for the console and user, so restore them on the same console and user.

Loader 1.7 is built into the payload. Running on firmware 9.00 and 14.02 with GoldHEN.
