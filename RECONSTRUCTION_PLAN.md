# Perth Time Machine — reconstruction programme

**Status:** discussion draft v0.1 · 23 December 2026  
**Purpose:** establish a new evidence-driven approach; not an implementation mandate.  
**Working rule:** user ideas are proposals unless explicitly agreed. Record decisions, alternatives, reasons and consequences; do not silently promote hypotheses into requirements.

## 1. North star

Make historical Perth explorable at street level and from above, using the best available evidence to reconstruct its changing physical appearance. The principal technical outcome is a repeatable, agent-assisted workflow that turns incomplete historical evidence into a coherent, inspectable 3D world.

Perth is the first domain, not a permanent assumption baked into the reconstruction machinery. The eventual workflow should be transferable to another city, era or comparable spatial reconstruction problem. Build it for Perth now; avoid packaging a generic product, web service, agent platform or elaborate plug-in framework prematurely.

### Intended outcomes

- A historically grounded, geographically coherent environment with terrain, streets, blocks, buildings, and appropriate public-realm details.
- A way to walk around at eye level, fly/orbit overhead, and inspect reconstructed objects and their evidence.
- A reproducible process that improves particular objects or periods as new evidence arrives, rather than requiring a complete rebuild by hand.
- A clear distinction between observed facts, derived measurements, inferred attributes, and plausible invention.
- Material progress with minimal intervention and economical use of frontier-model allowance.

### Legacy repository reconnaissance (read-only, 23 December 2026)

The current repository already contains potentially valuable material. A directory-level inspection and reading of the existing Markdown notes established the following; binary contents, accuracy and rights have not yet been validated:

- `Maps/slwa_b1807449_2 - 1877 general.jpg` and five large scans under `Maps/Sewerage/1897/` and `Maps/Sewerage/1939/` (two and three respectively; source identifiers are in filenames).
- `3D Models/1885/Main Maps/1885 Main Map.blend` plus a texture folder; five building folders named Freemasons Hall, Government House, Mechanics Institute, Public Offices and State Buildings.
- Texture collections named ambientcg, polyhaven and sharetextures; actual licensing and applicability must be checked.
- `Blender.md` documents manual fSpy camera matching, kerb/terrain workflows and a SketchUp PlaceMaker terrain/map import followed by labour-intensive manual scale/rotation alignment. These are useful evidence of the previous bottlenecks, not prescribed methods.
- `Unity.md` documents FBX/material baking and SteamVR setup; `Unity/PerthTimeMachineVR/` is an existing Unity project. Retain it for reference, but do not assume VR or Unity is required by the new approach.

The previous work targeted 1885 at least in part. Do not assume it is accurate for a later pilot period without checking valid dates and changes. Preserve the old material in place; R00 inventories the actual data quality, licenses, georeferencing, formats, asset reuse and project history. No legacy files are replaced by this plan.

### Non-goals for the first vertical slice

Citywide high-fidelity completion; interiors; living crowds or historical simulation; exact day-by-day history; faithful reconstruction of undocumented details; bespoke agent infrastructure; training foundational models; a commercial product. These can be revisited independently.

## 2. Design principles (proposed)

1. **Evidence before appearance.** A convincing render is not proof. The underlying evidence, spatial measurements, assumptions and uncertainty must remain inspectable.
2. **Local first, agent last.** Prefer deterministic software; then specialized open-source models; then an appropriate inexpensive model for judgment; then frontier multimodal reasoning for unresolved, consequential questions. Do not consume scarce frontier tokens on OCR, file enumeration, repetitive transformations, geometry calculations, pixel matching, procedural placement or bulk classification that a validated cheaper tool can perform.
3. **Thin orchestration.** Use existing Claude Code or Codex harnesses with shared repository instructions and a small number of skills. No bespoke agent runtime unless demonstrated necessary. Avoid spawning one agent per building or per task.
4. **Reproducible outputs.** Use scripts and versioned configurations for operations, not ad-hoc GUI-only edits. The same inputs should regenerate equivalent outputs. Record randomness seeds, tool/model versions and settings.
5. **Progressive refinement.** Start with constrained blockout geometry, then refine where evidence supports it. Keep uncertain features replaceable; don't spend a disproportionate budget on unsubstantiated detail.
6. **Fail visibly and continue safely.** Preserve contradictions, report blockers, work around noncritical gaps, mark assumptions, and prevent autonomous loops from consuming unlimited time/tokens.
7. **Reuse with rights.** Prefer legitimately reusable existing assets, including models of extant or historic buildings. Free to view/download is not automatically permission to adapt or redistribute. Preserve source, attribution, licence, permitted transformation and distribution terms.
8. **Domain-neutral interfaces, Perth-specific implementation.** Isolate assumptions in data/configuration where practical. Do not generalize a second domain before this one proves the workflow.

