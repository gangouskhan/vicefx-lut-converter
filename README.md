# ViceFX LUT Converter

**[Open the converter in your browser](https://gangouskhan.github.io/vicefx-lut-converter/)**

Turn colour lookup tables (LUTs) into a film pack for **GTA VI on PS5**. This unofficial tool converts `.cube` files and horizontal ReShade `.png` strips into the `.f33` tables and `films.json` list used by the ViceFX **WINDYLIGHTING** menu.

Everything runs locally in your browser. Your LUTs stay on your device.

## Create a film pack

1. Open the converter in any modern browser. Select **Choose files** to add one or more LUTs, or select **Try a sample LUT** to test it.
2. Choose the colour space your LUT expects. **sRGB** is a good starting point for most game presets.
3. Check the colour preview for the first LUT. You can rename each film, enable **Preserve lifted blacks** for faded or tinted shadows, or include the six built-in presets.
4. Select **Download ZIP** and extract `ViceFX-Film-Pack.zip`.

## Install on PS5

1. Back up any existing `ps5-fg-film` folder. The new `films.json` replaces the list of films shown in the menu.
2. Transfer the extracted `ps5-fg-film` folder to `/data/viceFx/` using FTP in binary mode. Check that `films.json` and the `.f33` files are together in `/data/viceFx/ps5-fg-film/`. If your version of ViceFX shows a different path, use that path.
3. Reopen **WINDYLIGHTING** and set **Look** to **OFF**. Highlight **Film**, use left or right to cycle through presets and press **X** to toggle the effect.

## Supported LUTs

- **CUBE** — 1D curves, 3D tables from 2 to 128 points per axis, and combined 1D and 3D files.
- **ReShade PNG** — opaque 8-bit RGB or RGBA strips with horizontal blue slices, such as 1024 × 32 or 4096 × 64.

Extract any ZIP archives before importing. Camera log, PQ and HLG LUTs need a separate colour conversion first.
