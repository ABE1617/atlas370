# Credits

ATLAS 370 is built entirely from public data. This file lists the software, images and sources it uses and the licences they come under. Licence texts are in `LICENSES/` (and inside the program at `ATLAS370_Data/StreamingAssets/licenses`).

## Software and assets

| What | Used for | Licence | Licence text |
|---|---|---|---|
| Oceana-URP, v2.0 for Unity 6 | Flight view: the ocean surface near the aircraft (below 400 m), its baked waves scaled to the sea state | Apache License 2.0 | `Docs/licenses/Oceana-URP-LICENSE.txt` |
| Boeing 777 model and its Malaysia Airlines texture | Aircraft view: the airframe and its paint | GNU GPL v2 | `Assets/Atlas/Resources/Atlas/Models/Aircraft777/LICENSE.txt` |
| Lucide icons | Interface icons | ISC | `Assets/Atlas/Resources/Atlas/Icons/LICENSE-Lucide.txt` |
| IBM Plex Mono | Interface type | SIL OFL 1.1 | `Assets/Atlas/Resources/Atlas/Fonts/LICENSE-IBMPlexMono.txt` |
| Space Grotesk | Interface type | SIL OFL 1.1 | `Assets/Atlas/Resources/Atlas/Fonts/LICENSE-SpaceGrotesk.txt` |
| Noto Sans SC | Interface type (Chinese) | SIL OFL 1.1 | `Assets/Atlas/Resources/Atlas/Fonts/NotoSansSC-LICENSE.txt` |

- **Boeing 777 model (GPL-2.0-or-later):** the FlightGear 777 by Syd Adams, Justin Smithies and the other FlightGear authors, converted for this program. Its Malaysia Airlines texture (`Models/Liveries-200ER/MAS.png`, FGAddon revision 21865) was redrawn at 8192 x 8192 with the registration 9M-MRO; windows, doors and panel lines come from the same package's vector paint kit. The redrawn texture is under the same licence and is included as an image: `ATLAS370_Data/StreamingAssets/data/derived/models/aircraft_777_9m-mro_livery.png`. Source: https://sourceforge.net/p/flightgear/fgaddon/HEAD/tree/trunk/Aircraft/777/ . Licence: `LICENSES/Aircraft777-LICENSE.txt`.
- **Malaysia Airlines name and logo:** trademarks of their owner, not covered by the GPL, shown only because the real aircraft carried them. This project is not connected with, or endorsed by, Malaysia Airlines.
- **Oceana-URP (Apache-2.0):** https://github.com/ZloyKorovanovich/Oceana-URP (commit 5ac8adc), with modifications to the water surface shader. Licence: `LICENSES/Oceana-URP-LICENSE.txt`.
- Built with Unity. Unity runtime files are distributed under the Unity terms.

## Simulation engine

The simulations run in the ATLAS 370 engine, which is built into the program (`ATLAS370_Data/StreamingAssets/Engine/atlas370-engine.exe`). It is the project's Python code frozen with PyInstaller (GPL-2.0 with the bootloader exception, which places no condition on the frozen program) and contains Python and the open-source packages below. The full list with versions is `LICENSES/python/THIRD_PARTY_PYTHON.md`; each package's own licence files are beside it in `LICENSES/python/<package>/`.

| What | Licence |
|---|---|
| Python 3.14 | Python Software Foundation License (PSF-2.0) |
| NumPy, SciPy, pandas, Shapely, Matplotlib (PSF-based), Cartopy, contourpy, gsw | BSD-3-Clause (Matplotlib: its own PSF-based licence) |
| Numba, llvmlite | BSD-2-Clause (llvmlite also Apache-2.0 with LLVM exception, for LLVM) |
| PyArrow | Apache-2.0 |
| netCDF4, cftime, pyproj, SALib, Skyfield, PyYAML, pydantic, jsonschema | MIT |
| h5netcdf, xarray | BSD-3-Clause, Apache-2.0 |
| MCP Python SDK (mcp) | MIT |
| pywin32 | PSF |
| the netCDF-C, HDF5, PROJ and GEOS libraries inside netCDF4, pyproj and Shapely | their own permissive licences, shipped with those packages |

## Data notices

- Contains modified Copernicus Climate Change Service information (ERA5), 2026. Neither the European Commission nor ECMWF is responsible for any use of this information.
- Generated using E.U. Copernicus Marine Service Information (GLORYS12, GLOBAL_MULTIYEAR_PHY_001_030).
- Sentinel-2 cloudless 2016 by EOX IT Services GmbH (contains modified Copernicus Sentinel data 2016), CC BY 4.0.
- NASA Earth Observatory images; NOAA data (public domain, credit requested).
- Roads, coastline and buildings: © OpenStreetMap contributors, Open Database License (ODbL) 1.0, https://www.openstreetmap.org/copyright .
- Wikipedia material is CC BY-SA 4.0; Geoscience Australia, ATSB and CSIRO material is CC BY.
- Ocean currents: BRAN2020 Bluelink ReANalysis, CSIRO and the Bureau of Meteorology (Bluelink partnership), CC BY 4.0. Bundled with the simulations (seabed sets) and as the separate download `ATLAS370-ocean-currents-BRAN2020.zip` (surface currents for the drift simulation).
- Winds: NCEP/NCAR Reanalysis 1, NOAA Physical Sciences Laboratory, Boulder, Colorado, USA (public domain).
- Sea-floor depths: Geoscience Australia MH370 search bathymetry (150 m grid), CC BY 4.0; ETOPO 2022 15 Arc-Second Global Relief Model, NOAA National Centers for Environmental Information (public domain).
- Natural Earth land and coastline (public domain); World Magnetic Model 2010 (NOAA NCEI, US Government work); JPL planetary ephemeris DE421 (NASA JPL, US Government work).
- Air traffic control audio: released by the Government of Malaysia / Malaysia Airlines on 1 May 2014.

