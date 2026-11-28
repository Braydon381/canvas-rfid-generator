# canvas-rfid-generator

RFID payload generator & decoder for the **Elegoo CANVAS** system (Centauri Carbon / Carbon 2).
Turns material, color, temperature and dimensions into ready-to-use **`A2` write commands** in
anyspool format, which you write to an NTAG213/215 with **NFC Tools PRO** — so the printer also
recognizes third-party spools (e.g. **Material4Print**) automatically.

Runs as an installable **PWA** (offline, home-screen icon) and is fully client-side — a single
`index.html`, no backend, no trackers.

> ⚠️ **Important:** This tool is built on the **reverse-engineered** tag format
> (see [ELG-RFID](https://github.com/DnG-Crafts/ELG-RFID) and a real anyspool dump),
> **not** on Elegoo's official PDF. The official doc differs in encoding (ASCII instead of BCD),
> page location (0x04 instead of 0x10) and missing temperature fields, and is not read by the printer that way.

---

## Features

- **Generator** — base material, color (picker + hex), nozzle temp min/max, diameter, weight → live payload
- **anyspool-compatible output** — `A2:PP:DDDDDDDD,…` to paste straight into NFC Tools
- **Live byte map** — every field color-coded across pages 0x10–0x18, tappable (touch) with legend
- **Decoder** — paste A2 commands *or* a raw page dump → reads material (BCD), temperature, dimensions, NDEF URL; fills gaps correctly and locates the header automatically
- **Material4Print presets** — 83 spools across 14 material lines, colors derived from RAL codes, with temperature defaults
- **PWA** — installable on iOS/Android, works offline
- **iPhone-optimized** — 16 px inputs (no auto-zoom), large tap targets, safe-area insets

---

## Usage

1. Pick material/color/temperature/dimensions — or load a **M4P preset**.
2. Copy the top block **"NFC Tools / anyspool format"**.
3. In **NFC Tools PRO** open the raw-command feature ("Other commands" / "Advanced NFC commands"), paste the string and write it to a blank **NTAG213** (or 215).
4. Hold the tag to the CANVAS reader, assign the slot, done.

**Notes**
- The page numbers in the commands are **hex** (`A2 10` = page 16).
- A standard NDEF "Write" is **not** enough — these are raw pages.
- No password required; the printer only reads the tag.
- Writing is done exclusively with NFC Tools — iOS browsers have no NFC access, the PWA is only the generator.

---

## Tag format (real, per ELG-RFID)

### URI section (pages 0x04–0x09, optional)
NDEF URI to `https://elegoo.com` — for the smartphone tap only, **the printer ignores it**.

### Filament section (from page 0x10 / decimal 16) — what the printer reads

| Offset | Field | Encoding | Example |
| :-- | :-- | :-- | :-- |
| 0 | Header | fixed | `36` |
| 1–4 | Manufacturer ID | hex | `EEEEEEEE` (Elegoo) |
| 5–6 | Filament code | hex | `0000` |
| 8–11 | Material | **BCD** (ASCII codes as decimal BCD, right-aligned) | `00 80 76 65` = "PLA" |
| 12–15 | Variant | enum *(unknown)* | `00 04 00 00` = PLA-CF |
| 16–18 | Color RGB | RGB888 | `FF 37 00` |
| 19 | Alpha | hex | `FF` |
| 20–21 | Nozzle min | °C, big-endian | `00 BE` = 190 |
| 22–23 | Nozzle max | °C, big-endian | `00 E6` = 230 |
| 24–27 | Bed/reserved | *(unknown)* | `00 00 00 00` |
| 28–29 | Diameter | 1/100 mm | `00 AF` = 1.75 mm |
| 30–31 | Weight | g, big-endian | `03 E8` = 1000 g |
| 32–35 | Production code | *(unknown)* | `00 36 C8 00` |

Every field is page-aligned. The fields marked *unknown* (variant, bed temp, production code) are
left at `0` — not needed for identifying type, color, temperature and dimensions.

### Material BCD
Each character is stored via its ASCII decimal code as a BCD byte, right-aligned, padded with `00`:

```
P=80 → 0x80   L=76 → 0x76   A=65 → 0x65   →   PLA = 00 80 76 65
PETG → 80 69 84 71
```

---

## Install as a PWA

A PWA must be served over **HTTPS** — it cannot be installed from a local file.

**GitHub Pages**
1. Put the files in the repo root (see below).
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. After a minute or two the app is live at `https://<your-user>.github.io/canvas-rfid-generator/`.

**On iPhone:** open the URL in **Safari** → Share → **"Add to Home Screen"**.
**Android:** Chrome shows an "Install" banner automatically.

No GitHub? Drag-and-drop the folder onto [Netlify Drop](https://app.netlify.com/drop).

---

## Project structure

```
canvas-rfid-generator/
├── index.html            # the full app (generator + decoder + presets)
├── manifest.webmanifest  # PWA manifest
├── sw.js                 # service worker (offline cache)
├── icon.svg              # app icon (vector; covers install + tab)
├── icon-180.png          # Apple touch icon (optional, best iOS home-screen icon)
├── icon-192.png          # PWA icon (optional)
└── icon-512.png          # PWA icon (optional, maskable)
```

`icon.svg` is enough for install and offline use; the PNGs only improve the iOS home-screen icon.

All files belong in the **same folder**. After changing `index.html` etc., bump the cache version
in `sw.js` (`CACHE = 'canvas-rfid-vN'`) so installed PWAs pick up the new version.

---

## Caveats & honesty

- **Colors** are derived from M4P's RAL codes, not from measured filament values. Identification relies primarily on the material type anyway; color is just the display value.
- **Variants** (carbon, tough, ESD, CF …) are tagged as their base material, because the variant-code enum is not publicly documented.
- **Temperature values** in the presets are sensible per-material defaults — override with real datasheet values if needed.
- The **variant / bed temp / production code** fields are not fully decoded yet and are left at `0`.

PRs with verified variant codes, measured color values or confirmed temperature ranges are welcome.

---

## Credits

- Inspired by **[anyspool.de](https://www.anyspool.de/)** — the practical reference for real CANVAS tags.
- Format basis: **[ELG-RFID](https://github.com/DnG-Crafts/ELG-RFID)** by DnG-Crafts (reverse engineering).

Not affiliated with Elegoo or Material4Print. Use at your own risk — verify a self-written tag on the
printer before producing a whole batch.

## License

[MIT](LICENSE) — do what you want with it.
