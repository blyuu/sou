# Sou (Free Beta)

**Play your PC & Steam games at a smaller footprint — without unpacking them back to disk.**

Sou is a free beta lossless storage utility for Windows. It compresses supported PC/Steam games into a compact `.px` package and transparently connects them back to your original Steam folder so you can close Sou, reboot your PC, and launch your games normally via **Steam [Play]** or your existing desktop shortcuts.

> **Beta Status (`v0.1a`)** — Free for personal use. Looking for community testers to report which games work best, how much space you saved, and any bugs you run into!

---

## Download

- **Windows 10 / 11 (64-bit):** Download **`Sou_Setup.exe`** from the [Releases page](https://github.com/blyuu/sou/releases) (or `release/Sou_Setup.exe`).
- **Zero extra downloads required:** The installer automatically checks for the free open-source **Dokan 2** virtual filesystem driver and installs it for you if it is not already on your PC.
- **Checksums:** See [`release/SHA256SUMS.txt`](release/SHA256SUMS.txt).

> *Note: Because this is an early indie beta without a commercial code-signing certificate yet, Windows SmartScreen may show an "Unknown Publisher" prompt on first run.*

---

## How to Use

1. **Install & Launch Sou** using `Sou_Setup.exe`.
2. **Select your game folder** (e.g. a Steam game folder) and pick where to save the `.px` file (can be on another drive — putting `.px` on an SSD even speeds up games originally stored on an HDD!).
3. **Run the 3-Second Compatibility Check** to verify whether the game is a good candidate before spending any time compressing.
4. **Compress & Connect** to your original Steam folder.
   - **Safe Backup Mode (Default):** Keeps your original game folder untouched right next to it so you can restore in 1 click (~0.1s).
   - **Space Reclaim Mode:** Frees the original disk space after verification. Clicking **Restore** later cleanly unpacks the game back to its original state and preserves any saves made while playing.
5. **Close Sou and play normally** from Steam or your desktop shortcut!

---

## Compatibility (Honest Overview)

| Category | Works? | Examples & Notes |
| :--- | :---: | :--- |
| **Unencrypted PC / Steam Games** (no kernel anti-cheat) | **Yes** | *Limbus Company* (`11.59 GB → 7.26 GB`, **-37.3%** verified), *Baldur's Gate 3*, *Cyberpunk 2077*, *Starfield*, *Fallout 4*, *Skyrim*, *Skul*, *Hollow Knight*, many Unity & Unreal single-player games |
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
