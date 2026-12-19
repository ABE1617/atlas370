# Sonar coverage of the 2014–2017 search: findings and proposal for layer 11

Written 11 December 2026 with `scripts/build_sonar_coverage.py`. Nothing here has been integrated: `build_evidence_index.py`, `build_all.py`, `README.md`, `data/sources.csv` and the research files are untouched.

Page numbers for S01 are the printed ones. The PDF page is 9 more (printed p.95 is PDF p.104). Appendix D of S01 is Fugro's summary report (S27), which has its own page numbers; both are given.

## 1. What was found

### 1.1 What each layer is

| Layer | What it is | Evidence |
|---|---|---|
| 1. `…Inverse_Deep_Tow__SSS__5m_2018_L0_Coverage` | The outline of where the 5 m picture made from **Fugro's deep-tow side-scan sonar** (Fugro Discovery, Fugro Equator) has pixels. It is a traced raster, later thinned. | Its area on the ellipsoid is 103,975 km². Fugro reports 104,033 km² for "the combined Deep Tow sidescan sonar virgin territory coverage from both the Fugro Equator (Deep Tow and AUV) and Fugro Discovery" (S01 App. D, Fugro report p.14; PDF p.225). Difference −0.06%. Vertex coordinates sit on a grid of 0.0000556° × 0.0000465°, which is 5 m. |
| 2. `…Wide_DHJ__SAS__5m_2018_L0_Coverage` | Four boxes around where the Dong Hai Jiu 101 synthetic aperture sonar picture lies. **Not coverage.** | 46,885 km², when the SAS of both vessels together searched about 16,769 km² (121,502 − 104,033 − 700, same page). Corners reach 97 NM from the 7th arc; nothing was searched beyond 41 NM (S01 p.95). |
| 3. `…Wide_GoPhoenix__SAS__5m_2018_L0_Coverage` | One box in longitude and latitude around the Go Phoenix SAS picture. **Not coverage.** | 82,604 km², five vertices. Go Phoenix was assigned about 14,000 km² between 32.8°S and 35°S (S01 p.66). |

The product's metadata (eCat 120969) says the 5 m pictures come in four layers: Fugro deep tow, Fugro AUV, Go Phoenix and Dong Hai Jiu 101. The WFS has a coverage layer for three of them. **There is no coverage layer for the AUV.**

**Is the AUV or the SAS inside layer 1? No, as far as can be shown.**

- SAS: north of 35°S layer 1 holds only 2,803 km², as single lines, where Go Phoenix searched its 14,000 km². East of the arc between about 36.2°S and 37.5°S the outline has long notches parallel to the search lines, inside the Dong Hai Jiu 101 boxes; that vessel was "tasked … to conduct a wide area search east of the 7th arc" (S01 App. E; PDF p.281).
- AUV: the largest hole of layer 1 is a straight-sided strip of 690.9 km² lying on the 7th arc at 38.38–38.93°S, 86.66–87.70°E. Fugro reports that "the Fugro Supporter and Havila Harmony AUV covered 700 km²" of new ground (Fugro report p.14), and both S01 Figure 65 (p.88) and Fugro Figure 3.9 (Fugro report p.19; PDF p.230) draw Fugro Supporter AUV work as a strip along the arc at about that place. **This is an inference from an area and two small maps, not a published outline.** Fugro's 104,033 km² figure includes the Fugro Equator's AUV work of late 2016; whether that ground is in layer 1 cannot be told from the outline.

The `area_km2` property of layer 1 (130,961) is not a ground area. It equals the outline's 10.6058 square degrees times 111.12² to 0.003%: degrees treated as squares of 60 NM, with no allowance for latitude. It is 26% too large and must not be quoted.

### 1.2 What the holes are

Layer 1 has 34,727 holes totalling 724.7 km².

| Size | Holes | km² |
|---|---|---|
| under 100 m² (one to three pixels) | 30,172 | 0.96 |
| 100 m² to 0.01 km² | 4,420 | 2.53 |
| 0.01 to 0.04 km² | 84 | 1.57 |
| 0.04 to 1 km² | 46 | 8.30 |
| 1 to 100 km² | 4 | 20.49 |
| over 100 km² (the strip above) | 1 | 690.88 |

