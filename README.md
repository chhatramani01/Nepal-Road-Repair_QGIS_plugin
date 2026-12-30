# Nepal Road Repair 7.1.0

**A QGIS plugin for the GalliMaps GIS team** to align road vectors with OpenStreetMap (OSM), repair verified routing junctions and review uncertain connections across Nepal.

[Download the V7.1 plugin](./GalliMaps_Nepal_Road_Repair_7.1.0.zip?raw=true) · [Download the Baitadi project](./GalliMaps_Baitadi_GPS_7.1.zip?raw=true) · [Read the benchmark PDF](./GalliMaps_GPS_Benchmark_7.1.pdf)

A side road can touch a highway on the map while the routing graph still treats it as a dead end. Nepal Road Repair checks shared nodes, separates map geometry from routing edges and leaves uncertain connections for an engineer to inspect.

> **Start here** — Install the plugin ZIP unopened. Extract the Baitadi ZIP into a separate folder. To see the results immediately, open `Baitadi_review.qgz` in QGIS and explore its eight spatial bookmarks.

## How road repair works

![GalliMaps road repair workflow from OSM matching through GIS review and export](./diagram.png)

## Install and run the Baitadi example

Use **QGIS 3.40** in a fresh profile if an older version of the plugin is installed. The V7.1 package targets QGIS 3.40–3.99. The benchmark used QGIS 3.40.6 on Linux.

1. Open **Plugins → Manage and Install Plugins → Install from ZIP**. Select `GalliMaps_Nepal_Road_Repair_7.1.0.zip` and enable **GalliMaps Road Repair**.
2. Open **Plugins → GalliMaps → GalliMaps Road Repair** or use the toolbar icon. Select **Repair**.
3. Choose `Inputs/sample_road.shp` as the GalliMaps road layer. Select `Inputs/sample_highway.shp` as the optional Department of Roads (DoR) comparison layer.
4. Leave **OSM first** checked and click **Baitadi sample**. This selects the bundled OSM vector snapshot for the sample area.
5. Leave **GPS tracks** blank for the first run. Enter your reviewer name and choose a new, writable local output folder.
6. Click **Run repair and inspect**. In **Review**, select a category or search for a site ID. Use **Before**, **After** and **Compare** to inspect the map.
7. Enter a note, choose a decision and click **Record** before moving to another site. Click **Validate and save reviewed copy** when finished.

The plugin leaves the source files unchanged. Keep each shapefile with its matching `.dbf`, `.shx`, `.prj` and `.cpg` files.

### Three sites to inspect first

| Search in Review | What to check |
|---|---|
| `A2438957` | Switch between **Before** and **After** to see a residential road adjusted to the OSM curve. |
| `D2272914` | Compare the original bend with DoR. The two references differ by about 48 m, while the original road already follows OSM. |
| `L252694248` | Inspect the proposed 42.84 m NH03 bridge link. Verify its present condition and access before considering adoption. |

**Map colours** — Blue shows original roads, teal shows the working copy, gold shows OSM and pink shows DoR. The separate orange link layer contains proposals excluded from routing.

## Features and use cases

| GIS task | What V7.1 does |
|---|---|
| Correct a misplaced bend | Matches the OSM way ID, checks road identity and geometry, and limits accepted moves to 4 m. |
| Repair a short undershoot or overshoot | Checks the approach, shared OSM node, road level, access and nearby alternatives before extending or trimming an eligible end. |
| Fix a T-junction or crossing | Splits routing edges at verified shared vertices. A visual crossing alone does not establish a turn. |
| Investigate conflicting maps | Compares OSM with DoR and flags material disagreements. Optional GPS evidence can veto a proposed move. |
| Review missing roads | Displays proposed links separately and keeps their routing permissions disabled. |
| Correct a road manually | Supports interior vertex edits, restoring eligible roads, reviewer notes and saved sessions. |
| Divide work across Nepal | Assigns whole roads to teams, locks neighbouring context and checks returned files and boundary contacts during merge. |

### Review decisions and manual edits

- **Note** records evidence while leaving the issue open. **Defer** keeps it pending for follow-up.
- **Keep** accepts the current state and removes the alert from the pending list. **Reopen** returns it to review.
- **Edit vertices** lets you adjust the working layer with the QGIS vertex tool. Preserve IDs, endpoints and shared nodes. **Restore road** reverts an eligible single-road edit.
- **Confirm join** requires an eligible site and an evidence note. Check road level, access and the intended destination before confirming.

For the supplied example, choose **Resume saved review** and select `Resume_without_GPX` with the GPS field blank. It contains the same corrected road geometry as the benchmark run. The original GPS session requires the identical GPX file. Raw public GPS histories are excluded from the data ZIP.

## Run another district

