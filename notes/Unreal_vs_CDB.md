# Unreal vs CDB


**Summary**: Technical differences between building terrain directly in Unreal and using a CDB datastore.
**Last updated**: 2027-01-01

Topic: [[Cartography]]

---

## Technical Differences: Building Directly in Unreal vs. CDB

### CDB Architecture (what you're replacing)

A CDB datastore is a **multi-layer, geodetically-tiled, versioned file system** with independent LODs per layer. The standard defines these layers:

| CDB Layer | Purpose |
|---|---|
| Elevation | Primary terrain mesh (tiled GeoTIFF, with LODs) |
| MinMaxElevation | Bounding volumes for culling |
| MaxCulture | Man-made feature elevation cap |
| Imagery | Satellite/aerial texture (visible spectrum) |
| GeoSpecific Features | Vector features with real-world attributes (Shapefiles) |
| GeoTypical Features | Procedurally-placed typical features (trees, rocks) |
| VectorMaterial | Material assignment per vector polygon |
| RoadNetwork | Road centerlines + attributes |
| RailRoadNetwork | Rail centerlines + attributes |
| GeoSpecific Model Geometry | 3D building/structure meshes |
| GeoSpecific Model Texture | UV-mapped textures for models |
| GeoSpecific Model Descriptor | Metadata, materials, RCS references |
| Hydro | Water bodies, depth, flow |
| **RCS Models** (Vol. 5) | Radar cross-section arrays per model (azimuth × elevation) |
| **Multi-Spectral Imagery** | NIR (0.74–1.0 µm), SWIR1 (1.5–1.8 µm), SWIR2 (2.0–2.5 µm) |
| **Material Datasets** | Per-pixel material IDs that drive sensor simulation (IR emissivity, radar reflectivity, sonar) |

The critical architectural property: **layers are correlated and independently versioned**. A change to the Elevation layer does not invalidate the Imagery or Vector layers, and a radar simulator can consume only the RCS + Material layers while a visual simulator consumes Elevation + Imagery + Models.

---

### What Unreal's Landscape System Provides

- **One** heightmap surface (power-of-two texture per component, max 256×256 vertices per section)
- **Weightmaps** for material blending (limited to a small number of paintable layers)
- **Edit Layers** (non-destructive, but **editor-only** — no runtime hooks)
- **World Partition** for streaming (UE5, uses 511-vertex sections)
- **Splines** for roads/paths (deformable, but not a data layer)
- **PCG** for procedural scattering
- **Nanite** for high-poly static meshes (buildings, rocks)

---

### What Is Unachievable or Degraded in Unreal

| CDB Capability | Status in Unreal | Why |
|---|---|---|
| **Radar Cross-Section (RCS) simulation** | ❌ Unachievable | No equivalent data structure. RCS is a 2D array of polar values per model at discrete azimuth/elevation angles, consumed by a sensor model to produce detection/classification. Unreal has no radar simulation framework. |
| **Multi-Spectral Imagery (NIR/SWIR)** | ❌ Unachievable | Unreal's texture pipeline is RGB(A) visible-spectrum. No standard for storing or rendering multi-band emissive/reflective data per pixel for sensor simulation. |
| **Material-based sensor simulation** | ❌ Unachievable | CDB materials are abstract IDs (e.g., "concrete", "foliage_dense") that each vendor maps to sensor-specific properties (IR emissivity, radar dielectric constant, sonar backscatter). Unreal's material system is purely visual (albedo, roughness, metallic, normal). There is no mechanism to attach arbitrary sensor-physics parameters per terrain pixel. |
| **Correlated multi-layer LOD** | ⚠️ Degraded | CDB defines independent LODs per layer (elevation LOD ≠ imagery LOD ≠ model LOD). Unreal's Landscape LOD is tied to a single mesh hierarchy. You can stream different detail levels of height and texture, but not independently controlled LODs for, say, vector features vs. 3D models vs. elevation. |
| **Geodetic tiling with WGS-84** | ⚠️ Degraded | CDB tiles are defined by latitude/longitude bounds on a WGS-84 ellipsoid. Unreal uses a local Cartesian coordinate system (World Partition). You can georeference via plugins (Cesium, GAJ), but the native system has no geodetic tile addressing. |
| **Independent layer versioning** | ❌ Unachievable | CDB layers can be updated independently (e.g., new imagery without re-processing elevation). In Unreal, heightmap + weightmaps + splines + scattered actors are separate assets but have no formal versioning or correlation mechanism. A "terrain update" requires manual re-import and re-paint. |
| **Vector feature layer with full GIS attributes** | ⚠️ Degraded | CDB stores Shapefiles with full attribute tables (road class, speed limit, rail gauge, building use, etc.). Unreal has no native vector-feature data layer. You can store attributes in DataTables or use the Geometry Collection, but there's no standardized, queryable GIS layer. |
| **Hydro layer (depth, flow, dynamic water)** | ⚠️ Degraded | CDB has a dedicated Hydro layer with depth data and flow direction. Unreal's Water system (Water Body Surface, Water Body Lake/River) is a separate subsystem with its own LOD, not a correlated terrain layer. Depth is per-actor, not per-tile. |
| **Distributed multi-client consumption** | ⚠️ Degraded | CDB is designed for multiple heterogeneous clients (visual, radar, IR, CGF) to read the same datastore simultaneously. Unreal is a single-process (or multi-client via dedicated server) architecture — there's no standard for a radar simulator and a visual simulator to both read the same terrain data at different LODs from the same source. |
| **Moving model representation** | ⚠️ Degraded | CDB defines standardized naming, material, and RCS attributes for moving platforms (aircraft, vehicles). Unreal handles dynamic actors natively, but there's no CDB-equivalent standard for how a moving platform's sensor signature is stored and shared across clients. |

---

### What Unreal Does Better Than CDB

| Capability | Unreal advantage |
|---|---|
| **Real-time visual fidelity** | Nanite, Lumen GI, virtual shadow maps — far beyond what CDB-era runtimes (Vega, MANTIS) deliver |
| **Runtime terrain editing** | Edit layers + PCG allow in-editor procedural modification (but still no *runtime* hooks for edit layers) |
| **Ecosystem & talent** | Thousands of developers, marketplace assets, VR/AR plugins, mobile deployment |
| **Cost** | Free engine vs. $29k+ TerraTools + proprietary runtime licenses |
| **Non-destructive workflow** | Edit layers, spline-based features, PCG graphs — more flexible authoring than CDB's "generate once, version the tile" model |

---

### The Practical Implication

If your use case is **pure visual simulation/training** (cockpit rehearsal, mission planning, VR), building directly in Unreal is viable and often superior in visual quality and iteration speed. You'll need:
- An external terrain generator (World Machine, Instant Terra, or even Terra Vista itself) to produce the heightmap + weightmaps
- A georeferencing plugin (Cesium for Unreal, or GAJ's tools) for WGS-84 alignment
- Custom DataTables or a CDB-reading SDK (SimBlocks) if you need to preserve GIS attributes

If your use case requires **sensor simulation** (radar, IR, sonar) or **multi-client distributed simulation** where different processes consume different sensor-relevant layers from the same source, CDB remains the only standard that provides the data model. In that case, the correct architecture is still **CDB as the data layer + Unreal as the visual client** (via SimBlocks SDK or similar), not a replacement.
