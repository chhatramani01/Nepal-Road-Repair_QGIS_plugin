# Road_Repair 8.4.0 for QGIS

Repair road gaps, compare matching routes with a Department of Roads (DoR) survey, and review uncertain connections on a local map of Nepal. The plugin works offline and writes a separate copy of the road network.

**[Download the QGIS plugin](https://github.com/chhatramani01/Nepal-Road-Repair_QGIS_plugin/raw/refs/heads/main/Road_Repair_V8_4.zip)** · **[Open the illustrated GIS guide](./docs/Road_Repair_8_4_GIS_Guide.pdf)** · **[Download the guide PDF](https://github.com/chhatramani01/Nepal-Road-Repair_QGIS_plugin/raw/refs/heads/main/docs/Road_Repair_8_4_GIS_Guide.pdf)** · **[Download practice data](https://github.com/chhatramani01/Nepal-Road-Repair_QGIS_plugin/raw/refs/heads/main/Road_Repair_8_4_Practice.zip)**

> **Install the plugin ZIP unopened. Extract only the practice ZIP.** The green GitHub **Code → Download ZIP** button downloads the entire repository, which QGIS cannot install as a plugin.

## First run

1. Open a blank QGIS Desktop project. Disable earlier Road Repair plugins under **Plugins → Manage and Install Plugins → Installed**.
2. Select **Install from ZIP**, choose `Road_Repair_V8_4.zip`, click **Install Plugin** and enable **Road_Repair**. Restart QGIS after an upgrade.
3. Open **Plugins → Road_Repair → Road_Repair** or use the toolbar icon. Check that the panel shows **8.4.0**.
4. On **Inputs**, choose the two extracted shapefiles in the order below. Select an existing, writable local output folder outside the input files.
5. Leave all four options selected for the exercise. Click **Repair and review**. Expect **2 joins, 1 DoR fit and 3 cases in Decide**.

| Input | Practice file | Operational data |
| --- | --- | --- |
| GalliMaps • original roads | `Practice_Roads.shp` | Editable road network. The `ref` field identifies matching routes. |
| Department of Roads (DoR) • survey | `Practice_DoR.shp` | Highway reference with `road_refno` or `ref`. |
| Local output folder | A new empty folder | Each run creates a separate results folder. |

Both inputs must be local 2D line shapefiles. Keep each `.shp`, `.shx`, `.dbf`, `.prj` and any `.cpg` or `.qpj` together. Save source edits first. The survey file is required even when **Align matching routes to DoR** is off. Clear that option where alignment is unreliable. V8.4 requires no OSM, GPS or satellite download.

## Review the exercise

**Fixed** lists completed operations. **Decide** groups priority flags. **Monitor** keeps lower-priority cases available. **Pending** shows the individual outstanding flags. Select a row to zoom, then use **Before**, **After** or **Compare**. Blue is the input, teal is the working copy and pink is the survey.

The practice network is fictional. Use the following training facts only in this exercise.

| Case | Action | Expected result |
| --- | --- | --- |
| `TRACE` has a confirmed same-level continuation | Choose **Open ends**, search `TRACE`, then select **Connect end → Preview suggested road**. Check the 18 m line from 2.1 to 0.1, add a note, tick the confirmation box and select **Apply connection**. | A shared vertex connects TRACE to MAIN. |
| `STOP` ends at a gate | Click **Open ends**, search `STOP`, select **Confirmed dead end** and click **Save note**. | The 20 m gap remains. |
| `OVER` is a bridge | Clear the search. Select **Protected crossing**, record the grade separation, choose **Verified** and click **Save note**. | The crossing remains separate. |

![QGIS preview of the 18 metre training connection from TRACE to MAIN](./docs/connect-preview.png)

For a curved connection, select **Add bends** and click intermediate points, then **Pick target** and click the receiving teal road. Use **Back one step**, **Cancel** or **Undo link** as needed. Complete guided links before using **Edit copy** for freehand edits. If the evidence is uncertain, select **Needs field check** and save a note.

## Export and verify

1. Select **Export reviewed copy** before closing QGIS. **Save note** records a decision only. The temporary After layer and undo history do not reload in a new session.
2. Click **Open results folder**. Use the reviewed child folder containing `REVIEW.txt` and `COMPLETE.ok`. Avoid any folder marked `INCOMPLETE.txt`.
3. Load `fixed_road.shp` with its sidecars. Inspect `Manual_links.geojson` and `manual_links.csv` for guided links. Check `decisions.csv`, `checks.csv` and `network_summary.json` before handoff.
4. For routing QA, use `network_edges.geojson`. The candidate graph uses `from_node` and `to_node`. The alternative `held_from` and `held_to` pair keeps guided links, bend joins, survey turns and path junctions separate. Preserve negative IDs. Validate grade, access, direction and turn restrictions before release.

For district work, include neighbouring roads beyond the 30 m search radius, assign one owner per source feature and reconcile boundary junctions before merging. Row keys and graph IDs apply only to one run. Keep operational data in approved team storage. Never merge practice files into live data.

## Support and earlier releases

- **Tested environment** — QGIS 3.40.6 on Linux. Validate other versions and operating systems locally before deployment.
- **Installation or export problems** — See the troubleshooting checklist on the last page of the [GIS guide](./docs/Road_Repair_8_4_GIS_Guide.pdf). Report the version, failing step and a redacted log. Keep client files and private paths out of public issues.
- **Source and tests** — The installation ZIP contains Python source, tests, the detailed README and license under `Road_Repair/`.
- **Earlier releases** — [V7.1 instructions](https://github.com/chhatramani01/Nepal-Road-Repair_QGIS_plugin/blob/6357a829c251a95ef90fda8d6d3eb7a5850ec9ed/README.md) · [V7.1 ZIP](./Nepal_Road_Repair_7.1.0.zip?raw=true) · [V5.2.1 ZIP](./Road_Repair_5.2.1.zip?raw=true) · [V4.4 ZIP](./Nepal_Road_Repair_4.4.0.zip?raw=true)