- **They are gaps in a picture, not the ATSB's data holidays.** The ATSB's register at the end of the search holds 5,026 shadow zones (312.94 km²), 146 terrain-avoidance areas (218.79 km²), 88 equipment failures (17.1 km²) and 8 off-tracks (19.2 km²): 568 km² in all, plus 7,440 lower-probability areas of 2,510 km² (S01 App. D Table 4.1, Fugro report p.22; PDF p.233). Layer 1 has 135 holes of 0.01 km² or more, 33.9 km² without the strip. A shadow or a terrain-avoidance stretch still has pixels in a sonar picture, and lower-probability areas are valid data by definition (S01 p.87), so none of these appear as holes.
- **The 30,000 pixel-sized holes are artefacts** of tracing the raster: single empty pixels. They are far below anything the ATSB counted (100 m × 100 m, S01 p.95).
- **The holes from 0.01 km² up are real absences of deep-tow imagery.** In the one place looked at closely (37.5°S 88.95°E) they lie in rows along the search-line direction; some elsewhere are straight-sided blocks one to three kilometres across. Whether each was later filled by the AUV or by SAS cannot be told from this download.
- **The nadir gap does not appear.** It was filled by the multibeam sounder on the tow vehicle and by overlap (S01 p.59, p.89), and a 5 m mosaic of overlapping lines shows no strip under the track.
- **One mosaic seam shows.** About 600 pixel-sized holes lie on a line of constant UTM zone 45S northing (about 5,873,620 m N, near 37.25°S) from 88.48°E to 91.12°E, crossing the search lines. The mosaic was assembled in UTM (product metadata), so this is a join between two parts of the picture, not a gap in the search. All of these holes are below the drawing's threshold. No other seam was found, in either UTM zone, by northing or easting.
- The published geometry is not clean. 5,166 rings cross themselves, the main shell at 10 places, and 112 hole vertices lie up to 26 m outside their shell: marks of vertex thinning done ring by ring. The effect on the areas is under 2 km² (validation, section 3).

### 1.3 Against the ATSB's figures

| Quantity | Report | This layer |
|---|---|---|
| Total searched | "in excess of 120,000 square kilometres" (S01 executive summary, PDF p.3); "in the order of 120,000 km²" (p.63); "nearly 120,000 km² … searched to a level of confidence greater than 95 per cent" (p.80) | Layer 1 is 103,975 km², 86.6% of 120,000. The rest has no outline here. |
| Fugro's total, all vessels | 121,502 km² (Fugro report p.14). Fugro Figure 3.7 prints 121,434.47 km², read from a small image | — |
| Fugro deep tow | 104,033 km² (same page) | 103,975 km² (−0.06%) |
| AUV, new ground | 700 km² (same page) | 690.9 km², the largest hole (−1.3%), inferred |
| Extent along the arc | "from latitudes 32.8S to 39.5S" (S01 p.72) | The arc runs inside the main shell from 39.50°S to 35.04°S |
| Reach from the arc | 36 NM north-west, 41 NM south-east (S01 p.95, purple area) | 33.4 NM and 44.7 NM from this project's 40,000 ft arc. The ATSB's reference arc is not this project's, so a few miles' difference decides nothing |
| Coverage quality, combined | High confidence (>95%) 97.4%, lower confidence (70% on average) 2.1%, data gaps (0%) 0.5% (S01 p.96 Figure 73; gaps of 100 m × 100 m and larger) | Not measurable from this layer |
| By area (same figure) | Red, the indicative area: 98.7 / 1.1 / 0.2. Orange, north of it: 91.5 / 7.8 / 0.7. Yellow, furthest north: 97.8 / 1.1 / 1.1. Purple, outside: 97.9 / 1.5 / 0.6 | — |

How the ATSB classified coverage (S01 p.86–88, p.95–96):

- Four kinds of data holiday, each given zero confidence of detection: terrain avoidance (vehicle more than 300 m above the bottom), shadow, off-track, equipment failure.
- A fifth class, lower probability of detection: valid data in difficult ground, rated 50–90%, 70% nominal; "about two per cent of the area covered by the deep tow vehicles"; 48% of it searched at least twice.
- Everything else: above 95%.
- One pass of the deep tow gave "approximately 98 per cent sonar coverage"; gaps were about 5% in April 2015 (p.68) and 3.8% in November 2015 (p.72) before AUV infill.
- Leaving out gaps under 200 m × 200 m cuts the count of gaps by 78% and their area by 24% (p.96).

