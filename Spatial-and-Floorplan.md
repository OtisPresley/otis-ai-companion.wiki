# 🗺️ Spatial Topology & Vector Floor Plan Engine

Otis AI Companion includes a topological spatial engine and a multimodal video walkthrough pipeline that turns smartphone video into an architectural, interactive vector SVG floor plan.

---

## 🧭 Spatial Adjacency Graph

Traditional smart home platforms treat rooms as isolated metadata tags. Otis AI models your home as an **undirected adjacency graph** where nodes represent physical areas and edges represent physical pathways (doors, open transitions, hallways, staircases).

<p align="center">
  <img alt="Spatial Adjacency Graph" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/spatial-adjacency-graph.png" width="850" />
</p>

### Key Graph Capabilities:
* **Breadth-First Search (BFS) Pathfinding**: Determines the exact transit path between any two rooms in your home.
* **Contextual Pathway Lighting**: If presence is detected in the `Foyer` and the next intended destination is the `Kitchen`, Otis can illuminate the connecting `Hallway` low-intensity courtesy lights automatically.
* **Spatial Services**:
  - `otis_ai.get_spatial_map`: Retrieves all registered room nodes, transition types, and connection pairs.
  - `otis_ai.update_spatial_map`: Connects or disconnects rooms programmatically.

---

## 🎥 Walkthrough Video-to-FloorPlan Pipeline

Instead of manually drawing SVG vectors or aligning complex CAD files, Otis AI creates your floor plan through multimodal video analysis:

<p align="center">
  <img alt="Walkthrough Video-to-FloorPlan Pipeline" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/walkthrough-pipeline.png" width="850" />
</p>

### 🎬 Multi-Clip Sequential Processing:
Otis AI supports multi-clip video walkthrough ingestion. If your home walkthrough is recorded in several sequential video files (e.g. `ground_floor.mp4`, `upstairs.mp4`, `outdoor_patio.mp4`):
* Select and upload all video files simultaneously in a single batch.
* Otis AI extracts audio tracks sequentially with FFmpeg, concatenates spoken audio segments with continuous timestamp offsets, and transcribes room transition sequences across all clips as a single unified architectural narrative.

> [!NOTE]
> **📸 Screenshot Placeholder — Otis AI extracts audio tracks sequentially with FFmpeg, concatenates spoken audi**  
> *Replace with an updated v0.4.0 screenshot of this view.*

---

## 📱 How to Record Your Walkthrough

To ensure high-accuracy layout synthesis:

1. **Continuous Video**: Record a continuous, steady video walking through your home. (You can also select and upload multiple video clips in a single batch).
2. **Call Out Room Names**: As you cross doorways or transition zones, speak the room name clearly out loud (e.g. *"Entering the Foyer... moving into the Kitchen... stepping out to the Backyard Deck"*).
3. **Pacing**: Walk at a natural, steady pace. Pause for 1–2 seconds at central room thresholds.
4. **Supported Formats**: `.mp4`, `.mov`, `.webm`.

---

## 📤 Uploading Walkthrough Videos

1. Open the **Otis AI** dashboard at `/otis-ai` (or your custom card).
2. Switch to the **Floor Plan** tab.
3. If no walkthrough has been processed, click **Upload Walkthrough**.
4. Drag and drop your video file(s) into the modal window.

> [!NOTE]
> **📸 Screenshot Placeholder — 4. Drag and drop your video file(s) into the modal window.**  
> *Replace with an updated v0.4.0 screenshot of this view.*

5. *(Optional)* Provide a spoken room order override if you wish to enforce an explicit sequence.
6. Click **Process Walkthrough**.
7. Live progress badges indicate:
   - `Uploading video batch...`
   - `Extracting audio with FFmpeg...`
   - `Transcribing room transitions with Gemini...`
   - `Generating contiguous vector SVG with architectural symbols...`
   - `Floor plan updated successfully!`

> [!NOTE]
> **📸 Screenshot Placeholder — `Floor plan updated successfully!`**  
> *Replace with an updated v0.4.0 screenshot of this view.*

