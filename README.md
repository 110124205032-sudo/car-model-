# Tesla Cybertruck — 3D Studio Build (Three.js)

A single-file interactive 3D studio viewer of the Tesla Cybertruck built with **Three.js** (`v0.160.0` via CDN), featuring blueprint-accurate faceted geometry, a detailed cabin interior, watertight wheel wells and chassis, procedural brushed stainless-steel PBR materials, and studio softbox lighting.

---

## How to Run Locally

Because the file uses `<script type="module">` and an import map, serve the folder over a local HTTP server rather than opening it via `file://`.

### Option 1: Node.js (zero dependencies)
```powershell
node -e "const http=require('http'),fs=require('fs'),path=require('path');http.createServer((req,res)=>{const p=req.url==='/'?'/gemini-code-1796917012240.html':req.url.split('?')[0];fs.readFile(path.join(process.cwd(),p),(e,d)=>{if(e){res.writeHead(404);res.end('Not found');return;}res.writeHead(200,{'Content-Type':'text/html; charset=utf-8'});res.end(d);});}).listen(8080,'127.0.0.1',()=>console.log('http://127.0.0.1:8080'));"
```
Then open **http://127.0.0.1:8080** in your browser.

### Option 2: Python
```bash
python -m http.server 8080
```
Then open **http://127.0.0.1:8080/gemini-code-1796917012240.html**.

---

## Controls
- **Drag:** Orbit around the vehicle
- **Scroll / Pinch:** Zoom in and out
- **Auto-Turn:** Toggle slow studio turntable rotation
- **Reset View:** Return to the default front three-quarter studio camera

---

## How to Build This Project (ChatGPT Prompts + Gemini Base Code)

This project was built using a **two-stage AI workflow**:
1. **Prompt Engineering with ChatGPT:** Crafting clear, constraint-driven architectural and visual refinement prompts based on blueprint and photo references.
2. **Base Code & Iterative Refinement with Gemini:** Generating the complete, self-contained Three.js HTML application and iterating on geometry, watertightness, and PBR materials.

### Step 1: Generate the Complete Base Code (Gemini)
Use the base specification prompt to generate a single-file Three.js app with `OrbitControls`, exact vehicle dimensions (`SPEC`), faceted `BufferGeometry` body panels, wheels, studio environment, and HUD controls:

> *"Create a complete single-file HTML/Three.js 3D Studio viewer of a Tesla Cybertruck using Three.js from CDN. Include exact vehicle dimensions, faceted stainless-steel exoskeleton panels, sloped windshield, slatted tonneau cover, 7-spoke wheels, studio softbox environment with PMREM, soft ground shadows, OrbitControls with drag/zoom/auto-turn/reset, and a minimal floating HUD."*

### Step 2: Refine Side View & Interior (ChatGPT Prompt -> Gemini)
Attach a side-profile reference image and prompt for targeted fixes while preserving existing features:

> *"Improve the current HTML model using the attached photo as the main reference. Keep the existing controls and features. Focus only on these changes: interior and side view. Preserve the parts that already look correct. Return the complete updated HTML file."*

### Step 3: Align Proportions to the Blueprint (ChatGPT Prompt -> Gemini)
Attach a 4-view orthographic blueprint (side, top, front, rear) and align `SPEC`, overhangs, wheelbase, track width, and silhouette:

> *"Use the attached car blueprint as the source of truth for the vehicle's shape, proportions, and visible details. Compare side, front, rear, and top views, align relative measurements consistently across views, and preserve all working controls, lighting, and shadows."*

### Step 4: Watertightness & Solid Cabin Audit (ChatGPT Prompt -> Gemini)
Eliminate hollow gaps, back-face culling, and floating window edges:

> *"Audit and fix every hollow gap, missing face, and see-through space so the vehicle is 100% solid and watertight from every angle: enclose all 4 wheel wells (#141618), add a solid inner chassis core, seal bumper/fender/rocker joints, close rim barrels with brake backing plates, tuck side window glass into beltline weatherstrip channels, and build full-height opaque interior door cards (#1E2023) with DoubleSide materials."*

### Step 5: Brushed Stainless-Steel PBR Material & Lighting Polish (ChatGPT Prompt -> Gemini)
Tune the surface finish without altering geometry:

> *"Improve only the Cybertruck's exterior material and lighting to give it a realistic brushed stainless-steel metallic look. Use a cool silver-gray base with subtle brushed-metal variation (procedural roughness + bump maps) and soft reflections from diffused studio softboxes, keeping sharp panel angles distinct without looking like flat gray, plastic, or chrome."*