1. Prepare simple, single-part 2D roads with a valid CRS, globally unique `id` values and corresponding `osm_id` way IDs. Preserve road class, `route_moto`, bridge, tunnel, level and access attributes. Set `rr_lock=1` on roads that must remain unchanged.
2. Use **Nepal download** or [Geofabrik Nepal](https://download.geofabrik.de/asia/nepal.html) for OSM data. Supply local OSM XML or a plugin snapshot. **Extract PBF** requires Osmium Tool on your system PATH. Use a wider regional extract to detect omitted ways, since extraction by client IDs alone excludes them.
3. Select the district roads first, then the OSM reference, then optional GPS tracks. The Baitadi snapshot only covers the example area. An XYZ basemap cannot supply road IDs or junction nodes.
4. For a team project, use **Split** with a city, district or province field, boundary polygons or the grid. Keep `plan.json` and `inventory.sqlite` together. Send each team its complete assignment folder.
5. Collect exactly one complete `Reviewed_...` folder per unit. In **Combine**, enable managed returns, select `plan.json`, add the returns folder and run **Check and combine roads**. Inspect `seams.csv` before downstream routing tests.

### When GPS tracks are available

Use an authorized, timestamped WGS84 GPX file up to 64 MB. Processing runs locally. **Review → GPS evidence** shows matching dates and identifies sites without usable coverage.

The normal automatic gap limit is **2 m**. A gap up to **3.5 m** requires stricter checks, including a unique shared OSM node and two recent matching dates through the junction. A track along only one approach cannot establish a connection. V7.1 uses a rolling 1,095-day window for recent evidence.

## Which output should I use?

| File | Purpose |
|---|---|
| `galli_road.shp` | Corrected map layer retaining the client records and attributes. In the example, open `Automatic/galli_road.shp`. |
| `routing/routing_edges.shp` | Segmented routing candidate. Inspect `rr_parent`, `rr_from`, `rr_to`, `motor_ok` and direction fields. |
| `checks.geojson` and `checks.csv` | Locations, measurements, reasons and review states. |
| `roads.csv` and `osm_matches.csv` | Road-level changes, OSM matches and reasons for holding edits. |
| `gps_checks.csv` and `gps_summary.json` | GPS evidence when tracks are supplied and applicable. |
| `notes.csv` and `session.json` | Recorded decisions and session data. Keep the entire result folder to resume. |
| `connected_review.shp` | Alternate preview with temporary negative IDs. Never append this copy to the corrected map or import it into routing. |

Check for `EXPORT_COMPLETE.ok` before transferring results. A reviewed export can still contain unresolved issues. Validate access, one-way rules, turns, bridge conditions and route continuity before publishing.

## Version comparison

| Capability | V4.4 | V5.2.1 | V6.x | V7.1 |
|---|---|---|---|---|
| Main advance | Interactive fault review | Automated corridor repair | Multi-team workflow | OSM-first repair with optional GPS |
| Alignment | Ordered survey fit | Refined survey fitting | Guarded local fitting | OSM way matching, fixed anchors and DoR comparison |
| Junctions | Inspect splits and proposed links | Repair eligible connections | Protect shared nodes and team boundaries | Verify OSM nodes and evaluate GPS-supported short gaps |
| GIS workflow | Before/after map and review lists | Manual corrections, notes and Windows export fix | Split, review, return and combine | Team workflow plus GPS evidence and separate link previews |
| Typical use | Inspect survey differences | Repair a trusted highway corridor | Coordinate regional teams | Investigate mixed-quality references across districts |

V7.0 introduced OSM-first matching. V7.1 added GPX checks, tighter fitting at unchanged anchors and a separate connected review shapefile.

## Baitadi benchmark · V7.1

The pilot used GalliMaps roads, DoR comparison data, OSM vectors and historical public GPS tracks.

| Measure | Observed result |
|---|---:|
| Original client records retained | 238 of 238 |
| Road geometries adjusted | 3 |
| Verified junctions segmented | 203 (197 T and 6 X) |
| Routing edges exported | 447 |
| Reachable local motor-route probes | 169 before → 490 after, out of 1,485 |
| Loose ends automatically joined | 0 of 20 |
| Proposed missing links excluded from routing | 2 |
| Pending checks, including the 20 loose ends | 69 |

The 321 additional reachable probe pairs came from segmenting existing junctions. The Baitadi tracks dated from 2005–2013, so they could not establish current access. The six-worker merge reproduced the same corrected road geometry and attributes.

**Separate controlled tests** in Palpa, Dhading and Dhankuta improved 73 of 75 deliberately displaced road shapes and closed 19 of 151 simulated 3 m gaps. These tests measure recovery of known errors. They do not establish nationwide accuracy. [Read the full V7.1 benchmark](./GalliMaps_GPS_Benchmark_7.1.pdf?raw=true).

## Source and attribution

The V7.1 plugin ZIP includes Python source, tests and the detailed guide in `galli_repair/README.md`. Extract a separate copy to inspect the code. Keep the installation ZIP intact.

OSM roads and public GPS evidence © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. Keep GalliMaps and DoR source files within their authorized distribution scope.