> [!TIP]
> **Private Media Security & Disk Space Conservation**  
> Otis AI stores floor plan SVGs and walkthrough uploads privately under `/config/.storage/otis_ai/media` (served exclusively via authenticated `/api/otis_ai/media/{filename}` routes, never under public `/config/www/`) and automatically purges intermediate video/audio files once transcription and SVG compilation are completed.

---

## 📐 Architectural SVG Layout Engine & CAD Symbols

The floor plan layout engine organizes your home into unified, contiguous architectural zones with native CAD-grade detailing:

### 1. Architectural Door Swing Orientation Arcs
* Automatically detects door transitions connecting rooms and renders standardized 90-degree dashed door swing arcs (`class="door-swing" stroke-dasharray="3,3"`).
* Directional arc math calculates hinge anchors and clearance radius based on wall orientation and room entry trajectory.

### 2. Exterior Window Symbol Synthesis
* Identifies perimeter walls facing exterior outdoor zones and synthesizes architectural double-line window markers (`class="window-exterior"`).
* Accurately distinguishes between interior partition doorways and exterior fenestration.

### 3. Ground / Main Floor & Open-Concept Great Room
* **Great Room Architecture**: Models modern open floor plans by grouping the **Living Area**, **Kitchen**, and **Breakfast Nook** inside a single shared architectural boundary with interior partition cuts rather than isolated boxes.
* **Shared Walls**: Adjacent rooms snap to shared boundary walls, preserving physical door cuts and room scale.

### 4. Multi-Floor Views & Staircase Markers
* **Upper Level Suites**: Secondary floor bedrooms, guest suites, offices, and bonus rooms render in an aligned, secondary zone with directional staircase links (`Back Stairs UP ↗ / DN ↙`).
* **Floor Plan Tabs**: The Lovelace viewer lets you isolate views using zone pills:
  - `All Floors`
  - `Ground & Outdoor`
  - `Upper Level`
  - `Outdoor Only`

### 5. Outdoor & Perimeter Zone
* **Driveway & Front Entry**: Aligns with front perimeter access points.
* **Backyard Deck, Patio & Pool**: Stylized water basin styling for pools and spas with perimeter lighting badges.

> [!NOTE]
> **📸 Screenshot Placeholder — Backyard Deck, Patio & Pool**  
> *Replace with an updated v0.4.0 screenshot of this view.*

---

## 🎛️ Interactive SVG & Lovelace YAML Export

> [!NOTE]
> **📸 Screenshot Placeholder — 🎛️ Interactive SVG & Lovelace YAML Export**  
> *Replace with an updated v0.4.0 screenshot of this view.* 

The generated SVG is fully interactive:
* **Interactive Badges**: Light and switch entities rendered as clickable glowing badges. Tapping a badge toggles the physical entity immediately.
* **Room Inspection Drawers**: Clicking any room boundary opens an inspection drawer showing all active devices, sensors, temperature readings, and occupancy states for that area.

> [!NOTE]
> **📸 Screenshot Placeholder — Room Inspection Drawers**  
> *Replace with an updated v0.4.0 screenshot of this view.*

* **Copy Lovelace YAML**: Click the **Lovelace YAML** button in the card toolbar to copy a ready-to-paste `picture-elements` card definition for any custom dashboard.

---

## 🛠️ Phase 4: Visual Canvas Editor & Boundary Adjuster

In addition to automated video walkthrough compilation, Otis AI includes a real-time, interactive **Canvas Editor**:

* **Floor Plan Studio View**: Dedicated subview (`/otis-ai/floorplan` and `/command-center/floorplan`) configured in full-width panel mode with Home Assistant's native **`picture-elements`** card:
  - **Authenticated Vector Blueprint Rendering**: Blueprints are served via authenticated `HomeAssistantView` routes (`/api/otis_ai/media/otis_floorplan.svg?v={mtime}`) with standard XML headers for reliable WebKit and Chromium rendering.
  - **Clickable Room Labels**: Styled room title labels navigate instantly to dedicated room subviews (`/{dashboard_url}/area_{slug}`).
  - **Live State Badges & Toggles**: Interactive light toggles (`state-icon`), outlet/switch toggles (`state-icon`), and climate badges (`state-badge`) placed over each room on the blueprint for full household control without exposing admin tools.