Area by degree of latitude (km², layer 1 net of all holes; full table in `sonar_coverage_summary.csv`):

| Band | Deep tow | Strip inferred as AUV | Old schematic | Note |
|---|---|---|---|---|
| south of 40°S | 99 | | – | |
| 40–39°S | 16,143 | | 0 | the schematic had nothing here |
| 39–38°S | 26,570 | 691 | 29,064 | |
| 38–37°S | 25,239 | | 27,090 | SAS east of the arc not included |
| 37–36°S | 20,072 | | 25,561 | SAS east of the arc not included |
| 36–35°S | 13,049 | | 9,242 | |
| 35–34°S | 2,280 | | 8,862 | Go Phoenix SAS not included |
| 34–33°S | 452 | | 8,544 | Go Phoenix SAS not included |
| 33–32°S | 71 | | 1,655 | Go Phoenix SAS not included |

Bands are by geographic latitude. The search strip lies obliquely, so "39.5°S on the arc" corresponds to coverage reaching 40.08°S on its south-eastern edge.

### 1.4 Ocean Infinity

- **2018.** The archive holds two official sentences and no geometry. S19 p.21: agreement signed 10 January 2018; search "commenced in the identified search area on 22 January 2018" and "was completed on 29 May 2018"; "covered an area in excess of 112,000 square kilometres"; details are in "the weekly updates provided by the MH370 Response Team". S19 p.138: "more than 112,000 sq. km towards the north of the area covered by ATSB on the 7th arc". Figure 1.12A on that page is an ATSB planning map of 2014 and shows no Ocean Infinity area. S29 (p.5–6) confirms that Ocean Infinity data lies around 33.18°S 95.3°E beyond 10 NM of that point, and that Geoscience Australia "did not have access to these data". The weekly updates are not in the archive. **No coordinates and no official map of the 2018 coverage are in the archive.**
- **2025–26.** Only news reports of areas (S24, S25) and the company's statement (S23). **No coordinates and no official map.**
- Layer 12 stays "not available". Nothing was digitised.

## 2. Evidence objects for layer 11

Geometry for all of them is in `data/derived/sonar_coverage.geojson`, features keyed by `properties.id`. `generated_by` is `scripts/build_sonar_coverage.py`.

| id | kind | grade | time | source |
|---|---|---|---|---|
| `sonar.coverage.deep_tow` | `sonar_coverage` | A | 2014-10-22 to 2016-10-15 | S17, layer 1; S01 App. D, Fugro report p.14 |
| `sonar.coverage.auv_strip_inferred` | `sonar_coverage` | D | 2015-01-29 to 2015-05-17 | S17, layer 1 (largest hole); S01 App. D, Fugro report p.14 and Fig. 3.9; S01 p.88 Fig. 65 |
| `sonar.gap.deep_tow.001` … `.134` | `sonar_image_gap` | A | as the deep tow | S17, layer 1 |
| `sonar.extent.go_phoenix_sas` | `product_extent` | A, drawn off | 2014-10-06 to 2015-06-19 | S17, layer 3; S01 p.66, p.71 |
| `sonar.extent.dong_hai_jiu_101_sas` | `product_extent` | A, drawn off | 2016-02-25 to 2016-08-06 | S17, layer 2; S01 App. E (PDF p.281–286) |
| `dataset.sonar_coverage_summary` | `dataset` | D | – | `sonar_coverage_summary.csv` |
| `search.atsb_coverage_statistics` | `statistic` (no geometry) | B | 2017-01-17 | S01 p.95–96, Figure 73 |
| `search.atsb_data_holidays` | `statistic` (no geometry) | A | 2017-01-17 | S01 App. D Table 4.1, Fugro report p.22 |

Dates: deep tow from 22 October 2014 (S01 p.65) to 15 October 2016 (Fugro report p.4); Fugro Supporter AUV from 29 January 2015 (S01 p.65) to 17 May 2015 (Fugro report p.4); Go Phoenix 6 October 2014 (S01 p.66) to 19 June 2015 (S01 p.71); Dong Hai Jiu 101 SAS in the water 25 February 2016 (PDF p.283), back in Fremantle 6 August 2016 (PDF p.286).

