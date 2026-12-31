# Sou (Free Beta)

**Play your PC & Steam games at a smaller footprint — without unpacking them back to disk.**

Sou is a free beta lossless storage utility for Windows. It compresses supported PC/Steam games into a compact `.px` package and transparently connects them back to your original game folder.

> **Not a game launcher:** You do **not** launch games through Sou, and you do **not** need to keep Sou open. Once a game is connected, just close Sou and play normally from **Steam [Play]** or your desktop shortcut — even after rebooting your PC. You only need to open Sou again to compress another game or restore one.

> **Beta Status (`v0.1a`)** — Free for personal use. Looking for community testers to report which games work best, how much space you saved, and any bugs you run into!

<p align="center">
  <img src="docs/images/01_home.jpg" alt="Sou Home Screen" width="760" />
</p>

---

## Download

- **Windows 10 / 11 (64-bit):** Download **`Sou_Setup.exe`** from the [Releases page](https://github.com/blyuu/sou/releases).
- **Zero extra downloads required:** The installer automatically checks for the free open-source **Dokan 2** virtual filesystem driver and installs it for you if it is not already on your PC.
- **Checksums:** `SHA256SUMS.txt` is attached to each release on the [Releases page](https://github.com/blyuu/sou/releases).

> *Note: Because this is an early indie beta without a commercial code-signing certificate yet, Windows SmartScreen may show an "Unknown Publisher" prompt on first run.*

---

## How to Use

1. **Install & Launch Sou** using `Sou_Setup.exe`, then click **`+ Add game`**.
2. **Select your game folder** and choose where to save the `.px` file (must be outside the game folder — putting `.px` on an SSD even speeds up games originally stored on an HDD!).
   - **Steam folder examples:**
     - `C:\Program Files (x86)\Steam\steamapps\common\<Game Name>`
     - `D:\Steam\steamapps\common\<Game Name>`
     - `D:\SteamLibrary\steamapps\common\<Game Name>`
   - *Quick tip: In Steam, right-click any game → **Manage** → **Browse local files** to see its exact folder path.*
3. **Click `Analyze game`** (3-second compatibility check) to verify whether the game is a good candidate before spending time compressing.
4. **Click `Start compression`**, then connect it to your original Steam folder from **Results / My games**:
   - **Safe Backup Mode (Default):** Keeps your original game folder untouched right next to it so you can restore in 1 click (~0.1s).
   - **Space Reclaim Mode:** Frees the original disk space after verification. Clicking **Disconnect & restore** later cleanly unpacks the game back to its original state and preserves any saves made while playing.
5. **Close Sou and play as usual:** You don't launch games through Sou — just click **Play** in Steam or double-click your normal desktop shortcut (stays connected even after a reboot).

<p align="center">
  <img src="docs/images/02_add_game.jpg" alt="Sou Add Game & Compatibility Check" width="760" />
</p>

### Real Example (*Limbus Company* — `-37.55%`, `4.37 GB` Saved)

<p align="center">
  <img src="docs/images/03_result.png" alt="Limbus Company Compression Result" width="760" />
</p>

---

## Compatibility (Honest Overview)

| Category | Works? | Examples & Notes |
| :--- | :---: | :--- |
| **Unencrypted PC / Steam Games** (no kernel anti-cheat) | **Yes** | *Limbus Company* (`11.63 GB → 7.26 GB`, **-37.55%** verified), *Baldur's Gate 3*, *Cyberpunk 2077*, *Starfield*, *Fallout 4*, *Skyrim*, *Skul*, *Hollow Knight*, many Unity & Unreal single-player games |
| **Encrypted / Kernel Anti-Cheat Games** | **No** | *Genshin Impact*, *Valorant*, *Wuthering Waves*, *PUBG*, *Red Dead Redemption 2*, *Monster Hunter: World (Iceborne)*, *Elden Ring (EAC)*. Sou's built-in 3-second scanner flags these automatically so you don't waste time. |

---

## Safety Guarantees

- **100% Lossless:** Every restored byte is verified bit-for-bit (SHA-256).
- **Read-Only Scanning & Compression:** Your original files are never modified during analysis or compression.
- **Safe Backup Default:** Original folders are preserved by default until you explicitly choose Space Reclaim Mode.
- **Save-Friendly:** Game saves, configs, and small updates are automatically handled and merged back if you ever restore.

---

## Help Test the Beta!

If you try Sou on your games, please share your results or report any issues on the [Issues page](https://github.com/blyuu/sou/issues):
- **Game title**
- **Original size → Compressed size**
- **Did it launch & play smoothly from Steam?**

---

## For Game Developers (Unreal Engine 5 & Unity SDK)

Encrypted and live-service online games cannot be compressed effectively from the outside after packaging. For studios and indie developers interested in reducing download sizes and install footprints **at build time**, a standalone native SDK (no virtual drive driver required) is also available for:
- **Unreal Engine 5** (`IPlatformFile` integration)
- **Unity** (`System.IO.Stream` / `AssetBundle.LoadFromStream` integration)

Interested in testing the UE5 or Unity SDK? Reach out privately at **[sou.engine@gmail.com](mailto:sou.engine@gmail.com)** (or open an issue on GitHub).

---

## License & Third-Party Notices

- **Sou** is distributed as freeware during beta. Source code is proprietary.
- **Third-Party Open Source Notices:** Sou dynamically loads the unmodified **Dokan Library 2.x** (`dokan2.dll`, LGPL-3.0) at runtime. Full license attributions are provided in [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt).
