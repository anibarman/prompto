<div align="center">

<img
  src="assets/Prompto.gif"
  alt="Prompto Full-Screen Demo"
  width="100%"
  style="display:block; width:100%; max-width:100%; height:auto; margin:0; padding:0;"
/>

<br />

# prompto

**3D Character · Auto-Rig · 224-Pose Library · ControlNet Passes · Camera-Locked Prompt Studio**

<p>
  <a href="https://anibarman.github.io/Prompto/">
    <img src="https://img.shields.io/badge/▶_Launch_Studio-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch Studio" />
  </a>
  <img src="https://img.shields.io/badge/Three.js-0.187.0-0f172a?style=for-the-badge&logo=threedotjs&logoColor=38bdf8" alt="Three.js 0.187.0" />
  <img src="https://img.shields.io/badge/Zero_Build-Single_HTML-10b981?style=for-the-badge" alt="Zero Build Single HTML" />
  <img src="https://img.shields.io/badge/Schema-v5-8b5cf6?style=for-the-badge" alt="Schema v5" />
</p>

<p>
  <img src="https://img.shields.io/badge/Auto--Rig-24_Bones_%7C_26_Pins-10b981?style=flat-square" alt="24-Bone Auto-Rig" />
  <img src="https://img.shields.io/badge/Passes-Beauty_%7C_Depth_%7C_Normal_%7C_OpenPose-ec4899?style=flat-square" alt="ControlNet Passes" />
  <img src="https://img.shields.io/badge/3D_Formats-10_Loaders_+_HDRI/EXR-0ea5e9?style=flat-square" alt="3D Formats" />
  <img src="https://img.shields.io/badge/AI_Engines-6_Adapters-8b5cf6?style=flat-square" alt="6 AI Engines" />
  <img src="https://img.shields.io/badge/Viewport-50%2F50_Split_%7C_Pop--Up_3D_%7C_Fullscreen-38bdf8?style=flat-square" alt="Adaptive Viewport" />
  <img src="https://img.shields.io/badge/Vault-IndexedDB_%7C_OPFS_%7C_Sync_Folder_%7C_ZIP-f59e0b?style=flat-square" alt="Vault Storage" />
</p>

</div>

---

## ⚡ Studio Pipeline

```mermaid
flowchart LR
    A["📦 3D Assets & IBL<br/>FBX · GLB · OBJ · STL<br/>USDZ · HDR/EXR · Embeds"] --> B["🦴 Auto-Rig & QA<br/>Humanoid Check<br/>26 Pins → 24 Bones"]
    B --> C["🎥 WebGL Stage<br/>50/50 Split · Pop-Up 3D<br/>Gizmos · Morphs · Weight Brush"]
    C --> D["🎯 ControlNet Passes<br/>Beauty · Depth · Normal<br/>OpenPose · ComfyUI JSON · ZIP"]
    C --> E["🧠 Prompt Compiler<br/>7 Switches · Field Locks<br/>6 AI Engines · Ref Edit"]
    C --> F["💾 Vault & Export<br/>30 FPS &amp; Human-Only GLB<br/>IndexedDB · Sync Folder · ZIP"]
```

---

## 🧭 7-Step Guided Workflow

```mermaid
graph LR
    S1(("1<br/>Assets")) --> S2(("2<br/>Subject")) --> S3(("3<br/>Style")) --> S4(("4<br/>Pose")) --> S5(("5<br/>Frame")) --> S6(("6<br/>Prompt")) --> S7(("7<br/>Export"))
```

---

