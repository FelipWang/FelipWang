# Felip Wang

**BIM & GeoBIM Solutions Architect · AI Applications Developer · Digital Twin · openBIM**

Bridging **GIS and BIM** across scales and depths—from city-wide context and underground utility networks down to individual building assets—without losing coordinate accuracy, design elevation alignment, or data consistency.

I architect **automated GIS-to-BIM pipelines**, **lightweight City-to-Asset Digital Twin workflows**, and **AI-assisted Revit / MCP automation tools** that connect geospatial data, **Revit (RVT)**, **openBIM (IFC)**, and web 3D platforms into a **closed-loop workflow** under one unified information architecture.

---

## Multi-Scale Closed-Loop Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg">
  <img alt="Multi-Scale Closed-Loop Architecture" src="./assets/architecture-light.svg" width="100%">
</picture>

---

## Core Focus

- **GIS-to-BIM Dual Pipeline ([`geobim-ifc-pipeline`](https://github.com/FelipWang/geobim-ifc-pipeline))**
  - Converts geospatial GML data into structured, georeferenced **IFC and Revit** workflows. Beyond horizontal CRS and geoid transforms, it maps geospatial heights directly to **Revit design/drawing elevations** (rather than stopping at raw geodetic or PBP offsets), ensuring downstream models match real construction drawings while staying synchronized with web 3D ellipsoidal heights.
- **Multi-Scale & Subsurface Digital Twin ([`geobim-dt-viewer`](https://github.com/FelipWang/geobim-dt-viewer) · [Live Demo](https://felipwang.github.io/geobim-dt-viewer/))**
  - Combines model lightweighting and tiled streaming to run **city-scale scenes and underground utility networks** alongside **building-level assets** in one unified view. Because underground utilities inherently span from municipal corridors down to site and building tie-ins, the platform preserves exact horizontal positioning, vertical elevation, and queryable attributes across every zoom level.
- **Unified Schema & Batch Governance ([`bim-data-dictionary`](https://github.com/FelipWang/bim-data-dictionary))**
  - Standardizes openBIM classification and property architecture in batch across models, ensuring web DT platforms parse both above-ground assets and subsurface utilities cleanly with end-to-end schema consistency.
- **Closed-Loop AI & Revit Execution ([`revit-mcp-bridge`](https://github.com/FelipWang/revit-mcp-bridge))**
  - Uses a C#/.NET localhost bridge, authorization-gated execution guardrails, offline rule engine, and Model Context Protocol (MCP) agents to automate batch standardization and close the loop—pulling schema or spatial QA findings from the DT layer back into Revit via consistent `GlobalId` traceability for controlled updates and re-sync.

---

## Tech Stack

- **GIS-to-BIM & Digital Twin**: Python · IfcOpenShell · GML / IFC · CesiumJS · 3D Tiles · QGIS · CRS & Multi-Datum Elevation Transforms
- **Authoring & Batch Automation**: Autodesk Revit API · C# / .NET · Model Context Protocol (MCP)
- **Standards & Engineering**: ISO 19650 · openBIM JSON Schema · Headless QA · GitHub Actions
