# FIFA 17 JP patches

แพตช์ที่ดาวน์โหลดได้จากหน้า "แพตช์" ในแอป แอปอ่านรายการจาก `patches.json` ส่วนไฟล์อยู่ใน Releases

Patches that the app downloads from its Patches page. `patches.json` is the list; the files are in Releases.

- Order in the app = order in `patches.json`. `original-spanish-menu` stays last.
- A language patch made for one edition of the game has `"game": "br"` or `"game": "eu"`.
- `"parts_trimmed"` instead of `"parts"`: the patch leaves out the game's own files and the app reads them from the player's game (list: `jpgames-game-files.txt` in the ZIP). Apps up to build46 do not list such a patch.
