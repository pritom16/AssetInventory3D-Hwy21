# SH 21 Bastrop (mile 36-46) 3D corridor viewer

Interactive 3D point-cloud viewer of SH 21 near Bastrop, Texas, with roadway inventory overlays
(bridges, culverts, guardrail/barriers, towers, clear-zone trees, canopy over the road).

- Point cloud: TxGIO / TNRIS StratMap 2021 lidar, classified, thinned to a 0.75 m sample (about 200,000 points per mile).
- Point colors: sampled from Vexcel Imaging 2026 aerial imagery (academic license).
- Inventory: derived for research; not an official TxDOT product. Mileage measured from I-35 (San Marcos) along the OpenStreetMap centerline.

Open `index.html` through a web server (GitHub Pages or `python -m http.server`), not by double-clicking: browsers block data loading from `file://`.