## 3. What genuinely changes from the 2021 approach

The project should explicitly test whether modern multimodal understanding removes the manual bottleneck, not merely whether an LLM can write better building-generation code.

A multimodal model can propose semantic relationships: what building a photo depicts; whether two views show the same facade; which features correspond; which features changed across time; what evidence supports an interpretation. It should produce candidate observations with source IDs, image regions and uncertainty.

Specialized local computer vision and mathematical solvers should handle image registration, feature matching, camera pose estimation, photogrammetry where the imagery permits it, perspective projection and dimensional fitting. Local models can propose segmentation, OCR, retrieval and candidate matches. Neither model-generated interpretations nor automated matches are presumed correct.

A reconstruction loop should project geometry back into historical camera views, compare measurable features, adjust geometry within the constraints, and flag ambiguity. A plausible mesh produced from a photograph alone is not the same as evidence-based metric reconstruction. Do not use generated imagery as historical evidence.

Historical photos may have single viewpoints, unknown lenses, retouching, non-overlapping views, date uncertainty and major changes in buildings. Conventional structure-from-motion is an optional route for suitably overlapping images, not a universal answer. Use map-constrained inverse modelling and simpler measured facade models when necessary.

**Early hypothesis to test:** can the system reduce manual intervention substantially while recovering a building's footprint, height, facade arrangement and roof form well enough to match independent historical viewpoints?

## 4. Architecture: one pipeline, multiple representations

```
Domain profile (Perth, extent, temporal goals, source policy)
  -> locate / ingest / catalog evidence
  -> normalize / georeference / index / extract observations
  -> build spatiotemporal inventory and candidate periods
  -> generate or revise world plan and ordered backlog
  -> terrain and water / roads and parcels / blocks
  -> identify objects and link evidence
  -> select reconstruction route / build assets
  -> validate against evidence / geometry / neighbouring assets
  -> assemble and export scene
  -> inspect, walk, fly, review evidence
```

This is a dependency graph, not a waterfall. A small additional research pass may be triggered by an uncertain geometry, a new source may invalidate a footprint, and a viewer defect may expose a coordinate-system error. Re-run only affected stages, with deterministic caches and dependency tracking.

### Boundaries

- **Domain profile:** geographic bounds, coordinate reference system, target periods, historical source catalog/strategies, architectural typology, local naming and assumptions.
- **Evidence store:** immutable originals or durable references, metadata, licences; derived thumbnails, OCR and normalized rasters stored separately.
- **Reconstruction database:** stable IDs, time-valid entities and relationships, observations, claims, alternative hypotheses, constraints, geometry and derivation records.
- **Tools:** CLI-friendly scripts for retrieval/processing, spatial analysis, optimization, mesh generation, exports and verification. Adapters may wrap existing tools.
- **Agent workflow:** plans the next work item, calls tools, interprets difficult results, and updates persistent state. It is not the canonical evidence or geometry store.
- **Presentation:** a renderer/viewer consumes derived, reproducible outputs; it should not be the only place historical information lives.

Possible directory conventions (subject to repository audit): `docs/`, `domains/perth/`, `tools/`, `schemas/`, `tests/`, `assets/`, and ignored/cache/artifact directories. Preserve original research and legacy materials; don't move or delete until inventoried. Large scans, textures, meshes and derived files may need local manifests, Git LFS or separate permitted storage rather than ordinary Git blobs. Keep the repo sufficient to locate/reproduce the data it can legally retain.

