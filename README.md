# Lamina

<br>

**Version-controlled electrical topology and equipment state database for solar assets.**

Live platform & interactive 30MWp demo site → **[lamina.energy](https://www.lamina.energy)**

<br>

<p align="center">
  <img src="assets/topology_view_light.png" alt="Lamina 30MWp Radial Topology View" width="90%">
  <br>
  <em>Interactive 30MWp electrical topology graph with point-in-time state selection ("As of Today")</em>
</p>

<br>

## Overview

C&I and utility-scale solar assets change continuously over a 30-year operating life, yet their physical configuration is still managed across static, disconnected sources:
* **Single Line Diagrams (SLDs)** capture electrical connectivity at commissioning, frozen as PDFs or CAD exports.
* **Bills of Materials (BOMs) & Datasheets** live in separate handover folders, often compiled by different EPC sub-teams with mismatched naming conventions.
* **CMMS & Maintenance Logs** record inverter RMAs, breaker trips, fuse changes, and string reconfigurations in isolation—rarely propagating back into the as-built SLD or BOM.

Over time, answering *"what hardware is actually installed downstream of this breaker right now, what are its electrical limits, and when did it change?"* becomes an investigation rather than a simple query. 

**Lamina** is working to open accurate site state data: a temporal relational state layer, making physical asset context queryable by engineering teams, external software stacks, and AI agents.

<br>

## Core Data Architecture

Lamina models physical solar infrastructure across three decoupled layers so field interventions do not corrupt plant topology:

1. **Topological Slots vs. Physical Units**  
   Stable functional positions in the electrical graph (such as `INV_01` and its upstream/downstream AC/DC connections) are decoupled from serialised hardware and manufacturer datasheets. When an inverter is swapped in the field, the topological slot and downstream wiring stay intact while time-bound assignments record which physical unit occupied that slot over time.

2. **Typed Electrical & Modelling Schemas (`/schemas`)**  
   Rather than storing equipment metadata as unstructured text blobs, core power-train devices carry typed electrical, thermal, and mechanical parameters (MPPT windows, clipping boundaries, NOCT curves, bifaciality, LID vs. linear degradation, and conductor sizing). See [`schemas/`](./schemas) for the public Pydantic payload definitions.

3. **Append-Only Temporal Ledger**  
   Every document extraction, human reconciliation, and maintenance event writes to an immutable change feed capturing both **`effective_on`** (when the change physically occurred on site) and **`recorded_at`** (when it was committed to the registry). Modelled around SQL:2011 (ISO/IEC 9075-2) bitemporal semantics, this supports point-in-time state reconstruction and auditing.

<br>

## Platform Workflow

1. **Ingest existing handover packs:** Parse EPC SLDs, BOM spreadsheets, equipment datasheets, and CMMS logs using vision-language extraction and domain validation. No manual CAD redraws.
2. **Reconcile source conflicts explicitly:** Cross-reference drawings against BOMs and datasheets. Exact matches resolve automatically; ambiguous tags, missing ratings, or SLD-vs-BOM discrepancies surface as structured review items.
3. **Operate & query one live registry:**
   * **Topology:** Navigable radial and orthogonal electrical hierarchy views with connected capacity rollups and point-in-time (`As of`) inspection.
   * **Components:** Live, filterable Bill of Materials tracking installed units, spare stock, RMA status, and warranty expiries. Configurable down to specific sub-sections and exportable to CSV.
   * **Ledger:** Immutable, bitemporal history of site mutations, actors, and commissioning-to-present diffs.
   * **Data & Due Diligence:** Data completeness overviews, flagging missing site context. Documentation due diligence, flagging diffs between live site state and the state at time of commissioning.
   * **Documents:** Source drawings, datasheets, and field records linked directly to the entities they substantiate.
4. **Share & integrate:** Expose verified topology, point-in-time components, and typed equipment specifications via structured exports and API endpoints so forecasting models, analytics pipelines, O&M teams, and AI agents operate on live physical state rather than stale commissioning files.

<br>

## Repository Contents

This repository documents Lamina's domain architecture and publishes the typed equipment specification schemas used for validation and downstream data exports:

```text
├── assets/
│   ├── topology_view.png      # Platform topology interface
│   ├── example_sld.png        # Sample EPC SLD input
│   └── example_bom.png        # Sample EPC BOM input
└── schemas/
    └── specs.py               # Typed Pydantic equipment specification schemas
```

<br>

---

<p align="center">
  © 2026 Lamina.
</p>
