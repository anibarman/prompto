<div align="center">

<img
  src="assets/Prompto.gif"
  alt="Prompto Full-Screen Demo"
  width="100%"
  style="display:block; width:100%; max-width:100%; height:auto; margin:0; padding:0;"
/>

<br />

# prompto

**3D Character · 24-Bone Auto-Rig · AI Image-to-Pose · 224-Pose Library · 21-Axis Rig &amp; Orbit · Camera-Locked Prompt Studio**

<p>
  <a href="https://anibarman.github.io/prompto/">
    <img src="https://img.shields.io/badge/▶_Launch_Studio-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch Studio" />
  </a>
  <img src="https://img.shields.io/badge/Three.js-0.187.0-0f172a?style=for-the-badge&logo=threedotjs&logoColor=38bdf8" alt="Three.js 0.187.0" />
  <img src="https://img.shields.io/badge/Zero_Build-Single_HTML-10b981?style=for-the-badge" alt="Zero Build Single HTML" />
  <img src="https://img.shields.io/badge/Schema-v5-8b5cf6?style=for-the-badge" alt="Schema v5" />
</p>

<p>
  <img src="https://img.shields.io/badge/Auto--Rig-24_Bones_%7C_26_Pins-10b981?style=flat-square" alt="24-Bone Auto-Rig" />
  <img src="https://img.shields.io/badge/AI_Image--to--Pose-MediaPipe_33_→_26_Pins-06b6d4?style=flat-square" alt="AI Image-to-Pose" />
  <img src="https://img.shields.io/badge/Poses-224_Library_%7C_21--Axis_Rig-ec4899?style=flat-square" alt="224-Pose Library and 21-Axis Rig" />
  <img src="https://img.shields.io/badge/3D_Formats-10_Loaders_+_HDRI/EXR-0ea5e9?style=flat-square" alt="3D Formats" />
  <img src="https://img.shields.io/badge/AI_Engines-6_Prompt_+_6_RefEdit-8b5cf6?style=flat-square" alt="AI Engines" />
  <img src="https://img.shields.io/badge/Viewport-50%2F50_Split_%7C_Pop--Up_3D_%7C_Fullscreen-38bdf8?style=flat-square" alt="Adaptive Viewport" />
  <img src="https://img.shields.io/badge/Vault-IndexedDB_%7C_OPFS_%7C_Sync_Folder_%7C_ZIP-f59e0b?style=flat-square" alt="Vault Storage" />
</p>

</div>

---

## ⚡ Studio Pipeline

```mermaid
flowchart LR
    A["📦 3D Assets & IBL<br/>FBX · GLB · OBJ · STL<br/>USDZ · HDR/EXR · Embeds"] --> B["🦴 Auto-Rig & QA<br/>Single-Human Gate<br/>26 Pins → 24 Bones"]
    B --> C["🎥 WebGL Stage<br/>50/50 Split · Pop-Up 3D<br/>Orbit Compass · Morphs"]
    P["📷 AI Image-to-Pose<br/>MediaPipe PoseLandmarker<br/>Photo · Video · Multi-View"] --> D["🧍 Pose & Kinematics<br/>224-Pose Library · A/B Blend<br/>21-Axis Rig · 4 Cam Slots"]
    C --> D
    C --> E["🧠 Prompt & Ref Edit<br/>7 Switches · Field Locks<br/>6 Prompt + 6 RefEdit Engines"]
    C --> F["💾 Vault & Export<br/>Human-Only GLB · AI Pose JSON<br/>IndexedDB · Sync Folder · ZIP"]
```

---

## 🧭 6-Step Guided Workflow

```mermaid
graph LR
    S1(("1<br/>Assets")) --> S2(("2<br/>Subject")) --> S3(("3<br/>Style")) --> S4(("4<br/>Pose")) --> S5(("5<br/>Frame")) --> S6(("6<br/>Prompt"))
```

---

