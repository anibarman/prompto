<div align="center">

<img
  src="assets/Prompto.gif"
  alt="Prompto Full-Screen Demo"
  width="100%"
  style="display:block; width:100%; max-width:100%; height:auto; margin:0; padding:0;"
/>

<br />

# prompto

**3D Character · 24-Bone Auto-Rig · AI Image-to-Pose · 559-Pose Library · 16,013 Outfits · Camera-Locked Prompt Builder · 1-Click 4K Image Generation**

<p>
  <a href="https://anibarman.github.io/Prompto/">
    <img src="https://img.shields.io/badge/▶_Launch_Studio-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch Studio" />
  </a>
  <img src="https://img.shields.io/badge/Three.js-0.187.0-0f172a?style=for-the-badge&logo=threedotjs&logoColor=38bdf8" alt="Three.js 0.187.0" />
  <img src="https://img.shields.io/badge/Zero_Build-Single_HTML-10b981?style=for-the-badge" alt="Zero Build Single HTML" />
  <img src="https://img.shields.io/badge/Schema-v7-8b5cf6?style=for-the-badge" alt="Schema v7" />
</p>

<p>
  <img src="https://img.shields.io/badge/Auto--Rig-24_Bones_%7C_26_Pins-10b981?style=flat-square" alt="24-Bone Auto-Rig" />
  <img src="https://img.shields.io/badge/AI_Image--to--Pose-MediaPipe_33_→_26_Pins-06b6d4?style=flat-square" alt="AI Image-to-Pose" />
  <img src="https://img.shields.io/badge/Poses-559_Library_%7C_21--Axis_Rig-ec4899?style=flat-square" alt="559-Pose Library and 21-Axis Rig" />
  <img src="https://img.shields.io/badge/Catalogs-16%2C013_Outfits_%7C_1%2C900+_Presets-f59e0b?style=flat-square" alt="Unified Catalogs" />
  <img src="https://img.shields.io/badge/Image_Gen-1--Click_No_Key_%7C_4K_Upscale-14b8a6?style=flat-square" alt="1-Click Image Generation and 4K Upscale" />
  <img src="https://img.shields.io/badge/3D_Formats-10_Loaders_+_HDRI/EXR-0ea5e9?style=flat-square" alt="3D Formats" />
  <img src="https://img.shields.io/badge/AI_Engines-6_Prompt_+_6_RefEdit-8b5cf6?style=flat-square" alt="AI Engines" />
  <img src="https://img.shields.io/badge/Viewport-50%2F50_Split_%7C_Pop--Up_3D_%7C_Image_Stage-38bdf8?style=flat-square" alt="Adaptive Viewport" />
  <img src="https://img.shields.io/badge/Storage-IndexedDB_%7C_Image_History_%7C_OPFS-6366f1?style=flat-square" alt="Local Storage" />
</p>

</div>

---

## ⚡ Studio Pipeline

```mermaid
flowchart LR
    A["📦 3D Assets & IBL<br/>FBX · GLB · OBJ · STL<br/>USDZ · Public URL · HDR/EXR"] --> B["🦴 Auto-Rig & QA<br/>Single-Human Gate<br/>26 Pins → 24 Bones"]
    B --> C["🎥 WebGL Stage<br/>50/50 Split · Pop-Up 3D<br/>4-View · 2D Skeleton · Live Prompt"]
    P["📷 AI Image-to-Pose<br/>MediaPipe PoseLandmarker<br/>Photo · Video · Multi-View"] --> D["🧍 Pose & Kinematics<br/>559-Pose Library · A/B Blend<br/>21-Axis Rig · 4 Cam Slots"]
    C --> D
    C --> E["🧠 Prompt & Ref Edit<br/>7 Switches · Locks & Bypass<br/>6 Prompt + 6 RefEdit Engines"]
    E --> G["🖼️ 1-Click Image & 4K Stage<br/>Zero API Key · Full-Screen Preview<br/>One-Tap 4K · Clean Watermark-Free"]
    G --> H["🗂️ Image History<br/>IndexedDB Gallery · Search<br/>View Above · Download · Delete"]
    C --> F["💾 Local Storage & Export<br/>Human-Only GLB · AI Pose JSON<br/>IndexedDB + OPFS Auto-Mirror"]
```

---

## 🧭 7-Step Guided Workflow

```mermaid
graph LR
    S0(("0<br/>Assets")) --> S1(("1<br/>Subject")) --> S2(("2<br/>Wardrobe")) --> S3(("3<br/>Pose")) --> S4(("4<br/>World")) --> S5(("5<br/>Light & Lens")) --> S6(("6<br/>Prompt & Image"))
```

---

