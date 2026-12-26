<p align="center">
  <img src="assets/logo.png" alt="Red Sea Software" width="140" />
</p>

<h1 align="center">RSS 3D Optics</h1>

<p align="center">
  <strong>True 3D Picture-in-Picture LPVO, MPVO, HPVO, Elcan &amp; Clip-On Thermal/NV Optics for Arma 3</strong><br />
  by <strong>Red Sea Software</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Arma%203-2.14%2B-informational" alt="Arma 3 2.14+" />
  <img src="https://img.shields.io/badge/Standalone%20Optics-103-crimson" alt="103 Standalone Optics" />
  <img src="https://img.shields.io/badge/Clip--On%20TI%2FNV-17-orange" alt="17 Clip-On Thermal/NV" />
  <img src="https://img.shields.io/badge/Stock%20Compat-36%20Classes-brightgreen" alt="36 Stock Compat Classes" />
  <img src="https://img.shields.io/badge/Requires-CBA__A3-blue" alt="Requires CBA_A3" />
</p>

---

**RSS 3D Optics** replaces Arma 3's flat 2D black-screen optic overlays with real, calibrated **3D Picture-in-Picture (PiP)** scopes. Keep full situational awareness around the scope housing, dial smoothly through variable magnification with authentic **First Focal Plane (FFP)** and **Second Focal Plane (SFP)** reticles, lean into the glass with **Hold-Focus zoom**, and deploy **isolated lens night vision or white-hot thermal clip-ons** without affecting your peripheral view.

---

## Feature Showcase

### 1. True 3D Picture-in-Picture & First Focal Plane Scaling
Every scope renders a live 1024×1024 PiP feed seated directly inside the measured 3D ocular rim while keeping your surrounding world unmagnified at `0.75` FOV. First focal plane reticles (EBR-9, TREMOR8, TREMOR3, FC-DM, H27, VCOG, CMR, ZCO DMR/HTR/Predator) scale continuously with magnification and swap seamlessly to high-resolution detailed stages at higher powers.

![True 3D PiP and First Focal Plane Scaling](assets/ffp-optics.jpg)

---