## Photos

| Subject | Author | Licence | Source |
|---|---|---|---|
| 9M-MRO taking off, Paris-CDG | Laurent ERRERA | CC BY-SA 2.0 | https://commons.wikimedia.org/wiki/File:Boeing_777-200ER_Malaysia_AL_(MAS)_9M-MRO_-_MSN_28420_404_(9272090094).jpg |
| 9M-MRO taking off, Los Angeles, Oct 2013 | Paul Rowbotham | CC BY-SA 2.0 | https://commons.wikimedia.org/wiki/File:9M-MRO_Boeing_777_Malaysia_Airlines_October_2013.jpg |
| 9M-MRO holding short at Narita | Kentaro Iemoto from Tokyo, Japan | CC BY-SA 2.0 | https://commons.wikimedia.org/wiki/File:Malaysia_Airlines_B777-200ER(9M-MRO)_(3780278171).jpg |
| 9M-MRO business class cabin | ÄM.203 | CC0 | https://commons.wikimedia.org/wiki/File:9M-MRO_Business_Class.png |
| Boeing 777-200ER flight deck (same type, not 9M-MRO) | Bill Abbott | CC BY-SA 2.0 | https://commons.wikimedia.org/wiki/File:Boeing_777-200ER_cockpit.jpg |
| Boeing 777 right flaperon on an in-service aircraft (exemplar) | Bruce C. Cooper (uploader) | Public domain | https://commons.wikimedia.org/wiki/File:Boeing_777_Wing_Flaperon_(Part_No._657_BB).jpg |
| Right horizontal stabiliser panel 'NO STEP' stencil, as found in Mozambique | Australian Government - Australian Transport Safety Bureau | CC BY 4.0 | https://commons.wikimedia.org/wiki/File:Debris_washed_ashore_in_Mozambique_(1).jpg |
| Inmarsat-3 series satellite (artist depiction) | NASA | Public domain | https://commons.wikimedia.org/wiki/File:Inmarsat-3_crop.jpg |
| Fugro Equator in the search area | ATSB, photo by Justin Baulch | CC BY 4.0 | https://commons.wikimedia.org/wiki/File:Fugro_Equator_operating_in_the_search_area_in_the_southern_Indian_Ocean_(1).jpg |
| Fugro Discovery leaving Fremantle, 2016 | Bahnfrend | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Fugro_Discovery,_Fremantle,_2016_(01).JPG |
| Go Phoenix back deck in heavy seas | Rayn Galloway, Joshua Philips | CC BY 4.0 | https://commons.wikimedia.org/wiki/File:GO_Phoenix_experiences_rough_sea_conditions_in_the_southern_Indian_Ocean_(1).jpg |
| Havila Harmony | Australian Transport Safety Bureau, image by Fugro. | CC BY 4.0 | https://commons.wikimedia.org/wiki/File:The_search_vessel_Havila_Harmony_(1).jpg |
| Seabed Constructor (Ocean Infinity) at Comodoro Rivadavia, 2017 | Argentina.gob.ar | CC BY-SA 2.5 ar | https://commons.wikimedia.org/wiki/File:Seabed_Constructor.jpg |
| EdgeTech DT-1 'Dragon Prince' deep-tow sonar on Fugro Discovery | ATSB, photo by ABIS Chris Beerens, RAN | CC BY 4.0 | https://commons.wikimedia.org/wiki/File:Dragon_Prince,_the_EdgeTech_DT-1_towfish_that_is_being_used_to_search_the_seafloor_for_MH370,_on_the_deck_of_Fugro_Discovery.jpg |
| Kongsberg HUGIN 4500 AUV in the water | ATSB, photo by Fugro | CC BY 4.0 | https://commons.wikimedia.org/wiki/File:The_HUGIN_4500_AUV_in_the_water.jpg |
| Bluefin-21 AUV on Ocean Shield, 14 Apr 2014 | Mass Communication Specialist 1st Class Peter D. Blair/U.S. Navy | Public domain | https://commons.wikimedia.org/wiki/File:Bluefin-21_14th_April_2014.jpg |
| US Navy Towed Pinger Locator 25 | U.S. Navy | Public domain | https://commons.wikimedia.org/wiki/File:Navy_Towed_Pinger_Locator.jpg |
| US Navy P-8A Poseidons at Perth Airport, Mar 2014 | U.S. Navy photo by Chief Mass Communication Specialist Keith DeVinney/Released | Public domain | https://commons.wikimedia.org/wiki/File:Three_P-8A_Poseidon_aircraft_from_Patrol_Squadron_(VP)_16,_at_Perth_Airport.jpg |
| US Navy P-3C Orion departing Kadena for the search, 9 Mar 2014 | Official U.S. Navy Page | Public domain | https://commons.wikimedia.org/wiki/File:A_P-3C_Orion_aircraft_assists_with_Malaysia_Airlines_flight_MH370_recovery_efforts.jpg |
| Side-scan sonar image of a 19th-century shipwreck found in the search area, Dec 2015 | Australian Transport Safety Bureau | CC BY 4.0 | https://commons.wikimedia.org/wiki/File:A_shipwreck_discovered_in_December_2015.jpg |
| Kuala Lumpur International Airport from the air | CK Tan | CC BY 3.0 | https://commons.wikimedia.org/wiki/File:Bird-eye_view_of_KLIA_and_KLIA2_-_panoramio.jpg |
| Southern Indian Ocean south-west of Perth from the ISS | NASA Johnson Space Center | Public domain | https://commons.wikimedia.org/wiki/File:A_cloudy_Indian_Ocean_southwest_of_Perth,_Australia_(iss072e769023).jpg |
| Right wing No. 7 flap support fairing with '676EB' stencil | Australian Transport Safety Bureau | CC BY 3.0 AU | ATSB, The Operational Search for MH370 (AE-2014-054, 3 Oct 2017), Figure 78; archive file data/raw/atsb/S01_ATSB_2017-10-03_Operational_Search_for_MH370.pdf |
| Right horizontal stabiliser panel 'NO STEP' | Australian Transport Safety Bureau | CC BY 3.0 AU | ATSB, The Operational Search for MH370 (AE-2014-054, 3 Oct 2017), Figure 79; archive file data/raw/atsb/S01_ATSB_2017-10-03_Operational_Search_for_MH370.pdf |
| Engine nose cowl segment with Rolls-Royce lettering | Australian Transport Safety Bureau | CC BY 3.0 AU | ATSB, The Operational Search for MH370 (AE-2014-054, 3 Oct 2017), Figure 77; archive file data/raw/atsb/S01_ATSB_2017-10-03_Operational_Search_for_MH370.pdf |
| Right outboard flap, inboard section (Pemba, Tanzania) | Australian Transport Safety Bureau | CC BY 3.0 AU | ATSB, The Operational Search for MH370 (AE-2014-054, 3 Oct 2017), Figure 81; archive file data/raw/atsb/S01_ATSB_2017-10-03_Operational_Search_for_MH370.pdf |
| Left outboard flap trailing-edge section with part numbers | Australian Transport Safety Bureau | CC BY 3.0 AU | https://www.atsb.gov.au/mh370-pages/updates/reports |
| Fibreglass-honeycomb piece from Sainte Luce, Madagascar | Australian Transport Safety Bureau | CC BY 3.0 AU | https://www.atsb.gov.au/mh370-pages/updates/reports |
| High-resolution multibeam bathymetry vs satellite-derived bathymetry, Broken Ridge | Australian Transport Safety Bureau | CC BY 3.0 AU | ATSB, The Operational Search for MH370 (AE-2014-054, 3 Oct 2017), Figure 28; archive file data/raw/atsb/S01_ATSB_2017-10-03_Operational_Search_for_MH370.pdf |
| ROV images of man-made objects found on the seabed (not MH370) | Australian Transport Safety Bureau | CC BY 3.0 AU | ATSB, The Operational Search for MH370 (AE-2014-054, 3 Oct 2017), Figure 72; archive file data/raw/atsb/S01_ATSB_2017-10-03_Operational_Search_for_MH370.pdf |