## 🎛️ 4 Workspace Domains

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>1️⃣ Subject</h3>
      <ul>
        <li>✦ <b>Keyword Auto-Configure (NLP)</b> across all domains</li>
        <li>🛡️ <b>0–100 Lifespan Age-Safety Engine</b> (Infant / Toddler / Child / Teen / Adult / Senior / Elder) with Auto-Arrange</li>
        <li>📏 <b>cm/kg ↔ in/lbs</b> live scrollable measurements, parametric proportions &amp; cup auto-sync</li>
        <li>🎭 <b>Visual Expressions (150)</b> &amp; <b>Micro-Acting Studio</b> (gaze, mouth &amp; brow nuances)</li>
        <li>💇 <b>Visual Hairstyles (600)</b> + Exact Strand Length, Volume, Shine &amp; Skin Tone/Undertone/Finish</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>2️⃣ Style &amp; Pose</h3>
      <ul>
        <li>👗 <b>16,013 Unified Outfits &amp; Garments</b> (8-Domain Hub, 10K Catalogue, 5,000 Single Pieces, Capsule Ensembles &amp; Smart Auto-Tailor)</li>
        <li>🧵 <b>240 Fabrics</b>, <b>240 Footwear</b>, <b>560 Accessories</b> &amp; full tailoring/construction controls</li>
        <li>🧍 <b>559-Pose Library</b> (24 categories) + Weighted A/B Pose Blender, 4 Layer Locks &amp; Custom Pose Saves</li>
        <li>📷 <b>AI Image-to-Pose &amp; 3D Retargeting</b> (MediaPipe · Photo/Video/Multi-View · 26 Editable Landmarks)</li>
        <li>📊 <b>CoG &amp; Joint ROM Telemetry</b> + Full-Screen / X-Ray 2D Articulated Skeleton Stage</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>3️⃣ Set &amp; Camera</h3>
      <ul>
        <li>🌍 <b>47 World Locations</b> + <b>140 Visual 3D Environments</b> &amp; 1-Click Auto-Harmonize</li>
        <li>🌪️ <b>36 Atmospheres</b> + Airflow Estimate &amp; Wind Vector Physics (<code>m/s</code> &amp; <code>Pa</code>)</li>
        <li>💡 <b>120 Visual Lighting Rigs</b> + <b>.HDR / .EXR IBL Loader</b> &amp; 2048px Contact Shadows</li>
        <li>📷 <b>72 Virtual Camera Presets</b> &amp; Optical Exposure (Body, Lens, f/, Shutter, ISO, EV, Kelvin, DoF)</li>
        <li>📐 <b>Safe-Frame Passepartout</b> (Rule of Thirds / Golden Ratio / Crosshair · incl. 21:9)</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>4️⃣ Studio &amp; Rig</h3>
      <ul>
        <li>🦴 <b>21-Axis Full-Body Joint Kinematics</b> + L/R Mirror/Stride Sync &amp; Floor Ground Lock</li>
        <li>🧭 <b>360° Spherical Orbit Compass</b> + 4 Camera Memory Slots &amp; Smooth Path Sweep</li>
        <li>📦 <b>Unified Character Models &amp; Saved Asset Library</b> (10 3D Formats + Local IndexedDB/OPFS)</li>
        <li>✨ <b>Camera-Locked Prompt Builder + 1-Click Image &amp; 4K Stage</b> (Zero API Key · Full-Screen Preview Above · One-Tap <code>4K</code> · Watermark &amp; Banner Filter)</li>
        <li>🖼️ <b>Dedicated Image History Section</b> (Searchable Local Gallery · View Above · Download · Delete) + <b>Reference Edit Studio</b></li>
        <li>✦ <b>Pro Studio Suite (10 Tools)</b>, <b>20-Rule Diagnostics</b>, Field Locks, <b>Non-Destructive Disable/Bypass Hub</b> &amp; Audit Suite</li>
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
| **Studio Lighting &amp; IBL** | `.HDR` · `.EXR` · `120 Lighting Rigs` · `140 3D Environment Presets` · `72 Camera Presets` |
| **Built-In Catalogs** | `16,013 Outfits & Garments` · `559 Poses` · `600 Hairstyles` · `560 Accessories` · `240 Fabrics` · `240 Footwear` · `150 Expressions` |
| **Image Stage &amp; 4K** | `1-Click Prompt-to-Image (No API Key)` · `Full-Screen Above-Stage Preview (WebGL Auto-Pause)` · `One-Tap 4K Upscale (3840px)` · `Auto Watermark & Limit-Card Filter` · `Dedicated Image History` |
| **Pro Studio Suite** | `Live Inspector` · `Prompt Verifier & Diff` · `Pose & Rig Validator` · `3D Anatomy Visualizer` · `Virtual Photo Studio` · `4-View Multi-View` · `Digital Twin` · `AI Pose Review` · `Project Diff` · `Asset Health` |
| **AI Pose Engine** | `MediaPipe PoseLandmarker` (`@mediapipe/tasks-vision 0.10.14` · `Lite` / `Full` / `Heavy` · WebGL GPU → CPU · Photo, Multi-View &amp; Video) |
| **AI Prompt Engines** | `Universal Pro` · `Flux.1 Dev` · `Midjourney v6` · `SDXL / Pony` · `Imagen 3` · `ComfyUI JSON` |
| **Ref Edit Engines** | `Universal Pro` · `Flux.1 Kontext` · `GPT-Image / Nano` · `Midjourney --cref` · `SDXL ControlNet` · `ComfyUI JSON` |
| **Exports** | `Generated PNG / 4K JPG` · `Human-Only GLB` · `AI Pose JSON` · `Prompt & Look Recipe TXT` · `ComfyUI API JSON` · `Pose Pack JSON` · `21-Axis Rig Profile JSON` |
| **Local Storage &amp; Security** | `IndexedDB (3D Assets + Image History)` · `OPFS Auto-Mirror` · `SHA-256 Script CSP` · `frame-src 'none'` |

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
| **`Shift + V`** | Live Prompt Stage (Pause WebGL) | **`Shift + P`** | Floating 3D Model Pop-Up |
| **`Shift + F`** | Whole-App Fullscreen Mode | **`Shift + S`** | Stop All Motion &amp; Active Tasks |
| **`Shift + D`** | Disable / Bypass Hub | **`H`** | Cinema Clean HUD |
| **`Ctrl/⌘ + K`** | Command Palette (incl. AI Pose) | **`L`** | Lock Active Domain |
| **`Ctrl/⌘ + Z / Y`** | Undo / Redo (`Shift + Z` Redo) | **`Esc`** | Close Overlay / Return to 3D |
| **`Arrows / WASD`** | Orbit &amp; Zoom | **`?`** | Workspace Guide |

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0f172a,100:07090c&height=80&section=footer" width="100%" alt="Prompto Footer" />

</div>
