<div align="center">

<img
  src="assets/Prompto.gif"
  alt="Prompto Full-Screen Demo"
  width="100%"
  style="display:block; width:100%; max-width:100%; height:auto; margin:0; padding:0;"
/>

<br />

# Prompto

**3D Character · 24-Bone Auto-Rig · AI Image-to-Pose · 224-Pose Library · 16,013 Outfits & Garments · Camera-Locked Prompt Builder · Image Generation & 4K Upscaling**

<p>
  <a href="https://anibarman.github.io/Prompto/">
    <img src="https://img.shields.io/badge/▶_Launch_Studio-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch Studio" />
  </a>
  <img src="https://img.shields.io/badge/Three.js-r187-0f172a?style=for-the-badge&logo=threedotjs&logoColor=38bdf8" alt="Three.js r187" />
  <img src="https://img.shields.io/badge/Zero_Build-Single_HTML-10b981?style=for-the-badge" alt="Zero Build Single HTML" />
  <img src="https://img.shields.io/badge/Schema-v7-8b5cf6?style=for-the-badge" alt="Schema v7" />
</p>

<p>
  <img src="https://img.shields.io/badge/Auto--Rig-24_Bones_%7C_26_Landmarks-10b981?style=flat-square" alt="24-Bone Auto-Rig" />
  <img src="https://img.shields.io/badge/AI_Image--to--Pose-MediaPipe_33_%E2%86%92_26-06b6d4?style=flat-square" alt="AI Image-to-Pose" />
  <img src="https://img.shields.io/badge/Pose_Library-224_Poses-ec4899?style=flat-square" alt="224-Pose Library" />
  <img src="https://img.shields.io/badge/Wardrobe-16%2C013_Items-f59e0b?style=flat-square" alt="16,013 Wardrobe Items" />
  <img src="https://img.shields.io/badge/Image_Stage-Generate_%7C_4K_Upscale-14b8a6?style=flat-square" alt="Image Generation and 4K Upscale" />
  <img src="https://img.shields.io/badge/3D_Assets-10_Formats_%2B_Public_URL-0ea5e9?style=flat-square" alt="3D Asset Formats" />
  <img src="https://img.shields.io/badge/Prompt_Engines-5_Choices-8b5cf6?style=flat-square" alt="Prompt Engines" />
  <img src="https://img.shields.io/badge/Workspace-50%2F50_%7C_4--View_%7C_Pop--Up-38bdf8?style=flat-square" alt="Adaptive Workspace" />
  <img src="https://img.shields.io/badge/Storage-IndexedDB_%7C_OPFS-6366f1?style=flat-square" alt="Local Storage" />
</p>

</div>

---

## ⚡ Studio Pipeline