**`sonar.coverage.deep_tow`**
- Title: Sea floor imaged by the Fugro deep-tow side-scan sonar, 2014–2016
- Summary: Outline of the 5 m sonar picture from Fugro Discovery and Fugro Equator, as published by Geoscience Australia. 103,975 km²; Fugro reports 104,033 km² for the same work. Drawn with a 10 m tolerance; holes under 100 m × 100 m are left out of the drawing (34,592 holes, 3.5 km²) and counted in the summary file.
- Caveat: This is 87% of the sea floor the ATSB searched. The ground searched with synthetic aperture sonar by Go Phoenix (32.8–35°S) and Dong Hai Jiu 101, and by AUV, has no published outline here and is not drawn: about 17,500 km². Blank sea floor beside this outline north of 35°S and east of the arc at 36–37.5°S is not evidence that it was not searched. Inside the outline, 0.5% of the search was data gaps and 2.1% was searched at lower confidence (S01 p.96); those places are not marked.
- Uncertainty: `{"model": "outline", "simplification_m": 10, "pixel_m": 5, "note": "position of the sonar data itself: within about 50 m between adjacent lines (S01 p.86)"}`
- The order in which ground was covered is not in this layer. It is one object for the whole period, not one per swing.

**`sonar.coverage.auv_strip_inferred`**
- Title: Strip along the 7th arc near 38.6°S with no deep-tow picture: searched by AUV (inferred)
- Summary: A straight-sided gap of 691 km² in the deep-tow picture, on the arc. Fugro reports 700 km² of new ground covered by the Fugro Supporter and Havila Harmony AUV, and the reports' maps show Fugro Supporter AUV work as a strip at this place.
- Caveat: INFERRED from an area and two small maps. No outline of AUV coverage was read. Must not be shown as unsearched, and must not be shown as measured coverage: dashed, "derived" tag.

**`sonar.gap.deep_tow.NNN`** (134 objects, or one object with 134 parts if the index prefers)
- Title: Gap in the deep-tow sonar picture, N km²
- Summary: No pixel in the 5 m deep-tow picture here. Sizes 0.01 to 11.3 km², 30.4 km² together.
- Caveat: May have been searched by AUV or SAS, whose outlines are not published here. Not one of the ATSB's data-holiday polygons, which number in the thousands and are not public as shapes.

**`sonar.extent.go_phoenix_sas`, `sonar.extent.dong_hai_jiu_101_sas`**
- Title: Box around the Go Phoenix (Dong Hai Jiu 101) synthetic aperture sonar picture: not coverage
- Summary: Where Geoscience Australia's 5 m SAS picture lies: 82,604 km² and 46,885 km², against about 16,769 km² searched by both vessels' SAS together.
- Caveat: NOT COVERAGE. Off by default. If shown, outline only, no fill, labelled "sonar picture lies somewhere inside".

**`search.atsb_coverage_statistics`** and **`search.atsb_data_holidays`**: the figures of section 1.3, attached to layer 11 without geometry, so the inspector can show them beside the outline.

Grade for the outline: A is proposed because the geometry is Geoscience Australia's, moved by at most 10 m. The areas computed from it are D. If the index allows only one grade per object and counts any processing as derivation, use D with the same caveat.

## 3. What replaces the schematic strips and the ledger columns

- **Remove `search.atsb_strip_south`.** The measured outline covers all of it and more: the strip stopped at 39°S by latitude band and missed 16,143 km².
- **Keep `search.atsb_strip_north`, narrowed and renamed**, until a SAS outline is obtained: "Go Phoenix SAS search area, 32.8–35°S (approximate, from text)", grade D, widths from S01 p.95 (yellow area: 10 NM north-west, 13 NM south-east of the arc; orange area south of it: 23 NM and 17 NM), about 14,000 km² (S01 p.66). The present strip runs to 36°S, where the deep-tow outline now takes over; clip it at 35°S or where it meets the outline.
- `search_strips_schematic.geojson`: drop the southern ATSB strip; keep the First Principles strip and the narrowed northern strip.
- `search_coverage_ledger.csv`: replace `atsb_searched_width_nm_schematic`, `atsb_searched_area_km2_schematic` and `atsb_width_source` with, from `sonar_coverage_summary.csv` (section `latitude_band`):
  - `atsb_deep_tow_km2` (`area_km2`), grade D from A;
  - `atsb_auv_inferred_km2` (`auv_inferred_km2`);
  - `atsb_deep_tow_reach_nw_nm`, `atsb_deep_tow_reach_se_nm`;
  - `atsb_sas_km2`: empty, with the note "searched (S01 p.66; App. E); no outline published" for 38–32°S;
  - `atsb_note` (`note`).
