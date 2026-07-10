# Project Manual: Gallery Cocoa Luck II (Virtual Venus)

This document contains a comprehensive breakdown of the project to help Gemini understand the architecture, components, features, and code structure.

---

## 1. Tech Stack & Dependencies

*   **Framework**: Astro v6 (Static Site Generator / Islands Architecture)
*   **Aesthetics**: Dreamcore, Liminal Space, Retro VHS, and Analog Horror
*   **Key Libraries**:
    *   `gsap` & `gsap/ScrollTrigger`: High-performance animations, horizontal scrolling, viewfinders, and morphing transitions.
    *   `lenis`: Smooth kinetic scrolling.
    *   `exifr`: Client-side image metadata parsing (extracts EXIF Camera Model, Aperture, Shutter Speed, ISO, and Capture Date/Time).
    *   **HTML5 Web Audio API**: Used to programmatically synthesize retro VCR sounds (hum, wow/flutter, mechanical clicks, and drone soundtracks).

---

## 2. Directory Structure

```
Project_Gallery/
├── .agents/                    # Agent customizations
├── public/                     # Static assets (images, fonts, favicons)
│   └── images/                 # Theme images (Cinematic, Liminal Space, Dreamcore, Horror)
├── src/
│   ├── components/             # Reusable Astro components
│   │   ├── CassettePlayer.astro# Interactive cassette tape deck + audio visualizer
│   │   ├── CustomCursor.astro  # Reactive custom ring cursor (follows mouse)
│   │   ├── Navigation.astro    # Floating glassmorphic nav pill
│   │   ├── PhotoCard.astro     # Distorted photo cards with displacement filters
│   │   ├── GrainOverlay.astro  # Full-screen animated SVG film grain texture
│   │   └── Footer.astro        # Retro styled footer with integrity checks
│   ├── layouts/
│   │   └── Layout.astro        # Global layout (Contains Loader, CRT/VHS shaders, OSD setup, Web Audio)
│   ├── pages/
│   │   ├── index.astro         # Hero viewfinder section, morphing path, and horizontal sliders
│   │   ├── gallery.astro       # Structured categorized photography feed with EXIF metadata
│   │   ├── contact.astro       # Developed polaroid image and interactive sliding letter envelope
│   │   └── develop.astro       # Retro VCR OSD editor with Lightroom tabs, 4:3 cropper, exifr HUD, and canvas export
│   └── styles/
│       └── global.css          # Main stylesheet with CRT effects, scanlines, and typography
```

---

## 3. Key Core Features & Behaviors

### A. The VCR OSD Setup Menu
Located in [Layout.astro](file:///c:/Users/cocoa/Desktop/Project-2569/Project_Gallery/src/layouts/Layout.astro). It provides real-time control over CSS custom variables and Audio context:
*   **GLITCH FX** (ON/OFF)
*   **SCANLINES** (Opacity control)
*   **FILM GRAIN** (Opacity control)
*   **VHS STATIC** (Visual distortion strength)
*   **SCREEN COLOR** (Filters: DEFAULT, BLAZE, AMBER, LIMINAL, HORROR)
*   **VOLUMES** (Master, Hum, Effects)

### B. Web Audio Synth (`VHSSoundController`)
Class defined in the `<script>` tag of [Layout.astro](file:///c:/Users/cocoa/Desktop/Project-2569/Project_Gallery/src/layouts/Layout.astro):
*   Generates a **50Hz ground loop hum** + **150Hz overtones** + **LFO noise modulation** (Wow/Flutter).
*   Plays mechanical sounds (solenoid thuds, motor whines, eject latch clicks) using mathematical waveforms (sine, triangle, white noise buffer).
*   Plays dynamic background drones corresponding to the active page theme.

### C. Cassette Player Component
Located in [CassettePlayer.astro](file:///c:/Users/cocoa/Desktop/Project-2569/Project_Gallery/src/components/CassettePlayer.astro):
*   A custom tape deck panel with rotating SVG spindle cogs, cassette scales, and dynamic VU meters.
*   Triggers tape state changes (`Midnight Signal`, `Liminal State`, `Dreamstate`) via custom JavaScript events, updating the audio synth and ambient glows.

### D. Develop Page Image Processor
Located in [develop.astro](file:///c:/Users/cocoa/Desktop/Project-2569/Project_Gallery/src/pages/develop.astro). An interactive VCR editor featuring:
*   **Retro 4:3 Viewfinder Cropper**: Overlay on the CRT screen enabling aspect-locked coordinates mapping back to the original image dimensions.
*   **Lightroom Mobile split-screen UI**: Categories tab selector (`[ ADJUSTMENTS ] [ PRESETS ]`) which is active on mobile but hidden on desktop.
*   **Image Adjustments**: Precision Brightness and Contrast sliders (-100 to +100) affecting both the real-time previews and final canvas downloads.
*   **Lightroom-style Color Grading**: Four-zone grading (Global, Shadows, Midtones, Highlights) with conic-gradient color wheels, draggable dots, 5 icon circular buttons, a swipeable carousel, and a separate multi-slider Luminance panel. Real-time overlay canvas processing is used for previews, and pixel-level math is applied to final canvas downloads.
*   **exifr dynamic OSD HUD**: Displays raw camera data (Model, TIME, DATE, F-stop, Shutter speed, ISO) with a `CCTV` fallback and `N/A` properties when EXIF headers are missing.
*   **Tape Loader Transition**: Playback insertion sounds and visual CRT static warm-up progress bar during upload.
*   **Proportional Offscreen Canvas Exporter**: Renders scanlines and block-grain proportionally based on the displayed bezel dimensions.
*   **Device-aware Downloads**: Mobile browsers invoke `navigator.share` (Web Share API) allowing direct camera roll saving on iOS/Android, while desktop browsers download files directly.

### E. Scroll Distortion & Morphing
*   Uses a custom SVG displacement filter (`#scrollDistortion`) to warp image frames during scroll actions.
*   Uses a morphing SVG path (`#morphPath`) powered by GSAP to create liquid transitions between sections.

---

## 4. Instructions for Gemini (Development Guidelines)

When modifying or adding features:
1.  **Maintain Aesthetic Consistency**: Any new elements must fit the Analog Horror, Retro VHS, or Liminal space theme (use monospace/marker-style fonts, scanline classes, or bezel borders).
2.  **Sound Integrations**: Use the global `window.vhsAudio` controller to play UI sounds (`window.vhsAudio.playMechanicalClick()`, `playMechanicalRelease()`, etc.) instead of native audio tags.
3.  **Performances**: Ensure that GSAP animations and Lenis scroll instances are properly killed or updated on Astro page changes (`astro:before-preparation` and `astro:page-load`).
4.  **No Placeholders**: Generate real designs and actual images matching the aesthetic, avoiding placeholder layouts.
5.  **Proportional Scaling for Canvas Exports**: Ensure canvas-drawn overlay details (e.g. scanline thickness, chromatic aberration shift, film grain block size) calculate proportions relative to the actual displayed client width/height rather than hardcoding px values.
6.  **Avoid Wiping Out Layout Classes**: When toggling presets or filters, strip only specific styling classes (e.g. `filter-`) instead of overwriting `.className` completely, ensuring core structural classes (like `.crt-screen-content`) are kept.
7.  **Device-aware Web Sharing**: Only trigger the `navigator.share` sheet on mobile user agents (`/Android|iPhone|iPad/i.test(navigator.userAgent)`). Desktop computers must always bypass the share API and directly download file blobs.