* **Zero-Drift Dynamic Pin Tracking & Matrix Transforms**:
  - Device pins and interactive badges calculate their visual positioning via native SVG Current Transformation Matrix (`getScreenCTM().inverse()`) transforms.
  - A dual `ResizeObserver` monitors both the outer Lovelace card container and the inner SVG canvas element. When window dimensions shift, tablets rotate between portrait/landscape, or panels collapse, the matrix recalculates instantly—ensuring device pins remain pixel-locked to their exact architectural room locations without coordinate drift.
* **Native `ha-state-icon` Badges**:
  - Device pins render using Home Assistant's native `<ha-state-icon>` components rather than static SVGs or emoji text.
  - Automatically inherit live state colors (e.g. glowing amber/yellow for active lights, theme-accented toggles for switches) and respect custom entity icon overrides.
* **Live Drag-and-Drop Pin Repositioning (Admin / Owner Only)**:
  - Restricted to Home Assistant Admins and Owners (`is_admin` / `is_owner`). Normal users have a clean, read-only viewing and control surface.
  - Click **✏️ Edit Floor Plan** in the card toolbar (or toggle dashboard edit mode).
  - Drag any device pin/badge across the vector SVG. Coordinates calculate in real time using inverted SVG CTM matrix transforms.
  - A live HUD display (`📐 Pointer: X, Y`) monitors exact pixel coordinates.
* **Inspect, Fine-Tune & Remove Pins**:
  - Click on any pin while in Edit Mode to open the **Entity Pin Inspector Modal**.
  - Review friendly name, entity ID, domain, and current state.
  - Nudge coordinates numerically (`X` and `Y` in pixels) or click **`🗑️ Remove Pin`** to delete the entity from the floor plan canvas.
* **Area Boundary Resizing & Magnetic Adjustments**:
  - Click any room boundary to reveal interactive 8-point resize handles (`nw`, `n`, `ne`, `e`, `se`, `s`, `sw`, `w`).
  - Drag handles to expand, shrink, or shape room footprints.
  - Use the built-in **Boundary Inspector** to bind the SVG polygon directly to any registered Home Assistant `area_id` or adjust dimensions numerically.
* **Add Device Pins Grouped by Room & Smart Geometric Centering**:
  - Click **➕ Add Entity** in the editor toolbar.
  - Entities from the entire Home Assistant instance are grouped naturally by **Room** (with contextual room emojis and device counts), with an Unassigned group for standalone or new hardware.
  - Use the real-time search bar to filter devices across room names, friendly names, domains, or entity IDs.
  - **Smart Room Centering**: Clicking any device resolves its registered `area_id`, locates that room's architectural `<rect>` bounds within the SVG canvas, and drops the pin directly in the geometric center of the room (`rx + rw/2, ry + rh/2`) rather than dumping at an arbitrary default coordinate.
* **Conversational Assist & Voice Pinning**:
  - Control floor plan device pins using natural language voice or text through Assist and the Co-Pilot chat:
    - *"Pin chandelier to dining room on the floorplan"*
    - *"Pin patio lights to backyard"*
    - *"Pin light.desk at 450, 320"*
    - *"Unpin light.desk from floorplan"*
  - Intercepted directly by `OtisAIConversationAgent`, automatically parsing entity and area references and computing room center bounds with anti-stacking offsets.
* **Programmatic Floor Plan Pinning Services**:
  - `otis_ai.pin_floorplan_entity`: Add or relocate entity badges programmatically by area name or canvas coordinates (`x, y`).
  - `otis_ai.unpin_floorplan_entity`: Remove device pins from the SVG and persistent layout.
* **Persistent Layout Storage**:
  - Click **💾 Save Changes** to invoke `otis_ai.update_floorplan_layout`, updating the SVG markup on disk and syncing metadata to `spatial_graph.json` and storage.

---

### Multi-Floor 3D Isometric View & Architectural Layering (v0.1.19)

Otis AI Companion v0.1.19 introduces native **Multi-Floor 3D Isometric Projection**, converting 2D architectural boundaries into stacked axonometric layers:

* **2.5D Axonometric Projection**:
  - $30^\circ$ isometric projection angle computes 3D coordinates $(iso\_x, iso\_y)$ from 2D room boundaries $(x, y, w, h)$.
  - Ground Floor and Outdoor Perimeter render at baseline elevation ($z = 0\text{px}$, Outdoor slab recessed at $z = -6\text{px}$).
  - Upper Level floor slab suspends directly above ($z = +320\text{px}$), physically aligned with the building exterior envelope.
* **Architectural Stacking & Depth Facets**:
  - 3D floor slabs feature extruded South-facing and East-facing depth facets ($T = 12\text{px}$) with ambient drop shadows, simulating solid architectural floor plates.
  - Multi-floor structural risers: Translucent dashed corner columns link Ground Level to Upper Level at building corners.
  - Isometric staircase riser: An isometric zigzag path connects the Mudroom back stairs on Floor 1 up to the Gym landing on Floor 2.
* **Dual-Mode & Standalone 3D SVGs**:
  - Generates both dual-layer `otis_floorplan.svg` (embedding `#view-mode-2d` and `#view-mode-3d`) and standalone `otis_floorplan_3d.svg` (3D active by default, viewBox `0 0 1300 1080`).
* **Lovelace Companion Card 2D/3D Switcher**:
  - Toolbar selector (`📐 2D` vs `🧊 3D`) toggles view mode with instant memory retention in `localStorage`.
  - Zone filtering ("All Floors", "Ground & Outdoor", "Upper Level", "Outdoor Only") dynamically isolates floor slabs and re-frames the camera viewBox.
  - Interactive HTML pin overlay projects device badges onto 3D room centers using SVG Current Transformation Matrix transformations.

---

### Interactive Floorplan 3D Orbit & Pitch Controls (v0.1.25)

Otis AI Companion v0.1.25 enhances the 3D Floor Plan engine with full **User-Controlled 3D Isometric Orbit, Pitch Incline, and Zero-Drift Pin Locking**:

* **Dynamic Camera Orbit ($0^\circ \dots 360^\circ$) & Pitch Incline ($30^\circ \dots 75^\circ$)**:
  - Users can freely orbit the azimuth angle around $360^\circ$ and adjust camera pitch incline from shallow angle ($30^\circ$) to near top-down ($75^\circ$).
  - Smooth hardware-accelerated CSS 3D perspective projection (`perspective: 1200px`, `transform-style: preserve-3d`).
* **Zero-Drift Relative SVG Coordinate Locking**:
  - Device pins and entity badges are positioned via normalized percentage vectors relative to the SVG canvas viewBox bounds.
  - Because the device pins share the exact 3D canvas stage, dynamic camera orbit and pitch manipulation produce **zero subpixel drift** under any rotation, tilt, or viewport resize.
* **Automatic 3D Pin Billboarding**:
  - Pin badges and icons counter-rotate on GPU hardware acceleration (`rotateZ(-azimuth) rotateX(-pitch)`) to remain upright, distortion-free, and legible facing the viewer from all orbit angles.
* **Touch & Pointer Drag-to-Orbit**:
  - Click and drag directly across the canvas to smoothly rotate azimuth and tilt pitch with pointer capture.
  - Trackpad / mouse wheel zooming ($0.6\times \dots 1.8\times$) adjusts canvas scaling dynamically.
* **Floating Frosted Glass 3D HUD**:
  - Real-time azimuth and pitch readouts with dual continuous sliders.
  - Single-click angle steppers ($\pm 15^\circ$ azimuth, $\pm 5^\circ$ pitch).
  - 8 cardinal and isometric angle preset pills (`0° N`, `45° NE`, `90° E`, `135° SE`, `180° S`, `225° SW`, `270° W`, `315° NW`).
  - One-click default reset (`↺ Reset`) and collapse/expand toggle.
* **Persistent Camera State & Editor Mode Integration**:
  - Custom azimuth, pitch, and zoom scale persist across browser sessions in `localStorage`.
  - Automatically transitions to an orthogonal 2D grid when entering canvas Edit Mode for room boundary tuning, and restores the active 3D camera projection upon exit.

---

### Raised Transparent 3D Glass Walls (v0.1.26)

Otis AI Companion v0.1.26 upgrades the 3D isometric canvas from a planar projection to a physical 3D architectural shell with **Raised Transparent Glass Walls**:

* **Perimeter 3D Glass Wall Extrusion**:
  - Each room footprint automatically extrudes four vertical frosted glass wall panels (North, South, East, West) standing perpendicular to the floor in true 3D space (`transform: rotateX/rotateY`).
  - Top wall edges feature cyan neon architectural caps with ambient glow, providing crisp spatial boundary definition.
  - Outdoor zones (deck, patio, pool) render low architectural glass railings ($45\%$ height with amber/green accents) to distinguish exterior living spaces from interior rooms.
* **Contextual Presence Glow**:
  - Transparent glass walls dynamically illuminate with an emerald green glow (`#10b981`) when occupancy is detected in a room, offering instant 3D awareness of household activity.
* **HUD Wall Controls & Dashboard Synchronization (`v0.2.0`)**:
  - A dedicated `🏢 3D Walls` toggle pill allows toggling the glass walls on or off, with a continuous `0px`–`60px` wall height slider.
  - Near and far 3D glass walls support full hover and click-through room inspection (`transform-style: flat; pointer-events: none` on `.floorplan-3d-stage` with `pointer-events: auto` on `.floorplan-3d-wall` and `.room-group`).
  - Clicking **`💾 Save 3D to Dashboard`** on the Command Center Floor Plan tab persists your 3D view mode, azimuth, pitch, wall height, and zone to `user_rules` and synchronizes them directly to the dedicated **Floor Plan** dashboard subview.

---

### Interactive Floor Plan Editor & Live Walkthrough Progress (v0.4.0)

* **Dynamic Area-Driven Layout**: Floor plans synthesize dynamically from your Home Assistant areas, device registries, and walkthrough features (zero hardcoded blueprints or personal room assumptions).
* **Editable Room Labels & Sub-Labels**: Edit, add, or clear room titles and sub-zone bullets directly in the Floor Plan Room Inspector while in Edit Mode; changes persist across **Save Layout** and **Recalculate**.
* **Independent Top-Layer Architectural Features**: Stairs, Pool, Front Porch, and custom features render inside a top-level `.room-features-overlay` layer so they are never clipped when dragged across room boundaries.
* **Custom Stairs & Labeled Boxes**: Use **🪜 + Stairs** and **⬜ + Box** in Edit Mode to place independent draggable stairs and custom dashed label boxes anywhere on the floor plan (double-click to remove).

### 100% Local Video-to-Floorplan & Complete Interactive Editor (v0.6.1)

* **5-Stage Local Walkthrough Engine**: Walkthrough videos are processed 100% locally via `Otis Edge AI` (`faster-whisper` `small.en` `int8` + 8-FPS optical-flow odometry + local `qwen2.5vl:3b` + constraint solver) with zero cloud media uploads.
* **🏠 + Room**: Add a new room bound to any existing Home Assistant Area via a searchable modal (unmapped Areas listed first) with floor/zone selection.
* **⬜ + Box & Orthogonal Polygon Merging**: Place multi-corner resizable boxes with custom label, color, and outline (`Dashed` / `Solid` / `Dotted`), and merge **Box-to-Room** or **Box-to-Box** into L-shaped `<polygon>` rooms.
* **🪜 + Stairs, 🚪 + Door & 🪟 + Window**: Drag, resize, **↻ 90° rotate**, or delete stairs, doors, windows, and auto-wrapped existing bare openings.
* **📐 Canvas Size (`W × H`) & 🔄 Recalculate**: Live-resize the SVG canvas with synchronized `data-viewbox` and `.plan-frame` scaling; **🔄 Recalculate** automatically flushes pending edits and preserves all added/edited/deleted rooms, polygons, custom features, and canvas dimensions.
* **Live Walkthrough Regeneration Progress**: Opening or returning to the Floor Plan tab automatically checks `GET /api/otis_ai/upload_walkthrough` and resumes the live progress bar and auto-refresh whenever background regeneration (`max_frames=24`) is active.
* **Automatic Spatial Adjacency Synchronization**: Layout edits, recalculations, and pin updates automatically trigger `SpatialManager.async_reevaluate_from_floorplan()` in the background so the Capabilities Spatial Adjacency Graph stays synchronized.