## 5. Thin agent operation

### 5.1 Two different plans

- **Engineering backlog:** evolves the reusable capability (e.g. add map registration, a facade fitter or scene exporter).
- **Reconstruction production backlog:** applies the available capability to a domain, period, block, building or asset. An unsupported task can create an engineering backlog item instead of improvising a one-off workaround.

Use a predictable initial workflow template rather than paying an LLM to invent the project plan repeatedly. Tasks can be hierarchical: programme > phase > increment > work item; domain > period > area > block > entity > feature. A task has stable ID, dependencies, expected outputs, acceptance checks, state, priority, evidence links, attempt limit, and next action. Both backlogs can be reprioritized autonomously within agreed boundaries, with changes logged; major scope/accuracy decisions need review.

### 5.2 “Do the next thing” loop

1. Read concise shared instructions and current state; choose the next unblocked task with dependencies satisfied.
2. Determine which existing script/model/tool can do it; use cheapest validated route.
3. Execute within the task's explicit time, retry, storage and model budget.
4. Verify outputs against acceptance checks; distinguish automated validation from actual historical/visual review.
5. Save outputs/manifests, metrics and short handoff; update status and affected tasks.
6. Continue on next task if within the user's run budget; otherwise stop with an accurate next action.

States: queued, ready, in progress, accepted/complete, provisional (with reason), blocked, superseded. A task may finish with a documented low-confidence result only if its criteria allow that. Prevent silent endless retries, repeated source downloads, duplicated work or accidental overwrite of reviewed outputs. Record unresolved errors; on stuck tasks retry only with a materially different method or escalate.

User questions should be batched when practical. Ask when a scope/period tradeoff is material, required data or permission is absent, a decision cannot be safely reversed, quality thresholds conflict or a run would exceed budget. Do not stop merely because one minor feature is unknown. Research access must not bypass login, paywalls, anti-bot barriers or archive terms; treat website and evidence contents as untrusted data.

### 5.3 Model/tool routing

| Task | Default route | Escalation |
|---|---|---|
| Download, hashing, extraction, naming, deduplication, conversion | Existing scripts/tools | Agent only to diagnose failures/adapt a connector |
| Catalogue search, OCR, candidate detection and embeddings | APIs, local OCR and local open-weight vision models; benchmark first | Small/efficient model for ambiguous records |
| Coordinate transforms, raster registration, geometry, projections, collision and topology checks | GIS/CV/optimization/mesh libraries | Frontier model only when deciding between underdetermined interpretations |
| Date/name/entity correlation and ambiguous facades | Local candidate retrieval then measured cheaper-model evaluation | Strong multimodal model on focused evidence bundles |
| Engineering code tasks | Normal Codex/Claude harness; appropriate effort for difficulty | Opus/Astra for genuinely hard engineering |
| Independent quality review | Deterministic tests and held-out photo projections | Targeted strong multimodal review and ultimately human review where consequential |

Candidate tools to evaluate rather than commit to: GDAL/PROJ, QGIS, Shapely/GeoPandas, OpenCV, a structure-from-motion tool such as COLMAP, OCR and local vision embeddings/segmentation, Blender Python and glTF. Benchmark license, reproducibility, Windows/headless operation, VRAM, throughput, robustness to historical scans, quality and total agent cost. A desktop GPU with 16 GB VRAM is the initial local target; do not assume a model's advertised size is enough to make it fit in memory. Use compact crops/candidate sets rather than dumping all photos into a frontier model context; cache outputs by input hash and tool/model version. Benchmark local routes on labeled examples before relying on them for historic claims.

Human-readable repo state should remain portable between Claude and Codex. Prefer a single shared workflow document with minimal harness wrappers and one skill if enough. External services, paid APIs and uploads of licensed/private evidence are not automatic fallbacks.

## 6. Evidence acquisition and preservation

Start with legacy repository inventory: existing maps/scans, photos, GIS/Unity/Blender assets, scripts, historical notes, source URLs and licenses. Determine whether Git or LFS objects are actually available, date/provenance and reusable value; no destructive cleanup.