- `coverage_summary.txt`: replace "ATSB sonar strip as approximated from text: 110017 km2" with "ATSB deep-tow outline (S17): 103,975 km²; inferred AUV strip 691 km²; SAS about 16,769 km² by difference, not outlined (reported total about 120,000 km²; Fugro 121,502 km²)".
- `score_hypotheses.py` tests "already searched" against the schematic strip (`atsb_sonar_strip_schematic`). It should test against `sonar.coverage.deep_tow` plus the inferred strip, and answer "not determinable" for points north of 35°S or east of the arc at 36–37.5°S that fall outside the outline but inside the widths of S01 p.95.

## 4. The layer-11 note

> Sonar search. The outline of Fugro's deep-tow sonar picture as published by Geoscience Australia (103,975 km² of the 120,000 km² searched), with its gaps of 100 m × 100 m and larger, and the 43 sonar contacts from the story map. Not drawn, because no outline is published: the ground searched by Go Phoenix and Dong Hai Jiu 101 with synthetic aperture sonar (about 16,800 km², mostly 32.8–35°S) and by AUV; one strip on the arc near 38.6°S is marked as AUV-searched by inference. The ATSB's own data holidays (568 km²) and lower-probability areas (2,510 km²) are known as totals only (S01 App. D Table 4.1). Status: partial.

## 5. The build_all step

After `build_ga_layers.py` (it reads `sonar_contacts_phase2.geojson` if present) and after `compute_arcs.py` and `score_hypotheses.py` (it reads `arcs.geojson` and `search_coverage_ledger.csv`):

```
["build_sonar_coverage.py", root, (lambda: have("raw/ga/phase2_coverage_wfs/MANIFEST.csv"), "no Phase 2 coverage outlines: run scripts/fetch_ga_phase2_coverage.py")],
```

- Command: `python -I scripts/build_sonar_coverage.py [archive root]`. About 10 seconds. Needs numpy; the other build scripts use the standard library only.
- Inputs: the three GeoJSON files in `data/raw/ga/phase2_coverage_wfs/`, `data/derived/arcs.geojson`, `data/derived/search_coverage_ledger.csv`, and optionally `data/derived/sonar_contacts_phase2.geojson`.
- Outputs: `sonar_coverage.geojson`, `sonar_coverage_summary.csv`, `sonar_coverage_validation.txt`.
- If the ledger's columns are changed as in section 3, the script still needs `lat_from`, `lat_to`, `arc7_length_km`, `area_within_25nm_km2` and `atsb_searched_area_km2_schematic`; the last is read only for the comparison column and that read should be removed with the column.
- The script fails if the download's ring counts change (6,758 parts, 41,485 rings, 242,890 vertices for layer 1). That is deliberate: a changed outline should be looked at.

## 6. README rows

Scripts:

```
scripts/build_sonar_coverage.py  the outline of Fugro's deep-tow sonar picture with its gaps, areas by latitude, checked against the ATSB report (S17, S01)
```

Derived files:

```
| `sonar_coverage.geojson`, `sonar_coverage_validation.txt` | Sonar coverage 2014–2017 as published by Geoscience Australia: the deep-tow outline (103,975 km²) with 134 gaps of 100 m × 100 m and larger, one strip inferred as AUV-searched, and two SAS product boxes that are not coverage. The SAS and AUV ground (about 17,500 km²) has no outline | A; inferred strip D |
| `sonar_coverage_summary.csv` | Deep-tow area by degree of latitude, holes by size, what the drawing leaves out, and the ATSB's coverage and data-holiday figures with pages | D; report rows A/B |
```

`data/sources.csv`, S17: add to the notes "L0 Coverage outlines of the 5 m imagery downloaded 2026-12-11 from the AusSeabed WFS into data/raw/ga/phase2_coverage_wfs/ (product eCat 120969, doi 10.4225/25/5b0cd3b139def)". The 5 m imagery is a separate catalogue record from the raw data S17 points to; a new source id for it would be cleaner.

