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
6. **Tone Curve (Blacks → Whites) & RGB Curves** — Draggable 5-point monotone cubic Tone Curve (`Blacks`, `Shadows`, `Midtones`, `Highlights`, `Whites`) with background histogram, `Luma / R / G / B` channels, presets (`S-Curve`, `Faded Film`, `Offset +28`, `Teal & Warm`), 5-zone ramp, and 3 live RGB SV trackers.

## Local Usage

Simply open `index.html` in any modern browser — no build step or server required.