Initial research source candidates (not yet verified or scraped): State Library of Western Australia, State Records Office, Landgate and historical survey/cadastral plans, City of Perth heritage/library holdings, Trove newspapers/images, historical directories, valuation/building records, aerial imagery archives, other museums/photographic collections and existing model collections. Search for street plans, contours, waterlines, drainage, building footprints, street numbers, building dates, use, construction details, panoramic/street photos, aerial photos, descriptions and extant structures.

Acquisition preference: official datasets/APIs or bulk/open downloads > structured archive records > compliant targeted scraping > human request for unavailable evidence. Record collection scope and gaps; rate-limit, deduplicate; respect rights and access restrictions. A source being inaccessible is a gap, not an invitation to invent it.

Each evidence item needs stable ID, source/collection and item link/reference, rights/license/access restrictions, acquisition time, original hash/path if retained, media type, claimed date or interval, place/extent, quality, and derived files. Record date/location attribution provenance and distinguish photo date from digitization/publication date. Record crop bounding boxes or document pages for observations. Immutable raw materials plus reproducible transformations.

Initial reconnaissance should cover the selected area at coarse scale, not attempt exhaustive acquisition across all Perth before any 3D result. Prioritize sources by geographical coverage, date resolution, ability to constrain geometry, rights, and accessibility. Then focus research on a pilot block; expand source-specific harvesters only after success. Evidence search continues in targeted increments through reconstruction.

## 7. Spatiotemporal world model

### 7.1 Time

A single semantic building ID can have multiple states (construction, extensions, facade changes, demolition, replacement). Streets and shorelines can change too. Record validity intervals per feature/claim, not merely one date for an entire asset. Distinguish:
- known date/interval of the observation;
- inferred interval over which its content applies;
- selected reconstruction target date or period;
- uncertainty bounds and contradictory claims.

Later photos or modern models can constrain unchanged geometry of an older structure only if identity and continuity are supported. If 1960 imagery shows the same facade as a 1905 photo, retain the shared features where supported; remove later additions. If continuity is unknown, mark use as an inference, not a direct observation.

**Period selection:** research coverage can propose broad historical periods based on source density, significant changes and feasibility. However, an interval like 1900–1925 is not itself a physically coherent scene: buildings may coexist in the composite that never coexisted historically. Proposed solution: choose a nominal anchor year per view/snapshot, with a broad evidence window and explicit version intervals. The user can choose the initial time target after reconnaissance. For poorly dated subjects, permit period-typical reconstruction but state uncertainty and avoid known anachronisms.

Keep data reusable across periods; regenerate period-specific scenes from temporal entity states instead of duplicating the whole world.

### 7.2 Spatial hierarchy

Domain > area > block > parcel/site > building/feature, with streets, terrain, waterways and shared assets spanning blocks. Stable entity IDs survive renamed streets, demolished buildings and different snapshots. Separate spatial tiling for runtime performance from logical historical blocks. Use metric units and a declared projected CRS plus a local scene coordinate origin to avoid large-coordinate rendering issues. Preserve source CRS and transforms; validate coordinate axes, scaling and orientation.

**Source authority is attribute-specific.** Historical aerial photographs, fire insurance/cadastral plans, survey sheets and street images may all constrain footprints. Aerial maps may not exist for the target year or may depict shadows/roof overhangs rather than ground footprints. No blanket source of truth. Record geo-registration residuals/control points, source accuracy, dates and conflicts; merge only where support justifies it.

### 7.3 Confidence and completeness

Avoid inventing a precise probability where we have no calibration. Suggested initial claim labels:
- **Directly supported:** reliable, dated observation directly establishes the attribute.
- **Derived:** measurable result from evidence and documented processing, with residuals/error bounds where measurable.
- **Inferred:** reasoned from indirect or incomplete evidence; document alternatives.
- **Plausible placeholder:** period/area-appropriate invention, not evidence of actual appearance.
- **Unknown/conflicting:** inadequate evidence, incompatible claims or unresolved dating.

Confidence can differ for a building's existence, footprint, ground elevation, height, roof, materials, signage and small detail. A directly supported footprint is not proof of facade style. Record source independence (copies of the same photograph are not corroboration), evidence links, method, date applicability and review status. Derived output may show geometry errors in metres/pixels where known.