## 🎛️ 4 Workspace Domains

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>1️⃣ Subject</h3>
      <ul>
        <li>✦ <b>Keyword Auto-Fill (NLP)</b> across all domains</li>
        <li>📏 <b>cm/kg ↔ in/lbs</b> live measurements &amp; cup auto-sync</li>
        <li>🎭 <b>Live Morph Target Studio</b> (ARKit / VRM + FACS)</li>
        <li>👁️ <b>Micro-Acting</b> (gaze, mouth &amp; brow nuances) + Hair Length</li>
        <li>🛡️ <b>Age-Safety Gates</b> (Child / Teen / Adult)</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>2️⃣ Style &amp; Pose</h3>
      <ul>
        <li>👗 <b>8-Domain Wardrobe</b> + Smart Auto-Tailor &amp; Capsules</li>
        <li>🧍 <b>224-Pose Library</b> + Weighted A/B Pose Blender</li>
        <li>✋ <b>18 L/R Hand Gestures</b> + 4 Anatomical Layer Locks</li>
        <li>💾 <b>Custom Pose Library</b> (<code>.json</code> Pose Packs)</li>
        <li>📊 <b>CoG &amp; Joint ROM Telemetry</b> + Ideal Camera Match</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>3️⃣ Set &amp; Camera</h3>
      <ul>
        <li>🌍 <b>40+ World Sets</b> + 1-Click Auto-Harmonize</li>
        <li>🌪️ <b>36 Atmospheres</b> + Airflow Physics (m/s &amp; Pa)</li>
        <li>☀️ <b>.HDR / .EXR IBL Loader</b> + 2048px Contact Shadows</li>
        <li>📐 <b>Safe-Frame Passepartout</b> (Thirds / Golden / Crosshair)</li>
        <li>📷 <b>Optical Exposure</b> (Lens, f/, Shutter, ISO, Kelvin, DoF)</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>4️⃣ Studio &amp; Rig</h3>
      <ul>
        <li>🦴 <b>Direct 3D Bone Gizmos</b> + <b>Symmetrical Weight Brush</b></li>
        <li>🎞️ <b>Unified Timeline</b> (Pose Presets + Bone Quaternions)</li>
        <li>📸 <b>Shot List</b> + <b>Batch Multi-Pass .ZIP</b> Renderer</li>
        <li>🎯 <b>ControlNet Exporter</b> (Beauty, Depth, Normal, OpenPose)</li>
        <li>✅ <b>20-Rule Diagnostics</b>, Field Locks, <b>Disable/Bypass Hub</b> &amp; Ref Edit</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🦴 Auto-Rig & QA Architecture

```mermaid
flowchart TD
    I["Static Humanoid Mesh"] --> H["1. Single-Human Gate<br/>Prunes floors, lights &amp; props"]
    H --> L["2. Volumetric 26-Pin Scan<br/>+Y Up · +Z Front · +X Left"]
    L --> R["3. 24-Bone Canonical Skinning<br/>Time-sliced Laplacian smoothing"]
    R --> Q["4. Post-Rig &amp; 4-Pose Deformation QA<br/>Weight normalization + auto-repair"]
    Q --> O["5. Live Gizmos · 12 Motions · 30 FPS GLB"]
```

---

## 📦 Format & Engine Matrix

| Layer | Supported Formats & Targets |
| :--- | :--- |
| **3D Loaders** | `FBX` · `GLB` · `GLTF` · `OBJ (+MTL)` · `STL` · `3MF` · `USDZ` · `PLY` · `DAE` · `3DS` · `HTTPS URL` |
| **IBL & Embeds** | `.HDR` · `.EXR` · `Sketchfab` · `Spline` · `Marmoset` (`Fullscreen` / `Backdrop` / `PiP`) |
| **AI Prompt Engines** | `Universal Pro` · `Flux.1 Dev` · `Midjourney v6.1` · `SDXL / Pony` · `Imagen 3` · `ComfyUI JSON` |
| **Ref Edit Engines** | `Flux.1 Kontext` · `GPT-Image` · `Midjourney --cref` · `SDXL ControlNet` · `ComfyUI JSON` |
| **Exports** | `Animated GLB (30 FPS)` · `Human-Only GLB` · `ControlNet Multi-Pass ZIP` · `Shot List TXT` · `CSV` · `.prompto.json` |
| **Storage Vault** | `IndexedDB` · `OPFS` · `Synced Drive Folder (File System Access)` · `Portable Archive (.zip)` · `Universal Vault (.json)` |

---

## 🚀 Quick Start & Shortcuts

```bash
git clone https://github.com/anibarman/Prompto.git && cd Prompto && npx serve .
```

<div align="center">

| Key | Action | Key | Action |
| :---: | :--- | :---: | :--- |
| **`1` – `4`** | Switch Domain | **`Space`** | 360° Turntable |
| **`I`** | Inspector Drawer (50/50 Split) | **`F`** | Stage Pedestal |
| **`Shift + F`** | Whole-App Fullscreen Mode | **`Shift + P`** | Floating 3D Model Pop-Up |
| **`Shift + S`** | Stop All Motion &amp; Active Tasks | **`Shift + D`** | Disable / Bypass Hub |
| **`Ctrl/⌘ + K`** | Command Palette | **`H`** | Cinema Clean HUD |
| **`Ctrl/⌘ + Z / Y`** | Undo / Redo | **`L`** | Lock Active Domain |
| **`Arrows / WASD`** | Orbit &amp; Zoom | **`?`** | Workspace Guide |

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0f172a,100:07090c&height=80&section=footer" width="100%" alt="Prompto Footer" />

</div>