### 2. Hold-Focus Zoom & CBA Magnification Scale
Want effortless long-range target identification (PID) without sacrificing 3D PiP periphery? Combine two layered zoom tools:
- **Hold-Focus Zoom (`0.75 → 0.375`)**: Tap ADS to open at natural `0.75` peripheral FOV; **hold Right-Click** (or Arma's *Zoom In* key) to smoothly lean closer to the ocular, doubling the lens size on screen and doubling total effective zoom with lag-free per-frame reticle and readout tracking.
- **CBA Magnification Scale (`True 1×` / `Boosted 2×` / `Arma / CBA 3×`)**: Switch optical magnification scale live in **CBA Addon Options → RSS 3D Optics** — even while aiming. `Boosted (2×)` doubles optical zoom cleanly across the entire 1–8× LPVO range; `Arma / CBA (3×)` matches stock 2D optic zoom up to Arma's `0.01` PiP FOV floor (indicated by `MAX` on the readout).

![CBA Magnification Scale and Power Readout HUD](assets/mag-scale-hud.jpg)

---

### 3. Clip-On Thermal (`Voodoo-S`) & Isolated Lens Night Vision (`PVS-30` / `+ NV`)
- **17 TOTT Clip-On Models**: Dedicated **Voodoo-S** white-hot thermal (`TI`) and **PVS-30** green night-vision (`NV`) clip-ons across ATACR 1–8×, SU-294, CQBSS 1.1–8×, Razor 1–6×, and Razor 1–10× — paired via CBA MRT accessory switching (`deployed` / `folded` or `removed`) where both models exist.
- **Isolated Lens Feeds**: Press **`Ctrl + N`** in scope ADS to toggle thermal or night vision *inside the scope lens only* — your peripheral view and helmet NVGs remain completely untouched.
- **Standalone `+ NV` Variants**: Every standard scope family includes both a daylight-only class and a lens-NV `+ NV` class so mission makers can control night-vision availability.

![Voodoo-S White-Hot Thermal and PVS-30 Night Vision Clip-Ons](assets/clipon-thermal-nv.jpg)

---

### 4. 12 o'Clock Piggyback Red Dots & Helmet NV Palettes
- **Dedicated Top Red Dots**: Clear, unobstructed 12 o'clock **RMR**, **Aimpoint T-2**, **ACRO P-2**, **DeltaPoint Pro**, and **MRDS** sights switched via Arma's *Optics Mode* key (`Ctrl + Right Click` by default). The PiP camera automatically shuts down while on the top dot for zero idle FPS overhead and resumes at your remembered power when you drop back into the scope.
- **Green & White-Phosphor Helmet NV Reticles**: Match your NVG tubes in **CBA Addon Options → RSS 3D Optics → Helmet NV reticle** (`Green` or `White`). Illuminated marks, piggyback dots, and the HUD readout automatically adapt when helmet NVGs are lowered.

![12 o'Clock Piggyback Red Dots and White-Phosphor Helmet NV](assets/piggyback-dots.jpg)

---

### 5. Quality-of-Life Controls & Client-Side Server Compatibility
- **Auto-Fading Power Readout HUD**: Clean magnification and status indicator (`4x`, `8x  MAX`, `4x  TI`, `4x  NV`, `OFF`) positioned dynamically below the lower scope rim (`Off` / `Fade` [default] / `Always On`).
- **Tactile Zoom Controls**: Step magnification with **`Ctrl + Mouse Wheel`** (without opening Arma's action menu) or **`Ctrl + Page Up / Down`**, snap between minimum and maximum power with an optional **Throw Lever (Min / Max)** CBA keybind, choose **Snappy (165 ms)** or **Smooth (280 ms)** cubic smoothstep transitions, and enjoy subtle mechanical click audio.
- **Optional Client-Side Server Compat (`@RSS_Optics_Compat`)**: Load `@RSS_Optics_Compat` alongside `@RSS_Optics` when joining servers running stock `TFB_Optics` and/or `MCC - LPVO Pack`. Equip the stock server classnames to get full RSS 3D PiP locally while other players see the standard stock optic on your rifle with zero missing-class errors (lens-only `Ctrl + N` NV stays disabled on stock classes to preserve server balance).

---

## Optics Lineup (103 Standalone + 36 Compat Classes)

| Pack | Optic Family | Magnification | Focal Plane | Variants Included |
|---|---|---:|:---:|---|
| **Base (`rss_lpvo`)** | Vortex Razor HD Gen II / III | 1–6× / 1–10× | SFP / FFP | Day, `+ NV`, 12 o'clock RMR |
| **Base (`rss_lpvo`)** | Nightforce ATACR 1–8× TREMOR8 | 1–8× | FFP | BLK & TAN, Day, `+ NV`, 12 o'clock RMR |
| **Base (`rss_lpvo`)** | Nightforce ATACR 4–16× & 7–35× TREMOR3 | 4–16× / 7–18× PiP | FFP | Day, `+ NV` (with RAPTAR rangefinder body) |
| **Base (`rss_lpvo`)** | Leupold CQBSS 1.1–8× H27 | 1.1–8× | FFP | BLK & TAN, Day, `+ NV`, 12 o'clock RMR |
| **Base (`rss_lpvo`)** | Elcan SpecterDR CX5456 & SU-230B/PVS | 1.5× / 6× | SFP | Day, `+ NV`, 12 o'clock Aimpoint T-2 |
| **Base (`rss_lpvo`)** | Elcan SU-230/PVS & SU-230A/PVS | 1× / 4× | SFP | Day, `+ NV`, 12 o'clock MRDS |
| **Base (`rss_lpvo`)** | TOTT Voodoo-S & PVS-30 Clip-Ons (17) | 1–6× / 1–8× / 1–10× | SFP / FFP | ATACR 1–8×, SU-294, CQBSS, Razor 1–6× / 1–10× (`TI` / `NV` + folded/removed) |
| **Optional (MCC)** | Vortex AMG 1–10× Elanor EBR-9 + ACRO P-2 | 1–10× | FFP | BLK, FDE, TAN — Day & `+ NV` |
| **Optional (MCC)** | Leupold Mark 5HD 2–10×30 CMR + DPP | 2–10× | FFP | BLK, FDE — Day & `+ NV` |
| **Optional (MCC)** | ZCO ZC210 2–10×30 + ACRO P-2 | 2–10× | FFP | BLK, FDE × DMR / HTR / Predator — Day & `+ NV` |
| **Optional (MCC)** | Nightforce ATACR 1–8× FC-DM | 1–8× | FFP | TFB BLK/TAN (+ RMR) & MCC BLK/FDE/GRN — Day & `+ NV` |
| **Optional (MCC)** | Trijicon VCOG 1–8× | 1–8× | FFP | Day & `+ NV` |
| **Optional (MCC)** | Vortex Razor 1–10× EBR-9 | 1–10× | FFP | Day, `+ NV`, 12 o'clock RMR |

---

## Controls & CBA Settings

### Keybinds (*Configure Addons → RSS 3D Optics*)
| Action | Default Binding | Notes |
|---|---|---|
| Step Magnification Up / Down | `Ctrl + Page Up` / `Ctrl + Page Down` | Also supports `Ctrl + Mouse Wheel` in ADS |
| Hold-Focus Zoom (`0.75 → 0.375`) | Hold `Right Click` / `Numpad +` | Uses Arma's native Zoom In control |
| Toggle Lens NV / Thermal | `Ctrl + N` | Active on `+ NV`, `PVS-30`, and `Voodoo-S` optics |
| Toggle Reticle Illumination | `Ctrl + I` | Supported on TREMOR8, EBR-9, Elanor, Elcan & SU-230 |
| Switch Scope / Top Red Dot | `Ctrl + Right Click` | Uses Arma's native *Optics Mode* key |
| Throw Lever (Min / Max) | *Unbound* | Optional one-press snap between min and max power |

### CBA Addon Options (*Addon Options → RSS 3D Optics*)
| Setting | Options | Default |
|---|---|---|
| **Magnification scale** | `True (1x)` · `Boosted (2x)` · `Arma / CBA (3x)` | `True (1x)` |
| **Power readout** | `Off` · `Fade` · `Always On` | `Fade` |
| **Zoom transition** | `Snappy (165 ms)` · `Smooth (280 ms)` | `Snappy (165 ms)` |
| **Helmet NV reticle** | `Green` · `White` | `Green` |
| **Ctrl + Mouse Wheel zoom** | `Enabled` / `Disabled` | `Enabled` |
| **Adjustment click sound** | `Enabled` / `Disabled` | `Enabled` |

---

## Quick Setup

1. Load **`@RSS_Optics`** alongside **`CBA_A3`**, **`TFB_Optics`**, and **`TOTT_Optics`** (supplied by `@SOG A&S Pack`).
2. *(Optional)* Load **`MCC - LPVO Pack`** to enable the 6 modular MCC optic PBOs (automatically skipped if absent).
3. *(Optional)* Load **`@RSS_Optics_Compat`** to use RSS 3D PiP on servers running stock `TFB_Optics` / `MCC_LPVO` classnames.
4. Enable **Picture-in-Picture** in Arma 3's **Video Options**, open Arsenal, and search **`RSS 3D`** (or **`Voodoo-S`** / **`PVS-30`**).