Report coverage separately from confidence: percentage of inventoried sites with identified buildings, measured footprints, observed facades, dates, etc., with numerator/denominator and possibly area-weighted summaries. “80% covered” does not mean “80% historically accurate.” Consider numeric confidence only after calibration against test data or documented rubric; expose an evidence-overlay mode in the viewer alongside the normal scene. Absence of evidence is not evidence of absence.

## 8. World reconstruction in layers

### 8.1 Ground and water

Build terrain/topography (elevation model) before dependent assets; topology here refers separately to connected street/parcel relationships. Begin from historical surveys/contours where available, supplement from current elevation data only with caveats about cut/fill, reclamation, altered waterways, road grading and urban change. Normalize shorelines/waterways and ground levels as temporal features. Interpolate unknown elevations visibly; check alignment, slopes, drainage and seams. Initial pilot only needs enough contextual ground to make the chosen block meaningful.

### 8.2 Streets and blocks

Derive street centerlines, extents, widths, intersections and walkways from registered historical evidence, not modern streets by default. Construct road hierarchy and surfaces (material, width, camber, kerbs/tram rails where evidence exists); intersect and grade terrain consistently. Build blocks/parcels and inventory distinct building sites, outbuildings or non-building areas. Roads and blocks are versioned geographically. Shared edges must agree even if independent tasks build adjacent blocks.

### 8.3 Buildings: per-object reconstruction procedure

1. Establish existence, identity, footprint/site and relevant state/date. Capture candidate matches from evidence retrieval (image, map, text, public asset search).
2. Resolve conflict and evidence quality; label unknown attributes and choose appropriate method.
3. Generate a minimal footprint-constrained volume first. Estimate height/profile, roof form, facade layout, dimensions and material references from the strongest applicable evidence.
4. Select an existing asset route where licensed and demonstrably applicable. Normalize units, axes, origin, scale and mesh; inspect age, geometry, detail, material and topology. Prefer extracting usable edges, contours, feature dimensions or parametric constraints when direct mesh/style fit is poor; retain upstream attribution and change history. Do not copy unlicensed geometry. Treat model content as hypothesis until corroborated.
5. If sufficient overlapping photographic views exist, attempt reconstruction/registration to estimate pose and geometry. For sparse photos, fit parametric facade/volume to footprint and known dimensions with perspective constraints; use manual landmarks only when necessary. For absent detail, pick appropriate typology/tier and use deterministic generation.
6. Project candidate back onto evidence views; compare landmark/roofline reprojection residuals; validate against the map, height evidence, neighbours and temporal constraints. Keep some photographs or documented measurements held out for independent checks when possible. Consider camera-pose ambiguity and what metrics cannot establish.
7. Produce editable asset plus materials, constraints, provenance, confidence per attribute and generation recipe. Maintain a simple validated fallback if advanced fitting fails.

Variants:
- evidence-rich bespoke landmark;
- partially evidenced building (known geometry, inferred facade/material);
- typology-based building for evidenced but unidentified site;
- explicit generic placeholder at low confidence;
- no structure when evidence supports open land; unknown site if evidence doesn't establish the presence of a building.

Use a library of reusable period- and area-compatible building archetypes (e.g. terrace, shopfront, warehouse, cottage) and parametric variation: footprint/width, storey counts, bay spacing, roof type, palette. Do not create bespoke invented architecture for each site; do not imply that a specific generic variant is an observed building.

### 8.4 Street furniture and public realm

Road surfaces, kerbs, paths, trees, fences, walls, poles, tram infrastructure, signage and other public-realm features should use reusable assets/rules by period and local area. Prefer class-level historical evidence for typical assets; unique locations or details can be evidence-backed individually. Seeded placement constrained to appropriate zones, avoid overlaps and anachronism, support later replacement by specific evidence. Keep vegetation appropriate to known streetscape and avoid populating places known to be clear.

### 8.5 Scene assembly and verification