## 7. Claims in the research files that this changes

`docs/research/02_searches.md`

| Claim | Correction | Page |
|---|---|---|
| §4 "About 120,000 km² searched to a stated detection confidence above 95% (S01 p.81)" | The sentence is on p.80 and says "nearly 120,000 km²". The ATSB's own breakdown is 97.4% above 95%, 2.1% at about 70%, 0.5% not covered. | S01 p.80; p.96 Figure 73 |
| §4 "Fugro's own total is 121,502 km² of side-scan (S27 p.14)" | Right, and it includes Dong Hai Jiu 101 and Go Phoenix. Fugro's own deep tow is 104,033 km², its AUV 700 km². | Fugro report p.14 (PDF p.225) |
| §4 "661 sonar contacts … (S01 p.91)" | The figures are right; the page is 90. | S01 p.90 |
| §4 "Coverage holes after infill … for example 5,026 shadow zones totalling 313 km²" | Full table: shadow 5,026 / 312.94 km²; terrain avoidance 146 / 218.79; equipment failure 88 / 17.1; off-track 8 / 19.2; lower probability 7,440 / 2,510.09. | Fugro report p.22 (PDF p.233) |
| §4 "Searched width … 38 NM inside and 41 NM outside the arc between 36°S and 39.3°S" | S01 gives 36 NM north-west and 41 NM south-east, and coverage "from latitudes 32.8S to 39.5S". The outline has the arc inside deep-tow coverage to 39.50°S. S06 p.14 was not re-read. | S01 p.95; p.72 |
| §6 "Commissioned 21 January 2018" (S22) | The Malaysian report says the agreement was made on 10 January 2018 and the search began on 22 January. Record as a variant. | S19 p.21 |
| §8 "The southern section (36–39.3°S) is covered wide and nearly gap-free" | Covered to 39.5°S on the arc. "Nearly gap-free" holds as a total (0.6% gaps, 1.5% lower confidence in the outer area; 0.2% and 1.1% in the indicative area), but gaps are not mapped. | S01 p.96 |
| §9 item 1 "Coverage polygons: ATSB sonar coverage and data holidays from … S17" | The deep-tow outline is now in the archive. The data-holiday and LPD polygons are not in the layers read; the ATSB's "sonar coverage geodatabase" (S01 p.87–88) is the thing to look for. SAS and AUV outlines are still missing. | – |

`docs/research/09_never_searched.md`

| Claim | Correction | Page |
|---|---|---|
| Status: "Only the ATSB campaign's data is public, and it has not been downloaded" | The outline of the deep-tow part (87% of the ATSB search) is downloaded and measured. | – |
| §2 "South of 39.3°S: not searched" | The arc is inside deep-tow coverage to 39.50°S; S01 says 39.5°S. | S01 p.72 |
| §2 "39.3–36°S: about 38 NM inside to 41 NM outside" | 36 NM and 41 NM in S01. Measured from this project's arc: 33 NM and 44–45 NM. | S01 p.95 |
| §2 "The ATSB strip as approximated here totals 110,000 km² against 120,000 km² reported, so the approximation is fair" | The total was fair; the distribution was not. The strip had nothing in 40–39°S (16,143 km² measured) and too little in 36–35°S. | – |
| §3b "A 1.5% rate across 120,000 km² would be about 1,800 km² … an extrapolation" | Not needed: the reported totals are 568 km² of data holidays (0.47%) and 2,510 km² of lower-probability areas (2.07%), 3,078 km² together. The extrapolation was 40% too low. | Fugro report p.22 (PDF p.233); S01 p.96 |
| §3b "Off-track gaps, equipment failures, terrain-avoidance lifts" | Add the confidence values: all four holiday kinds zero; LPD 50–90%, 70% nominal; elsewhere above 95%. | S01 p.95 |
| §5 "Ocean Infinity 2018 coverage … weekly progress reports were issued in 2018 (recalled, not verified)" | Verified that they existed: "the weekly updates provided by the MH370 Response Team". Still not in the archive. | S19 p.21 |
| §5 row 1 "ATSB sonar coverage polygons, with holes and low-detection patches … Public; not downloaded" | Deep-tow outline downloaded. Holiday and LPD polygons, SAS and AUV outlines: not found in the published layers. "With the first, second and fifth rows the ATSB part of the map becomes exact" no longer holds as written. | – |