## 🎛️ 4 Workspace Domains

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>1️⃣ Subject</h3>
      <ul>
        <li>✦ <b>Keyword Auto-Configure (NLP)</b> across all domains</li>
        <li>📏 <b>cm/kg ↔ in/lbs</b> live measurements &amp; cup auto-sync</li>
        <li>🎭 <b>Live Morph Target Studio</b> (ARKit / VRM + FACS presets)</li>
        <li>👁️ <b>Micro-Acting</b> (gaze, mouth &amp; brow nuances) + Hair Length</li>
        <li>🛡️ <b>Age-Safety Gates</b> (Child / Teen / Adult)</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>2️⃣ Style &amp; Pose</h3>
      <ul>
        <li>👗 <b>8-Domain Wardrobe</b> + Smart Auto-Tailor &amp; Capsule Ensembles</li>
        <li>🧍 <b>224-Pose Library</b> (16 categories) + Weighted A/B Pose Blender</li>
        <li>✋ <b>18 L/R Hand Gestures</b> + 4 Anatomical Layer Locks</li>
        <li>💾 <b>Custom Pose Library</b> (<code>.json</code> Pose Packs + AI Pose Saves)</li>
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
        <li>🦴 <b>21-Axis Full-Body Joint Kinematics</b> + Live L/R Symmetry Sync</li>
        <li>📷 <b>AI Image-to-Pose &amp; 3D Retargeting</b> (MediaPipe · Photo/Video · 26 Editable Landmarks)</li>
        <li>🧭 <b>360° Orbit Compass</b> + 4 Camera Memory Slots &amp; Path Sweep</li>
        <li>🎯 <b>Camera-Locked Prompt Builder</b> (7 Switches + Smart Negative) &amp; <b>Ref Edit Studio</b></li>
        <li>✅ <b>20-Rule Diagnostics</b>, Field Locks, <b>Disable/Bypass Hub</b> &amp; Audit Suite</li>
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
    L --> R["3. 24-Bone Canonical Skinning<br/>Time-sliced seam-aware Laplacian smoothing"]
    R --> Q["4. Post-Rig &amp; 4-Pose Deformation QA<br/>Weight normalization + auto-repair"]
    Q --> O["5. Live 21-Axis Retarget · Human-Only GLB"]
```

---

## 📷 AI Image-to-Pose & 3D Retargeting

```mermaid
flowchart TD
    S["Photo · Secondary View · Video Frame"] --> P1["1. Image Preprocessor &amp; MediaPipe Engine<br/>EXIF-Safe Resize · Auto-Contrast · Lite / Full / Heavy (WebGL GPU → CPU)"]
    P1 --> P2["2. LandmarkMapper26 &amp; Multi-View Fusion<br/>MediaPipe 33 → 26 Landmarks · Editable 2D Overlay &amp; Z-Depth Nudge"]
    P2 --> P3["3. Pose Retargeting Engine<br/>21-Axis + 24-Bone IK/FK · Direct 3D Bone Match · ROM Clamp · Floor-Ground Lock"]
    P3 --> P4["4. Analytics, Camera Alignment &amp; Validation<br/>Similarity Scoring · Auto-Fit Full-Body Cam · Deterministic Validation Suite"]
    P4 --> P5["5. Apply to 3D Rig · Sync Prompt Builder · Save to Library / Export JSON"]
```

---

## 📦 Format & Engine Matrix

| Layer | Supported Formats &amp; Targets |
| :--- | :--- |
| **3D Loaders** | `FBX` · `GLB` · `GLTF` · `OBJ (+MTL)` · `STL` · `3MF` · `USDZ` · `PLY` · `DAE` · `3DS` · `HTTPS URL` |
| **IBL &amp; Embeds** | `.HDR` · `.EXR` · `Sketchfab` · `Spline` · `Marmoset` (`Interactive` / `Behind 3D` / `PiP`) |
| **AI Pose Engine** | `MediaPipe PoseLandmarker` (`@mediapipe/tasks-vision 0.10.14` · `Lite` / `Full` / `Heavy` · WebGL GPU → CPU · Photo, Multi-View &amp; Video) |
| **AI Prompt Engines** | `Universal Pro` · `Flux.1 Dev` · `Midjourney v6` · `SDXL / Pony` · `Imagen 3` · `ComfyUI JSON` |
| **Ref Edit Engines** | `Universal Pro` · `Flux.1 Kontext` · `GPT-Image / Nano` · `Midjourney --cref` · `SDXL ControlNet` · `ComfyUI JSON` |
| **Exports** | `Human-Only GLB` · `AI Pose JSON` · `Prompt & Look Recipe TXT` · `ComfyUI API JSON` · `Pose Pack JSON` · `21-Axis Rig Profile JSON` |
| **Storage Vault** | `IndexedDB` · `OPFS` · `Synced Drive Folder (File System Access)` · `Portable Archive (.zip)` · `Universal Vault (.json)` |

---

## 🚀 Quick Start & Shortcuts

```bash
git clone https://github.com/anibarman/prompto.git && cd prompto && npx serve .
```

<div align="center">

| Key | Action | Key | Action |
| :---: | :--- | :---: | :--- |
| **`1` – `4`** | Switch Domain | **`Space`** | 360° Turntable |
| **`I`** | Inspector Drawer (50/50 Split) | **`F`** | Stage Pedestal |
| **`Shift + F`** | Whole-App Fullscreen Mode | **`Shift + P`** | Floating 3D Model Pop-Up |
| **`Shift + S`** | Stop All Motion &amp; Active Tasks | **`Shift + D`** | Disable / Bypass Hub |
| **`Ctrl/⌘ + K`** | Command Palette (incl. AI Pose) | **`H`** | Cinema Clean HUD |
| **`Ctrl/⌘ + Z / Y`** | Undo / Redo | **`L`** | Lock Active Domain |
| **`Arrows / WASD`** | Orbit &amp; Zoom | **`?`** | Workspace Guide |

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0f172a,100:07090c&height=80&section=footer" width="100%" alt="Prompto Footer" />

</div>