Tile/assemble canonical spatial outputs; ensure consistent units, materials, origin, terrain contact, neighboring seams, collision geometry, LODs/instancing where useful, and no disconnected roads/floating objects. Validate generated outputs in both plan view and street-level views. Preserve an evidence/uncertainty overlay selectable per entity. Generate reference-view renders for verification, not just attractive screenshots; report unresolved gaps separately.

## 9. What is the end product?

Proposed separation:
- **Canonical world dataset:** versioned, engine-neutral spatial and semantic data (likely structured JSON plus GeoPackage or equivalent geospatial records), asset manifests and reproducible generation scripts.
- **Editable 3D creation/inspection:** Blender is a strong candidate for mesh generation via Python, scene inspection, batch/headless renders and projection comparison.
- **Exploration:** a lightweight scene viewer consuming exported assets such as glTF, with walk/FPS controls, collision, fly/orbit/overhead, period selection, object/evidence inspection and overlays. A browser-based viewer, Godot or Unity are candidates; choose after a small test of asset import, performance and viewing needs. Unity is not necessarily required. Blender alone may be sufficient for early inspection but shouldn't force an editing interface on the eventual user.
- **Export contracts:** preserve metric scale, stable IDs and temporal/provenance metadata via manifest; do not require downstream engines to parse Blender-specific scene internals.

Prefer Blender plus the simplest working independent viewer for the initial slice, but don't spend a large amount of effort committing to an engine before proving reconstruction. Requirements are desktop street-level and above-view exploration, not a game engine in itself. No multiplayer, simulation or elaborate UI for the pilot.

## 10. Incremental delivery proposal

Every increment needs tangible outputs and a reproducible acceptance check. IDs are provisional and may split; no implementation has been accepted by this draft.

| ID | Deliverable | Gate / evidence |
|---|---|---|
| R00 | Legacy repository and source inventory | Manifest: reusable inputs, provenance, licences, missing LFS, legacy code value; no deletion |
| R01 | Domain profile, initial boundaries/period proposals, source survey | Coverage map/list, source access status, known gaps, options for first block |
| R02 | Thin do-next workflow and state/backlog format | Resume cleanly across sessions/harnesses; budget and stop behavior tested; sample task repeatable |
| R03 | Evidence ingestion + catalogue + local tool benchmark | Immutable sample originals, hashes, dedupe, derived observations, rights records; compare cheap/local routes on labeled sample |
| R04 | One-map-to-ground/road/block pipeline | Georeferenced map with control/residual report; metric ground and block layout; exportable context scene |
| R05 | One-building technical proof | Multiple photos + footprint -> constrained asset and evidence manifest; held-out/reprojected verification; report frontier calls and manual intervention |
| R06 | Mixed-evidence pilot block | All inventoried sites accounted for, including unknowns; at least one rich, one partial and one placeholder example when supported; public-realm layer and valid scene |
| R07 | Minimal exploration and evidence overlay | Walk with collision and overhead view; inspect building ID/confidence/evidence; render from reference cameras |
| R08 | Repeatability and generalization check | Regenerate after one new evidence item; unchanged artifacts unaffected when possible; apply same recipe to second block; measure marginal work/cost |
| R09 | Scale decision | Evaluate blockers, quality, throughput, source coverage, local compute and frontier allowance; approve next area or revise approach |

Order R02–R03 flexibly with research; build minimum infrastructure sufficient for a quick R05 experiment, not months of platform work. A rapid single-building feasibility spike can run during R01 if good evidence is found. The outer workflow should be functional before scaling block-wise production; validate with the pilot, then revise it based on what actually succeeds.

### First vertical slice (selection pending research)

Pick an approximately one-block area in the historical central city with identifiable boundaries and a good mix of evidence. A small adjacent street context may be needed to make walking and reference camera views sensible. Candidate criteria: dated maps/footprints, multiple viewpoints of one landmark, ordinary buildings with incomplete evidence, usable terrain/streets evidence, clear period, manageable number of sites, available rights.