## Sources of the evidence data

The evidence shown is derived from these sources (positions, times, figures and short citations; the documents themselves are not included).

| Id | Title | Publisher | Date | Licence | Link |
|---|---|---|---|---|---|
| S01 | The Operational Search for MH370 (AE-2014-054, final report) | ATSB | 2017-10-03 | ATSB / CC BY | https://www.atsb.gov.au/node/102 |
| S02 | MH370 - Definition of Underwater Search Areas (26 Jun 2014, corrected 30 Jul 2015) | ATSB | 2014-06-26 | ATSB / CC BY | https://www.atsb.gov.au/node/7934 |
| S03 | MH370 - Flight Path Analysis Update | ATSB | 2014-10-08 | ATSB / CC BY | https://www.atsb.gov.au/node/7934 |
| S04 | MH370 - Definition of Underwater Search Areas (update) | ATSB | 2015-12-03 | ATSB / CC BY | https://www.atsb.gov.au/node/11607 |
| S05 | MH370 - Search and debris examination update (2 Nov 2016, amended Aug 2017) | ATSB | 2016-11-02 | ATSB / CC BY | https://www.atsb.gov.au/node/7934 |
| S06 | MH370 - First Principles Review (meeting 2-4 Nov 2016) | ATSB | 2016-12-20 | ATSB / CC BY | https://www.atsb.gov.au/node/652 |
| S07 | Debris examination reports 1-5 | ATSB | 2016-04-19 to 2016-10-07 | ATSB / CC BY | https://www.atsb.gov.au/media/5770117/debris-examination-mh370_19april2016.pdf (and media/5770425, 5771520, 5771521, 5771619; amended: 5773385-5773388) |
| S08 | Ashton, Shuster Bruce, Colledge, Dickinson: The Search for MH370. Journal of Navigation 68(1):1-22 | Cambridge University Press / Inmarsat | 2014-10-07 | CC BY 3.0 | https://www.cambridge.org/core/product/D2D1C4C99E7BFDE35841CFD70081114A |
| S09 | Davey, Gordon, Holland, Rutten, Williams: Bayesian Methods in the Search for MH370 (SpringerBriefs) | Springer / DST Group | 2016-07-15 | open access, non-commercial licence (see front matter) | https://link.springer.com/book/10.1007/978-981-10-0379-0 |
| S10 | Holland: MH370 Burst Frequency Offset Analysis and Implications on Descent Rate at End-of-Flight | DST Group / arXiv 1702.02432 | 2018 | arXiv licence | https://arxiv.org/abs/1702.02432 |
| S11 | Griffin, Oke, Jones: The search for MH370 and ocean surface drift (Part I), EP167888 | CSIRO | 2016-12-08 | CSIRO | https://www.atsb.gov.au/node/202 |
| S12 | Griffin, Oke, Jones: The search for MH370 and ocean surface drift - Part II, EP172633 (13 April 2017) | CSIRO | 2017-04-21 | CSIRO | https://www.atsb.gov.au/node/202 |
| S13 | Griffin, Oke: The search for MH370 and ocean surface drift - Part III, EP174155 | CSIRO | 2017-06-26 | CSIRO | https://www.atsb.gov.au/node/202 |
| S14 | Griffin, Oke: The search for MH370 and ocean surface drift - Part IV, EP177204 (3 October 2017) | CSIRO | 2017-10-03 | CSIRO | https://www.atsb.gov.au/node/202 |
| S15 | Summary of imagery analyses for non-natural objects in support of the search for Flight MH370 (Geoscience Australia Record 2017/13) | Geoscience Australia | 2017-08-16 | CC BY 4.0 | https://www.atsb.gov.au/node/102 |
| S16 | MH370 Search Phase 1 raw and processed datasets (ship multibeam bathymetry; GA-4421, GA-4422, GA-4430) | Geoscience Australia / NCI | 2017-07-14 | CC BY 4.0 | https://ecat.ga.gov.au/geonetwork/srv/api/records/19fc382c-6317-48d6-b174-4b4664fb10cd |
| S17 | The Search for Flight MH370 - Phase 2 raw and processed data (deep-tow and AUV sidescan, multibeam, SAS) | Geoscience Australia / NCI | 2018-06-28 | CC BY 4.0 | https://ecat.ga.gov.au/geonetwork/srv/api/records/11759ecd-b6ea-4e98-95fd-b966cd5735b3 |
| S18 | MH370 data release pages, FAQ and story map 'The data behind the search for MH370' | Geoscience Australia | 2018-06-28 | CC BY 4.0 | https://www.ga.gov.au/about/projects/marine/mh370-data-release |
| S19 | Safety Investigation Report MH370/01/2018 (Malaysian ICAO Annex 13 Safety Investigation Team), with appendices | Ministry of Transport Malaysia | 2018-07-02 | official publication | https://skybrary.aero/bookshelf/safety-investigation-report-malaysia-airlines-boeing-b777-200er-9m-mro-08-march-2014 |
| S20 | Factual Information: Safety Investigation for MH370 (584 pages) | Ministry of Transport Malaysia | 2015-03-08 | official publication | http://www.mh370.gov.my/en/media2/transcript/category/13-mh370-safety-investigation-public |
| S21 | Inmarsat signalling-unit log for MH370 (47 pages, released by DCA Malaysia) | DCA Malaysia / Inmarsat | 2014-05-27 | official release | http://www.dca.gov.my/mainpage/MH370%20Data%20Communication%20Logs.pdf |
| S22 | Timeline of significant actions - search for MH370 | Joint Agency Coordination Centre, Australian Government |  | not stated | https://infrastructure.gov.au/infrastructure-transport-vehicles/vehicles/aviation/joint-agency-coordination-centre/timeline |
| S23 | Conclusion of the search for Malaysian Airlines flight MH370 (statement) | Ocean Infinity | 2026-03-08 | not stated | https://oceaninfinity.com/news/conclusion-of-the-search-for-malaysian-airlines-flight-mh370/ |
| S24 | Latest MH370 seabed search yields no major discoveries after 7,236 sq km sweep (Bernama) | Malay Mail | 2026-01-21 | not stated | https://malaymail.com/news/malaysia/2026/01/21/latest-mh370-seabed-search-yields-no-major-discoveries-after-7236-sq-km-sweep/206144 |
| S25 | Search for missing Malaysia Airlines Flight MH370 resumes; and AeroTime report of MOT confirmation | Al Jazeera; AeroTime | 2026-12-07 | not stated | https://www.aljazeera.com/news/2026/12/7/search-for-missing-malaysia-airlines-flight-mh370-resumes |
| S26 | Malaysia Airlines Flight 370 (encyclopedia article) | Wikipedia | retrieved 2026-12-07 | CC BY-SA | https://en.wikipedia.org/wiki/MH370 |
| S27 | Fugro Volume 7 Summary Report (Appendix D of S01) | Fugro / ATSB | 2017 | ATSB / CC BY | https://www.atsb.gov.au/node/102 |
| S28 | MH370 operational search reports (index page) | ATSB |  | not stated | https://www.atsb.gov.au/node/102 |
| S29 | MH370 Data Review - Final Report (re-examination of sonar data around 33.177S 95.3E) | Geoscience Australia for ATSB | 2022-03-08 | CC BY 4.0 | https://www.atsb.gov.au/node/102 |
| S30 | Ulich, Godfrey, Iannello, Banks: The Final Resting Place of MH370 (2020); Godfrey drift analysis (2021) | independent authors | 2020-2021 | not stated | https://www.mh370search.com/?p=22 |
| S31 | Godfrey; Godfrey, Coetzee, Maskell: WSPR-based tracking reports | independent authors | 2021-2024 | not stated | https://www.airlineratings.com/articles/mh370-ground-breaking-report-reveals-location |
| S32 | Critiques of WSPR aircraft tracking | AIN Online; HamSCI discussion; EE World | 2021-2022 | not stated | https://ainonline.com/aviation-news/air-transport/2022-02-13/latest-aid-search-mh370-discounted |
| S33 | Lyne: Final two MH370 communications suggest controlled eastward descent. Journal of Navigation, doi:10.1017/S0373463324000262 | Cambridge University Press | 2024 | not stated | https://www.cambridge.org/core/product/3B8A244FB86B058D36A406BE6EB17345/core-reader |
| S34 | Blelly, Marchand: Analysis of Flight MH370 (v4a 2022; v2.0 2023) | independent authors | 2022-2023 | not stated | https://www.mh370-caption.net/ |
| S35 | Kristensen: How to find MH370? arXiv:1811.09315 | Aarhus University / arXiv | 2018 | arXiv licence | https://arxiv.org/abs/1811.09315 |
| S36 | Marchand et al.: Digital data behind ATSB 'MH370 path' (radar track points taken from the Geoscience Australia story map) | independent authors | 2024-04-10 | not stated | https://www.mh370-caption.net/ |
| S37 | Pattiaratchi, Wijeratne: drift modelling of MH370 debris | University of Western Australia | 2016 onward | not stated |  |
| S38 | Kadri et al. 2024, Scientific Reports, doi:10.1038/s41598-024-60529-1; Al-Qattan et al. 2023, AGU Advances; Vance 2018, MH370: Mystery Solved | various | 2018-2024 | not stated |  |
| S39 | ERA5 reanalysis: monthly averaged data on single levels (doi:10.24381/cds.f17050d7); hourly data on single levels; hourly data on pressure levels | Copernicus Climate Change Service / ECMWF | 1940 to present | Copernicus licence (accept on the dataset page) | https://cds.climate.copernicus.eu/how-to-api |
| S40 | GLORYS12 global ocean physics reanalysis (GLOBAL_MULTIYEAR_PHY_001_030) and global analysis and forecast (GLOBAL_ANALYSISFORECAST_PHY_001_024) | Copernicus Marine Service / Mercator Ocean International | 1993 to present | Copernicus Marine licence | https://data.marine.copernicus.eu/product/GLOBAL_MULTIYEAR_PHY_001_030/services |
| S41 | NCEP/NCAR Reanalysis 1, monthly means (10 m wind, sea-level pressure) | NOAA Physical Sciences Laboratory | 1948 to present | public domain (US Government) | https://psl.noaa.gov/data/gridded/data.ncep.reanalysis.html |
| S42 | Natural Earth 1:50m vectors: land polygons; admin-0 boundary lines (land) | Natural Earth | release v5.1.2 | public domain | https://www.naturalearthdata.com/downloads/50m-physical-vectors/ |
| S43 | FlightGear aircraft 'Boeing 777' (777-200ER exterior model), FGAddon revision 21865 | FlightGear project: Syd Adams, Justin Smithies and the authors named in its AUTHORS file | revision 21865 | GPL-2.0-or-later | https://sourceforge.net/p/flightgear/fgaddon/HEAD/tree/trunk/Aircraft/777/ |
| S44 | NASA 3D Resources: 'Space Systems Loral (SSL-1300)' communications satellite model | NASA |  | no copyright (NASA media usage guidelines) | https://github.com/nasa/NASA-3D-Resources |
| S45 | Air traffic control audio of MH370 released on 1 May 2014 (five files: Clearance Delivery, Ground, Tower, Approach, Radar) | Government of Malaysia / Malaysia Airlines | 2014-05-01 | none stated | http://www.malaysiaairlines.com/content/dam/malaysia-airlines/mas/Audio/ |
| S46 | Transcript of the communication between MH370 and air traffic control, released 1 April 2014 | Department of Civil Aviation Malaysia | 2014-04-01 | official publication | http://mh370.dca.gov.my/ |
| S47 | Yale Bright Star Catalogue, 5th Revised Edition (preliminary version), CDS catalogue V/50 | Hoffleit D., Warren Jr W.H.; Astronomical Data Center NSSDC/ADC (file served by the Smithsonian Astrophysical Observatory Telescope Data Center) | 1991 | none stated; the CDS asks that it be cited | http://tdc-www.harvard.edu/catalogs/bsc5.html |
| S48 | ETOPO 2022 15 Arc-Second Global Relief Model, surface elevation, six tiles S15E075 to S30E105 | NOAA National Centers for Environmental Information | 2022 | public domain (US Government work); NOAA asks that it be cited | https://www.ncei.noaa.gov/products/etopo-global-relief-model |
| S49 | New MH370 search in southern Indian Ocean yields no clues, says Transport Ministry (Bernama) | Malay Mail | 2026-03-08 | not stated | https://www.malaymail.com/news/malaysia/2026/03/08/new-mh370-search-in-southern-indian-ocean-yields-no-clues-says-transport-ministry/211805 |
| S50 | ETOPO 2022 15 Arc-Second Global Relief Model, surface elevation, four tiles N00E090, N00E105, N15E090, N15E105 | NOAA National Centers for Environmental Information | 2022 | public domain (US Government work); NOAA asks that it be cited | https://www.ncei.noaa.gov/products/etopo-global-relief-model |
| S51 | Inmarsat-3 F1 representative 3D model, built for this atlas from published descriptions | this project | 2026-12-11 | this project's own work |  |
| S52 | EOxCloudless 2016 (Sentinel-2 cloudless 2016), WMTS layer 's2cloudless', WGS84 tile grid, zoom 8, 9, 11 and 13 over 90-106 E, 3 S-14 N | EOX IT Services GmbH (contains modified Copernicus Sentinel data 2016 & 2017) | 2016-2017 imagery | CC BY 4.0 (the 2016 vintage only; the 2017-2025 layers are CC BY-NC-SA and are not used); attribution required wherever shown: 'EOxCloudless https://cloudless.eox.at by EOX IT Services GmbH (Contains modified Copernicus Sentinel data 2016 & 2017)' | https://cloudless.eox.at/license-non-commercial |
| S53 | Night Lights 2012 (VIIRS day/night band, Suomi NPP), NASA GIBS layer VIIRS_Night_Lights, time 2012-01-01, 500 m tile grid level 7, 90-106 E, 3 S-14 N | NASA Earth Observatory and NOAA National Geophysical Data Center; served by NASA GIBS | 2012 (composite of April and October 2012) | no restrictions (NASA data and imagery; credit requested: NASA Earth Observatory / NOAA NGDC) | https://earthobservatory.nasa.gov/features/NightLights |
| S54 | OpenStreetMap: aeroway features and buildings of KLIA; buildings of Sepang, Putrajaya, Cyberjaya and the south-east edge of Kuala Lumpur (boxes in scripts/fetch_flight_ground.py); the coastline (natural=coastline ways) in 1-7.5 N, 99.5-104.5 E (scripts/fetch_osm_coastline.py) | OpenStreetMap contributors | data as of 2026-12-11 | ODbL 1.0; attribution '(c) OpenStreetMap contributors' | https://www.openstreetmap.org/copyright |
| S55 | AIP Malaysia, WMKK (Kuala Lumpur International / Sepang) AD 2.12 Runway physical characteristics and AD 2.13 Declared distances, eAIP edition 2026-05-19 | Civil Aviation Authority of Malaysia (CAAM) | 2026-05-19 | official publication; not for operational use here | https://aip.caam.gov.my/aip/eAIP/2026-05-19/html/eAIP/WM-AD-2.WMKK-en-MS.html |
| S56 | MH370 Press Statement by Department of Civil Aviation Malaysia, 27 May 2014 (release of raw data) | Department of Civil Aviation Malaysia | 2014-05-27 | official publication | http://www.dca.gov.my/mainpage/MH370%20Press%20Statement%20by%20DCA%20-%2027%20May%202014.pdf |
| S57 | Media release: Resumption of MH370 search by Ocean Infinity in the Southern Indian Ocean | Ministry of Transport Malaysia | 2025-12-03 | official publication | https://www.mot.gov.my/en/media/press/press-release |
| S58 | Press release: Malaysia reaffirms commitment to finding MH370 through renewed search operations | Ministry of Transport Malaysia | 2026-12-07 | official publication | https://www.mot.gov.my/en/media/press/press-release |
| S59 | Final Report on the accident on 1st June 2009 to the Airbus A330-203 registered F-GZCP operated by Air France flight AF 447 Rio de Janeiro - Paris (English edition) | Bureau d'Enquetes et d'Analyses pour la securite de l'aviation civile (BEA) | 2012-07 | official publication (BEA) | https://bea.aero/ |
| S60 | Field S. B., Klaus M., Moore M. G., Nori F.: Chaotic dynamics of falling disks. Nature 388, 252-254, doi:10.1038/40817 | Nature (Macmillan) | 1997-07-17 | publisher copyright; author-hosted copy | https://www.nature.com/articles/40817 |
| S61 | Andersen A., Pesavento U., Wang Z. J.: Unsteady aerodynamics of fluttering and tumbling plates. J. Fluid Mech. 541, 65-90, doi:10.1017/S002211200500594X | Cambridge University Press | 2005-10 | publisher copyright; author-hosted copy | https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/unsteady-aerodynamics-of-fluttering-and-tumbling-plates/1FC26E817B4D5B91714C9875F070CF8D |
| S62 | BRAN2020 Bluelink ReANalysis, daily fields (ocean_u, ocean_v, ocean_temp, ocean_salt, ocean_eta_t, ocean_mld, ...), 1993-01 to 2023-12 | CSIRO / Bureau of Meteorology / Royal Australian Navy (Bluelink); served by NCI | 2020 onward | CC BY 4.0 (license.txt in the catalogue) | https://thredds.nci.org.au/thredds/catalog/gb6/BRAN/BRAN2020/catalog.html |
| S63 | NOAA Global Drifter Program 6-hour interpolated QC drifter data (ERDDAP dataset drifter_6hour_qc); Lumpkin R., Centurioni L. (2019) doi:10.25921/7ntx-z961 | NOAA AOML / NCEI | 1979-02-15 to 2025-06-18 (as served 2026-12-12) | CC BY 4.0 | https://erddap.aoml.noaa.gov/gdp/erddap/tabledap/drifter_6hour_qc.html |
| S64 | GEBCO_2026 Grid (15 arc-second global terrain model) and TID grid | GEBCO Compilation Group (IHO / IOC) | 2026 | public domain (GEBCO terms of use; citation requested) | https://www.gebco.net/data-products/gridded-bathymetry-data |
| S65 | World Magnetic Model 2010 (WMM2010) coefficient file WMM.COF and test values | NOAA National Geophysical Data Center / British Geological Survey | 2009-12-15 | US Government work (licence statement not checked on provider page) | https://www.ngdc.noaa.gov/geomag/WMM/DoDWMM.shtml |
| S66 | JPL planetary ephemeris DE421 (SPK file de421.bsp) | NASA Jet Propulsion Laboratory, Solar System Dynamics | 2008 | US Government work (licence statement not checked) | https://ssd.jpl.nasa.gov/ftp/eph/planets/bsp/ |
| S67 | GSHHG - A Global Self-consistent, Hierarchical, High-resolution Geography Database, version 2.3.7 (shapefiles) | Wessel P. (SOEST, University of Hawaii), Smith W. H. F. (NOAA) | 2017-06-15 | GNU LGPL (since 2.2.2) | https://www.soest.hawaii.edu/pwessel/gshhg/ |
| S68 | Natural Earth 1:10m physical vectors: coastline and land | Natural Earth | v5.1.x (files dated 2021-12 / 2022-05) | public domain | https://www.naturalearthdata.com/downloads/10m-physical-vectors/ |
| S69 | NCEP/NCAR Reanalysis 1, 4x-daily (6-hourly) fields: surface_gauss (uwnd.10m, vwnd.10m, T62 Gaussian 192x94), surface (slp, 2.5 deg), pressure (uwnd, vwnd, air, hgt on 17 levels, 2.5 deg) | NOAA Physical Sciences Laboratory | 1948 to present | public domain (US Government); PSL asks for acknowledgement | https://psl.noaa.gov/data/gridded/data.ncep.reanalysis.html |
| S70 | OpenAP aircraft performance library, v2.6.2 | TU Delft CNS/ATM | 2026-09-22 | LGPL-3.0 | https://openap.dev/ |
| S71 | NOAA Global Monitoring Laboratory Solar Calculator: page and script main.js (solar position algorithm) | NOAA Global Monitoring Laboratory (GML) | not stated (script retrieved 2026-12-12) | US Government work (NOAA GML web page) | https://gml.noaa.gov/grad/solcalc/ |
| S72 | fluids: fluid dynamics component of the Chemical Engineering Design Library (ChEDL), version 1.3.1; module fluids/drag.py (sphere drag correlations of Stokes, Clift-Grace-Weber, Morrison, Cheng; v_terminal) | Caleb Bell and contributors (PyPI) | version 1.3.1 (wheel retrieved 2026-12-12) | MIT | https://pypi.org/project/fluids/ |
| S73 | Shape Effects on Drag (Beginner's Guide to Aeronautics) | NASA Glenn Research Center | page last updated 2025-09-09 (archived 2026-02-13) | US Government work (NASA) | https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/shape-effects-on-drag/ |
| S74 | Wikipedia articles used as grade C corroboration by Module E: 'Drag coefficient' (rev 1383087274), 'Density' (rev 1390490787), 'Rolls-Royce Trent 800' (rev 1385875923) | Wikipedia | revisions of 2026-10-31, 2026-12-09, 2026-11-15 | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Drag_coefficient |
| S75 | GSW-Python 3.6.23 (TEOS-10 Gibbs SeaWater Oceanographic Toolbox): check values file gsw/tests/gsw_cv_v3_0.npz | TEOS-10 / GSW-Python developers | version 3.6.23 (installed in .venv) | BSD-3-Clause | https://www.teos-10.org/ |
| S76 | 14 CFR Part 25 (FAR 25), sections 25.303 Factor of safety, 25.337 Limit maneuvering load factors, 25.629 Aeroelastic stability requirements (eCFR text) | US Federal Aviation Administration / Office of the Federal Register (eCFR) | eCFR as archived 2025-02-02 (25.303), 2025-02-12 (25.337), 2025-02-04 (25.629) | US Government work (public domain) | https://www.ecfr.gov/current/title-14/chapter-I/subchapter-C/part-25 |
| S77 | AIP Malaysia, WMKK (Kuala Lumpur International / Sepang): AD 2.8 aprons and taxiways, AD 2.9 surface movement guidance and markings, AD 2.14 approach and runway lighting, AD 2.15 other lighting; charts AD 2-WMKK-2-1 (aerodrome), 2-3 (ground lightings and runway markings), 2-5 (ground lighting) and 2-10 (aircraft parking/docking chart, table 1); eAIP edition 2026-05-19 | Civil Aviation Authority of Malaysia (CAAM) | 2026-05-19 | official publication; not for operational use here | https://aip.caam.gov.my/aip/eAIP/2026-05-19/html/eAIP/WM-AD-2.WMKK-en-MS.html |
| S78 | Kuala Lumpur International Airport (encyclopedia article), revision 1391782273 | Wikipedia | revision of 2026-12-16 (retrieved 2026-12-18) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Kuala_Lumpur_International_Airport |
| S79 | Petronas Towers (encyclopedia article), revision 1391475436 | Wikipedia | revision of 2026-12-14 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Petronas_Towers |
| S80 | Kuala Lumpur Tower (encyclopedia article), revision 1391475569 | Wikipedia | revision of 2026-12-14 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Kuala_Lumpur_Tower |
| S81 | Telekom Tower (encyclopedia article), revision 1391475895 | Wikipedia | revision of 2026-12-14 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Telekom_Tower |
| S82 | Petronas Tower 3 (encyclopedia article), revision 1392982466 | Wikipedia | revision of 2026-12-23 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Petronas_Tower_3 |
| S83 | Tun Perak Tower (encyclopedia article), revision 1391477684 | Wikipedia | revision of 2026-12-14 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Tun_Perak_Tower |
| S84 | The Intermark (encyclopedia article), revision 1391477721 | Wikipedia | revision of 2026-12-14 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/The_Intermark |
| S85 | Maxis Tower (encyclopedia article), revision 1391652019 | Wikipedia | revision of 2026-12-15 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Maxis_Tower |
| S86 | Berjaya Times Square (encyclopedia article), revision 1391663178 | Wikipedia | revision of 2026-12-15 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Berjaya_Times_Square |
| S87 | List of tallest buildings in Kuala Lumpur (encyclopedia article), revision 1393161585 | Wikipedia | revision of 2026-12-24 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/List_of_tallest_buildings_in_Kuala_Lumpur |
| S88 | List of tallest buildings in Kuala Lumpur, as it stood before the flight (encyclopedia article), revision 586497732 | Wikipedia | revision of 2013-12-17 (retrieved 2026-12-25) | CC BY-SA 3.0 | https://en.wikipedia.org/wiki/List_of_tallest_buildings_in_Kuala_Lumpur |
| S89 | Ilham Tower (encyclopedia article), revision 1391476172 | Wikipedia | revision of 2026-12-14 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Ilham_Tower |
| S90 | List of tallest buildings in Malaysia, as it stood before the flight (encyclopedia article), revision 595106082 | Wikipedia | revision of 2014-02-12 (retrieved 2026-12-25) | CC BY-SA 3.0 | https://en.wikipedia.org/wiki/List_of_tallest_buildings_in_Malaysia |
| S91 | Pavilion Kuala Lumpur (encyclopedia article), revision 1384206930 | Wikipedia | revision of 2026-11-07 (retrieved 2026-12-25) | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Pavilion_Kuala_Lumpur |
| S92 | OpenStreetMap: buildings of central Kuala Lumpur (3.10-3.20 N, 101.64-101.76 E), and which of them were on the map at 16:47 UTC on 7 March 2014 | OpenStreetMap contributors | retrieved 2026-12-25 | ODbL 1.0; attribution '(c) OpenStreetMap contributors' | https://www.openstreetmap.org/copyright |
| S93 | Penang Bridge (encyclopedia article), revision 1391592449 | Wikipedia | revision as retrieved 2026-12-25 | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Penang_Bridge |
| S94 | Sultan Abdul Halim Muadzam Shah Bridge (encyclopedia article), revision 1369788840 | Wikipedia | revision as retrieved 2026-12-25 | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Sultan_Abdul_Halim_Muadzam_Shah_Bridge |
| S95 | Andaman Island, Penang (encyclopedia article), revision 1391297507 | Wikipedia | revision as retrieved 2026-12-25 | CC BY-SA 4.0 | https://en.wikipedia.org/wiki/Andaman_Island,_Penang |
