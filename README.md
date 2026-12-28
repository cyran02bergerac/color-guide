# Interactive Color & Color Grading Guide

A self-contained, zero-dependency interactive HTML guide explaining the fundamentals of **Color**, **Color Spaces**, **Chroma**, **Histograms**, **White Balance**, and **Tone / RGB Curves**.

## Live Guide (GitHub Pages)

👉 **[Open the Interactive Color & Color Grading Guide](https://cyran02bergerac.github.io/color-guide/)**

## What's Inside (`index.html`)

### Section 1 — Color Fundamentals
1. **Visible Spectrum, Hue Circle & CIE 1931 Color Spaces** — Interactive wavelength slider (`380–700 nm`) synced with a 360° Hue wheel and CIE 1931 chromaticity diagram comparing Human Eye, ACES AP0, ACEScg (AP1), Rec. 2020, Adobe RGB, DCI-P3, and Rec. 709 / sRGB.
2. **Saturation × Value Square** — Interactive 2D SV square with `128 (50% Val)` and `50% Sat` reference lines, live HEX/HSV readouts, and presets.
3. **Chroma vs. Lightness & 360° Hue Grading Demo** — Interactive OKLCH Chroma vs. Lightness curves across all 360° Hue degrees, plus a side-by-side 2-photo Exposure + Auto 360° `Hue vs. Luma` & `Hue vs. Sat / Vibrance` grading lab.
4. **Reading a Color Histogram (Value, Contrast & Saturation)** — Interactive RGB/Luma histogram with Exposure (`×RGB`), Contrast spread bracket, Saturation split, clipping alerts, and 3 live Red / Green / Blue Saturation × Value trajectory trackers.
5. **Color Temperature & White Balance (The Shared Gray Point)** — 7 real-world lighting scenarios (*Candle*, *Tungsten*, *Sunlight*, *Daylight*, *Fluorescent*, *Cheap LED*, *Sunset*) with `Neutralize to Perfect Gray`, an interactive 2D Gray Card Position cross (`Cool / Warm × Green / Magenta`), and 3 live RGB SV shift squares.
6. **How Light & Materials Shift Local Color** — Interactive `Local Color × Light Source = Perceived Color` lab showing why a blue object under a red sunset shifts to dark plum (not blue), plus **Matte**, **Glossy**, **Metallic**, and **Translucent Glass Bottle** (with transmitted caustic shadow) material demos.
7. **Tone Curve (Blacks → Whites) & RGB Curves** — Draggable 5-point monotone cubic Tone Curve (`Blacks`, `Shadows`, `Midtones`, `Highlights`, `Whites`) with background histogram, `Luma / R / G / B` channels, presets (`S-Curve`, `Faded Film`, `Offset +28`, `Teal & Warm`), 5-zone ramp, and 3 live RGB SV trackers.
8. **Reading a Vectorscope (Hue, Saturation & Skin Tone Line)** — Interactive broadcast Vectorscope (`R/Yl/G/Cy/B/Mg` targets + universal Skin Tone Line) demonstrating White Balance drift, Saturation limits, and healthy vs. shifted skin tones.

### Section 2 — Color Groups & Color Relativity
1. **Warm vs. Cool Split & Color Relativity** — Hue wheel cut along the Green (`120°`) ↔ Magenta (`300°`) axis with Blue (Cool) and Orange (Warm) poles, plus an interactive simultaneous-contrast illusion with a `Reveal (Bridge)` proof button.
2. **All 6 Classic Color Groups** — Interactive Hue wheel, live scene, and 5-swatch palette for **Monochromatic**, **Analogous**, **Complementary**, **Split-Complementary**, **Triadic**, and **Tetradic** harmonies.
3. **The 60–30–10 Color Balance Rule** — Live comparison between a chaotic 50/50 color fight and balanced 60–30–10 ratios with Dominant %, Accent %, and Background Saturation sliders.

### Section 3 — Color Grading Studio
- **Full 3-Stage Color Grading Pipeline** — Combine **Stage 1: White Balance (Temp & Tint)**, **Stage 2: Primary Tone (Exposure, Contrast, Saturation)**, and **Stage 3: 5-Point Luma & RGB Curves** on a flat Log cinema scene, complete with a **`🛡️ Protect Skin Mask`** toggle (+ visual mask overlay), draggable **Before / After split-screen wipe**, **live RGB Histogram & Vectorscope**, and 6 look presets.

## Local Usage

Simply open `index.html` in any modern browser — no build step or server required.