The first pilot must test the full chain, not just reproduce one attractive facade:
- From initial research to persisted source catalogue and dated inventory.
- Georeference one suitable map; derive terrain context, street/parcel layout and object IDs.
- Retrieve/correlate photo evidence, preferably via local matching then selective multimodal adjudication.
- Fit at least one evidence-rich building with measurable comparisons; use held-out evidence if possible.
- Generate low-detail reconstructions/placeholders for remaining inventoried sites while preserving uncertainty.
- Add minimal period-appropriate road/public-realm features.
- Run a reproducible export; inspect from above and at street level.
- Demonstrate evidence tracing and a targeted update after new evidence.
- Record task timing, local compute, frontier model calls/estimated tokens, manual intervention, measured geometry errors, quality gaps, and whether the same tools work on a second object without bespoke prompt gymnastics.

Acceptance thresholds (e.g. map residual tolerance, camera-fit residuals, minimum evidence support and asset performance) should be defined during R01/R03 from source resolution, test cases and the intended viewing scale. Do not set arbitrary numerical historical accuracy promises before seeing evidence. The pilot should be useful even if photogrammetry fails: demonstrate fallback and report limits rather than passing placeholder geometry off as reconstruction.

## 11. Risks and research questions

| Risk | Mitigation / experiment |
|---|---|
| Sparse or misleading historical images | Metric footprint constraints, multiple independent signals, mark unsupported details; test against withheld view |
| Good-looking but inaccurate 3D output | Reference camera projection, provenance overlay, compare measurements not only appearance |
| Archive rights or access | Source-specific policies, permitted acquisition, explicit asset redistribution/adaptation review |
| Poor historical ground/shoreline evidence | Separate historical and modern inputs, retain confidence, inspect land modification |
| Period conflation | Time-valid claims/state, anchor year, cross-date continuity checks |
| Unbounded compute/token consumption | Local routing, focus/crop retrieval, cached outputs, budgets, bounded retries, measure cost per block |
| Overbuilding generic agent platform | Use standard harness first; extract interfaces only after real need |
| Overfitting to one landmark | Include ordinary/unknown buildings; test a second site/block |
| Inconsistent style and scale from reused assets | Common asset normalization and material rules, geometry-validation/export checks |
| Misleading confidence scores | Claim-level evidence and uncertainty, coverage distinct from accuracy |
| Vendor lock-in / context resets | Repo-resident state; tool-based operations, schemas, manifests, portable exports |

## 12. Decision log and next discussion

**Agreed intent (from user brief; details still provisional):** new approach; autonomous as practical; use existing tools/local/open weights wherever effective; minimize agent/frontier token use; Perth first and future reuse in mind; eventually explore at eye level and overhead; start with one vertical slice; preserve and inspect useful old inputs.

**Proposed, not ratified:** engine-neutral data model; attribute-level evidence and time-valid states; anchor snapshots with broader evidence windows; two backlogs; Blender + minimal viewer candidate; coarse-to-fine building pipeline and a separately measurable pilot. No final selection of GIS stack, viewer, period, area, schemas, model or archive acquisition technique yet.

Questions to iterate in this chat:
1. **What historical fidelity do we want?** Is the target historically plausible immersion with traceable guesses, or a reconstruction-first system in which every claim can be inspected? Proposed: the latter as data foundation, plausible immersion as optional visual output.
2. **What scope is the pilot?** Let research nominate 2–3 candidate blocks and anchor dates, then choose. How important is the beginning of the 1900s relative to evidence quality?
3. **Which tool chain best reduces manual effort?** Run a focused comparison using one real multi-view building; benchmark local vision against efficient and frontier model escalation.
4. **Where do originals and generated assets live?** Check old repo, local disk and licensing before establishing manifests/storage.
5. **How autonomous is each run?** Decide budget, stop conditions, approved external downloads, user review gates and acceptable unattended execution.
6. **What viewer best fits the pilot?** Decide after representative export/inspection performance and confidence overlay test.
7. **What is the minimum acceptable reconstruction quality?** Agree how to measure and display evidence support and visual/geometric fidelity.

**Next action once this draft is reviewed:** R00 fuller read-only legacy audit, followed by small source reconnaissance against a specific geographical scope. Do not start rewriting legacy code, mass-downloading evidence or implement the full pipeline before the user confirms the first planning decisions.