```mermaid
flowchart LR
    A["📦 3D Character Assets<br/>FBX · GLB · GLTF · OBJ<br/>10 Formats · Public URL"] --> B["🦴 Auto-Rig & Review<br/>26 Editable Landmarks<br/>26 Pins → 24 Bones"]
    B --> C["🎥 3D Workspace<br/>50/50 Inspector · 4-View<br/>Pop-Up Viewport · 2D Skeleton"]
    P["📷 AI Image-to-Pose<br/>MediaPipe PoseLandmarker<br/>Photo · Video · Multi-View"] --> D["🧍 Pose & Retargeting<br/>224-Pose Library<br/>21-Axis Rig Controls"]
    C --> D
    C --> E["🧠 Prompt Builder<br/>5 Prompt Engines · Negative Prompt<br/>Field Locks & Checks"]
    E --> G["🖼️ Image Stage<br/>Generate · Preview · Regenerate<br/>4K Upscale"]
    G --> H["🗂️ Image History<br/>Local Gallery · Search<br/>View · Download · Delete"]
    C --> F["💾 Local Assets & Export<br/>Character Asset Library<br/>IndexedDB · OPFS"]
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
        <li>✦ <b>Subject configuration</b> for identity, body, face, and hair</li>
        <li>🛡️ <b>Age-safety controls</b> and age-aware configuration</li>
        <li>📏 <b>Body measurements &amp; proportions</b> with unit-aware controls</li>
        <li>🎭 <b>Facial expression &amp; appearance</b> controls</li>
        <li>💇 <b>Hair &amp; skin appearance</b> configuration</li>
        <li>✦ <b>Keyword Auto-Fill</b> to rapidly configure studio parameters</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>2️⃣ Style &amp; Pose</h3>
      <ul>
        <li>👗 <b>16,013 unified outfits &amp; garments</b> in the wardrobe catalogue</li>
        <li>🧵 <b>Wardrobe &amp; tailoring controls</b> for garment details, fit, and styling</li>
        <li>🧍 <b>224-Pose Library</b> with pose configuration and rig controls</li>
        <li>📷 <b>AI Image-to-Pose</b> powered by MediaPipe PoseLandmarker</li>
        <li>🦴 <b>26 editable anatomical landmarks</b> mapped to the 24-bone rig</li>
        <li>📊 <b>Pose retargeting &amp; validation</b> with joint and ground-contact controls</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>3️⃣ Set &amp; Camera</h3>
      <ul>
        <li>🌍 <b>World &amp; environment</b> configuration</li>
        <li>🌪️ <b>Atmosphere &amp; airflow</b> controls</li>
        <li>💡 <b>Lighting &amp; HDR/EXR environment</b> support</li>
        <li>📷 <b>Camera body &amp; lens</b> configuration</li>
        <li>📐 <b>Camera framing &amp; composition</b> controls</li>
        <li>🧭 <b>Camera orbit</b>, turntable, and saved camera views</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>4️⃣ Studio &amp; Rig</h3>
      <ul>
        <li>🦴 <b>24-Bone Auto-Rig</b> with 26 draggable landmark pins</li>
        <li>🧍 <b>21-axis joint controls</b> and articulated 2D skeleton view</li>
        <li>📦 <b>Character Asset Library</b> with local import, preview, activation, and removal</li>
        <li>✨ <b>Camera-Locked Prompt Builder</b> with prompt compilation and negative prompts</li>
        <li>🖼️ <b>Image Generation Stage</b> with full-screen preview and 4K upscaling</li>
        <li>🗂️ <b>Image History</b> and <b>Reference Edit Studio</b></li>
        <li>✦ <b>Pro Studio Suite (10 tools)</b>, workflow automation, and audit tools</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🦴 Auto-Rig & QA Architecture

```mermaid
flowchart TD
    I["Imported Character Mesh"] --> H["1. Character Review<br/>Single-human validation workflow"]
    H --> L["2. Landmark Placement<br/>26 Editable Anatomical Pins<br/>+Y Up · +Z Front · +X Left"]
    L --> R["3. Canonical Skeleton<br/>26 Landmarks → 24 Bones"]
    R --> Q["4. Rig Generation & Review<br/>Skinning · Weight Checks · Deformation Review"]
    Q --> O["5. Joint Controls & Export<br/>21-Axis Rig · Character Asset Workflow"]
```

> [!NOTE]
> The rigging workflow is provisional and should be reviewed before production use. Inspect landmark placement, orientation, skin weights, and deformation quality before relying on an exported rig.

---

## 📷 AI Image-to-Pose & 3D Retargeting

```mermaid
flowchart TD
    S["Reference Photo · Video · Additional View"] --> P1["1. Image Input & Preprocessing"]
    P1 --> P2["2. MediaPipe PoseLandmarker<br/>33 Source Landmarks"]
    P2 --> P3["3. Landmark Mapping<br/>33 → 26 Editable Studio Pins"]
    P3 --> P4["4. Pose Retargeting<br/>21-Axis Controls · 24-Bone Rig"]
    P4 --> P5["5. Review & Apply<br/>3D Character · Prompt Workflow"]
