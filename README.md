# Ski piste data for the Alps

Downhill pistes, ski lifts and the restaurants, bars and huts near them, taken from OpenStreetMap
and split into map cells. One GeoJSON file per cell.

Data © OpenStreetMap contributors, ODbL 1.0.
The data is available under the Open Database License:
https://opendatacommons.org/licenses/odbl/1-0/ (see also https://www.openstreetmap.org/copyright).
These files are a derivative database of OpenStreetMap and are published under the same licence.

The files are made for the Bierski app and are published here so that the app can download them.
They come without any warranty: they may be incomplete, out of date or wrong, and the address they
are served from may change. Errors in the data itself are best fixed in OpenStreetMap.

## Layout

```
index.json              what the data set covers, and where the files are
11/<x>/<y>.geojson      the data of one map cell
README.md               this file
```

A cell is a slippy-map tile of zoom 11 in Web Mercator (the XYZ scheme used by OpenStreetMap's own
map tiles): `x` counts from west to east, `y` from north to south. A cell without ski data has no
file. Whether a missing file means "no ski data here" or "not part of this data set" is told by
`index.json` (see below).

## Source

The data comes from the Alps extract of OpenStreetMap that Geofabrik publishes
(https://download.geofabrik.de/europe/alps.html). Geofabrik updates it from OpenStreetMap daily;
this site is rebuilt from the newest extract once a week. `dataTimestamp` in `index.json` is the
moment up to which the extract held OpenStreetMap's changes.

## Method

This section describes how the files are made from the OpenStreetMap data, so that the result can be
reproduced. Every cell is made the way the Bierski app makes it out of the answer of an Overpass API
server to its query for that cell; the files are what the app would have stored for the cell itself.

### 1. What is selected for a cell

The bounding box of a cell is its tile bounds in degrees, written with 7 decimals. For each cell the
following OpenStreetMap elements are taken:

- ways with a `piste:type` tag one of whose `;`-separated values is exactly `downhill` or
  `connection` (for example `downhill`, `downhill;nordic`);
- ways tagged `aerialway` = `gondola`, `cable_car`, `chair_lift`, `mixed_lift`, `drag_lift`,
  `t-bar`, `j-bar`, `platter`, `rope_tow` or `magic_carpet`;
- ways tagged `railway=funicular`;
- relations with a `piste:type` tag one of whose `;`-separated values is exactly `downhill`;
- nodes, ways and relations that have a `name` tag and are tagged `amenity` = `restaurant`, `bar`,
  `pub`, `cafe` or `biergarten`, or `tourism=alpine_hut`, and that lie within 400 m of one of the
  ways above or of a member way or member node of one of the relations above (see 3).

A way belongs to a cell when one of its segments touches the cell's bounding box. A relation belongs
to a cell when one of its member nodes lies in the box or one of its member ways touches it. A node
belongs to a cell when it lies in the box. Points exactly on the edge between two cells belong to
both. These are the rules of the Overpass API server, taken over from its source code.

Ways are not cut at cell edges: a way appears whole, with all its nodes, in every cell it touches.
A relation brings all its member ways and member nodes with it, also those outside the cell.

### 2. What is kept of them

The selected elements are then read by the app's parser, which drops and simplifies:

- Elements tagged `disused=yes`, `abandoned=yes` or `piste:abandoned=yes` are dropped.
- A way whose `piste:type` includes `downhill` becomes a piste. When it is closed and tagged
  `area=yes` it becomes a piste area (a polygon), otherwise a line.
- A way whose `piste:type` includes `connection` (and not `downhill`) and that is not tagged
  `area=yes` becomes a connection: a short, mostly flat link between pistes that is walked or skated.
- A way with one of the `aerialway` values above becomes a lift of that type; a `railway=funicular`
  way becomes a lift of type `funicular`.
- A relation whose `piste:type` includes `downhill` and that is tagged `type=multipolygon` becomes
  one piste area: its `outer` member ways (or members without a role) are joined into rings, and
  the largest ring is kept. Inner rings are dropped.
- Any other such relation is taken as a route made of its member ways. Each member way becomes a
  piste with the relation's name, reference and difficulty; a member way that is a piste of its own
  keeps its own name, reference and difficulty and only takes those it lacks from the relation.
- A place (restaurant, bar, pub, café, beer garden, alpine hut) needs a name that is not empty.
  A node keeps its position; a way or relation is reduced to a single point, the middle of the
  bounding box of its nodes (for a relation: of its member nodes and the nodes of its member ways).
  A place further than 400 m from every piste and lift of the cell is dropped. This distance is
  measured to the lines in a flat local projection; a place that lies inside a piste or lift line,
  the line taken as a closed ring, and within 400 m of that line's bounding box, also counts as near.
- Of all tags only these are kept:
  - name: `name`, or else `piste:name`;
  - piste reference: `piste:ref`, or else `ref`, or else a number at the start of the name
    (as in `52` or `18 Sportabfahrt`);
  - difficulty: `piste:difficulty` (`novice`, `easy`, `intermediate`, `advanced`, `expert`,
    `freeride`; `extreme` counts as `expert`; anything else is `unknown`);
  - one-way: for pistes `piste:oneway`, or else `oneway` with these exceptions: `oneway=no`
    only counts on a way that has no `highway` tag and is at most 150 m long, and `oneway=-1` is
    ignored on a way with a `highway` tag; for lifts `oneway`; for connections `piste:oneway`, or
    else `oneway`. A one-way value of `-1` reverses the line, so that it is drawn in the direction
    of travel;
  - grooming: `piste:grooming=backcountry` marks a piste as ungroomed;
  - lift ride time: `aerialway:duration`, in minutes or as `mm:ss` / `hh:mm:ss`, kept as seconds
    when it lies between 20 seconds and one hour.
- Coordinates are rounded to 6 decimals. Points of a line equal to the point before them are
  dropped. Lines with fewer than two points are dropped.

### 3. Places and cells

The 400 m test of section 1 is the Overpass API's `around` filter: distances are measured on a
sphere to the nearest point of the piste or lift lines, and a way or relation counts when any of
its nodes or segments is close enough. A place is listed in a cell only when the place itself
belongs to that cell and a piste or lift selected for that same cell lies within 400 m of it.
A place near a piste in the neighbouring cell, but with no piste or lift within 400 m in its own
cell, is not listed.

### 4. Which cells are published

See `covered` in the next section. A cell is only published when the extract holds everything the
cell needs: every node of every selected way and every member of every selected relation. A cell
for which the extract lacks part of such an element is left out of the data set entirely.

## The GeoJSON files

Each file is one GeoJSON `FeatureCollection`. Coordinates are `[lon, lat]` (WGS84) with at most
6 decimals. Every feature has a numeric `id` at the top level and the same `id` in its properties.

| Feature | Geometry | Properties |
| --- | --- | --- |
| piste | `LineString` | `kind: "piste"`, `id`, `name`, `ref`, `difficulty`, `pisteType: "downhill"` |
| piste area | `Polygon` (outer ring only) | as a piste, plus `area: true` |
| lift | `LineString` | `kind: "lift"`, `id`, `name`, `liftType` |
| connection | `LineString` | `kind: "connection"`, `id`, `name`, `oneway` |
| place | `Point` | `kind: "poi"`, `id`, `name`, `poiType` |

Only where OpenStreetMap says so: pistes and lifts have `oneway: true|false`, ungroomed pistes
`ungroomed: true`, and lifts `duration` (the ride in seconds). `name` and `ref` are `null` when
unknown. `difficulty` is one of `novice`, `easy`, `intermediate`, `advanced`, `expert`, `freeride`,
`unknown`. `poiType` is `restaurant`, `bar`, `pub`, `cafe`, `biergarten` or `alpine_hut`.
`liftType` is one of the `aerialway` values listed above, or `funicular`.

The `id` is the OpenStreetMap id, with an offset where needed to keep them apart:

- pistes, lifts and connections made from a way: the way id;
- a piste area made from a multipolygon relation: the relation id + 3000000000000;
- a place made from a node: the node id; from a way: the way id + 2000000000000; from a relation:
  the relation id + 3000000000000.

The same way can appear in several cells, and in one file as both a piste and a lift.

## index.json

```json
{
  "format": 1,
  "zoom": 11,
  "dataTimestamp": "2026-11-28T21:21:00Z",
  "generatedAt": "2026-11-29T04:12:00Z",
  "source": "https://download.geofabrik.de/europe/alps-latest.osm.pbf",
  "attribution": "© OpenStreetMap contributors",
  "license": "ODbL 1.0",
  "licenseUrl": "https://opendatacommons.org/licenses/odbl/1-0/",
  "tilePath": "{z}/{x}/{y}.geojson",
  "tileCount": 3,
  "tileBytes": 412345,
  "covered": [[1092, 716, 720], [1093, 716, 720]],
  "tiles": [[1092, 718, 719], [1093, 718, 718]]
}
```

(The values above are an example.)

- `format`: the version of this layout; it changes when the files can no longer be read the same
  way.
- `zoom`: the zoom level of the cells, always 11.
- `dataTimestamp`: the moment up to which the extract held OpenStreetMap's changes.
- `generatedAt`: when these files were made.
- `source`: the extract they were made from.
- `attribution`, `license`, `licenseUrl`: as above.
- `tilePath`: the path of a cell's file relative to `index.json`.
- `tileCount`: the number of cell files.
- `tileBytes`: the size of all cell files together, in bytes.
- `covered`: the cells this data set speaks for.
- `tiles`: the cells that have a file.

`covered` and `tiles` list cells as runs `[x, yFrom, yTo]`: the cells `x/yFrom` up to and including
`x/yTo`. Runs are ordered by `x`, from west to east, then by `y`.

- A cell in `tiles` has a file.
- A cell in `covered` but not in `tiles` has no ski data: nothing is left for it after the steps
  described above.
- A cell outside `covered` is not in this data set at all. That is not the same as having no pistes;
  it only means these files say nothing about it.

Cells along the edge of the extract are not covered. The extract keeps a way when one of its nodes
lies inside the extract's area, so a way that only crosses a cell near the edge of the area can be
missing from it. A cell is therefore only covered when it lies inside the area of the extract with
5 km to spare on every side. In addition, cells for which the extract lacks part of an element (see
Method, section 4) are left out of `covered`.