## 8. Open doubts

1. **The AUV strip is an inference.** Equal area (691 against 700 km²) and two small figures. Fugro's 700 km² is for two vessels, the strip is one place. The 5 m AUV picture is published (it is one of the product's four layers) and would settle it. *Settled 2026-12-11: the AUV picture has data on 100.00% of the strip (690.88 of 690.88 km²); validation file, section 10.5 a. The strip feature is kept and carries `auv_picture_overlap_pct`; the measured outline of AUV data is `sonar.coverage.auv`.*
2. **The SAS ground is not outlined.** About 16,800 km², mostly 32.8–35°S. The 5 m Go Phoenix and Dong Hai Jiu 101 pictures would give it; they are in `MH370-Phase2-SOnarImagery-Backscatter-5m-2018.zip` on files.ausseabed.gov.au, size not checked. *Settled 2026-12-11: traced from the two pictures as `sonar.coverage.go_phoenix_sas` (14,623.5 km²) and `sonar.coverage.dhj_sas` (3,165.4 km²), grade D proposed. Both together 17,722 km², of which 15,743 km² lie outside the deep-tow outline; the reports' 16,769 km² (by difference) lies between the two. Validation file, sections 10.1 to 10.5.*
3. **Whether Fugro Equator's AUV work of 2016–17 is in layer 1** is not known. The layer name says deep tow; Fugro's matching figure includes it. *Answered 2026-12-11 as far as the data allows: the product's metadata says the four layers are split "according to the system used to acquire the data", so AUV data is in the AUV picture ("2015-2017"; the only AUV work of 2017 was the Fugro Equator's) and not in layer 1. The AUV picture has 2,059 km² of data west of the arc between 34.7°S and 36.1°S, where the report puts that work, nearly all of it on ground the deep tow had imaged. Pixels carry no vessel or date, so which AUV ground is the Fugro Equator's cannot be read from the pictures. Validation file, section 10.5 c.*
4. **What made each gap** is not known. Some straight-sided blocks look like missing picture pieces, not sea floor that was skipped.
5. **How Geoscience Australia built the outline** (tolerance, software) is not documented in the metadata read. The reading here rests on the grid spacing, the area match and the shape of the rings.
6. **The rings of the deep-tow drawing are not simple.** No two edges cross away from a vertex, but rings do touch themselves at vertices, and three pass through themselves there. Counted exactly by `scripts/build_sonar_coverage.py` (validation file, section 9; summary file, section `geometry`), in the deep-tow feature (146 rings, 9,566 vertices): 76 pinch points (a ring passes again through one of its own vertices), 21 spurs (a ring walks the same edge out and back), 21 vertices lying exactly on another edge of their own ring (at 20 different points), and 3 rings that pass through themselves at a vertex or along a stretch walked twice: rings 16, 21 and 54 of the main polygon, near 37.5723°S 88.9004°E, 37.8598°S 88.3964°E and 34.5412°S 93.1522°E. The 134 gap features are the same holes written again as polygons (ring n+2 of the main polygon is gap n), so the same flaws are counted there a second time: 74 pinch points, 21 spurs, 19 vertices on an edge (at 18 points), and gaps 014, 019 and 052 pass through themselves. Gap 009 has 10 pinch points, 3 spurs and 2 vertices on an edge but does not pass through itself (two tests agree: the side test at the vertex and the winding number beside every edge). The strip feature has none. The flaws come with Geoscience Australia's vertices and are not repaired, since no vertex is moved; a triangulator that needs strictly simple rings has to handle them, and the area of a ring that passes through itself is misstated by the small patch it encloses twice. The three outlines traced from the 5 m pictures (`sonar.coverage.auv`, `sonar.coverage.go_phoenix_sas`, `sonar.coverage.dhj_sas`) have none of the four: their rings only share single vertices with one another (6, 61 and 26 points), where two rings meet at a pixel corner.
7. **The Fugro Discovery end date** differs between sources: Fugro's report says deep-tow operations were completed on 11 August 2015 (p.4); S01 p.75 has the vessel leaving for "her final swing" in July 2016. The object's time range uses the Fugro Equator's last deep-tow day, which does not depend on this.
8. **The ATSB's reference arc** is not this project's. Reaches from the arc are from `arcs.geojson` at 40,000 ft.