```

> [!NOTE]
> The Image-to-Pose workflow uses the MediaPipe Tasks Vision runtime (`@mediapipe/tasks-vision` 0.10.14). Runtime/model availability and browser hardware can affect processing. Review the detected landmarks and resulting pose before applying them.

---

## 📦 Format & Engine Matrix

| Layer | Supported Formats & Targets |
| :--- | :--- |
| **3D Character Import** | `FBX` · `GLB` · `GLTF` · `OBJ (+MTL)` · `STL` · `3MF` · `USDZ` · `PLY` · `DAE` · `3DS` · Public `HTTPS` URLs |
| **Studio Lighting & IBL** | `.HDR` · `.EXR` · Lighting rigs · Environment presets |
| **Built-In Catalogues** | `16,013 Outfits & Garments` · `224 Poses` |
| **AI Pose Engine** | `MediaPipe PoseLandmarker` · `@mediapipe/tasks-vision 0.10.14` · Photo / Video / Multi-View workflow |
| **Prompt Engines** | `Universal Pro` · `Flux.1 Dev` · `Midjourney v6` · `SDXL / Pony` · `Imagen 3` |
| **Image Stage** | Prompt-to-image workflow · Full-screen preview · Regenerate · `4K` upscale |
| **Reference Editing** | Reference Edit Studio and engine-specific prompt configuration |
| **Pro Studio Suite** | Live Inspector · Prompt Verifier & Diff · Pose & Rig Validator · Anatomy Visualizer · Virtual Photo Studio · Multi-View · Digital Twin · AI Pose Review · Project Diff · Asset Health |
| **Exports & Sharing** | Prompt payload · Prompt & negative prompt · Share Link · TXT Recipe · JSON · ComfyUI API payload |
| **Local Storage** | `IndexedDB` · `OPFS` asset storage and local image history |
| **Security Controls** | Content Security Policy · `frame-src 'none'` · SHA-256 asset integrity checks |

---

## 💾 Character Assets & Local Storage

- Import character models from local files or supported public HTTPS URLs.
- Manage separate **Female** and **Male** character slots.
- Preview, activate, download, and remove saved character assets.
- Store saved assets in the current browser profile using local browser storage (`IndexedDB` and `OPFS`; availability depends on browser support and permissions).

> [!IMPORTANT]
> Local browser storage is specific to the browser profile and device. It is not automatically cloud-synchronised between devices.

---

## 🖼️ Image Stage & History

- Generate an image directly from the current prompt workflow.
- Preview generated images in the stage, including a full-screen view.
- Copy prompt payloads and prompt/negative-prompt text in one click.
- Regenerate images and trigger the available `4K` upscale action.
- Open **Image History** to search, view, download, or delete locally saved images.

> [!NOTE]
> Image generation and reference-edit availability depend on the configured engine/provider and its network access. The single HTML file does not itself guarantee unlimited, free, or provider-independent generation.

---

## 🚀 Quick Start & Shortcuts

### Run locally

```bash
git clone https://github.com/anibarman/Prompto.git
cd Prompto
npx serve .
```

Open the local URL printed by the server. The studio requires a modern browser with JavaScript enabled. **WebGL** is required for the interactive 3D viewport; prompt and schema tools may remain available if WebGL is unavailable.

### Keyboard Shortcuts

| Key | Action | Key | Action |
| :---: | :--- | :---: | :--- |
| **`1–4`** | Switch workspace domain | **`Space`** | 360° Turntable |
| **`I`** | Inspector | **`F`** | Stage Pedestal |
| **`Shift + V`** | Live Prompt Stage | **`Shift + P`** | 3D Model Pop-Up |
| **`Shift + F`** | Fullscreen Mode | **`Shift + S`** | Stop All Motion |
| **`Shift + D`** | Disable / Bypass Hub | **`H`** | Cinema HUD |
| **`Ctrl/⌘ + K`** | Command Palette | **`L`** | Lock Active Domain |
| **`Ctrl/⌘ + Z`** | Undo | **`Ctrl/⌘ + Y`** or **`Shift + Z`** | Redo |
| **`Esc`** | Close Overlay / Return to 3D | **`?`** | Workspace Guide |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0f172a,100:07090c&height=80&section=footer" width="100%" alt="Prompto Footer" />

</div>