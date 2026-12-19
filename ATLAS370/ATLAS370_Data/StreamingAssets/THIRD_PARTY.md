# Third-party software and assets in the viewer

Each entry gives what is used, under which licence, and where the licence text is kept.

| What | Used for | Licence | Licence text |
|---|---|---|---|
| Oceana-URP, v2.0 for Unity 6 | Flight view: the ocean surface near the aircraft (below 400 m), its baked waves scaled to the sea state | Apache License 2.0 | `Docs/licenses/Oceana-URP-LICENSE.txt` |
| Boeing 777 model | Aircraft view: the airframe | GNU GPL v2 | `Assets/Atlas/Resources/Atlas/Models/Aircraft777/LICENSE.txt` |
| Lucide icons | Interface icons | ISC | `Assets/Atlas/Resources/Atlas/Icons/LICENSE-Lucide.txt` |
| IBM Plex Mono | Interface type | SIL OFL 1.1 | `Assets/Atlas/Resources/Atlas/Fonts/LICENSE-IBMPlexMono.txt` |
| Space Grotesk | Interface type | SIL OFL 1.1 | `Assets/Atlas/Resources/Atlas/Fonts/LICENSE-SpaceGrotesk.txt` |
| Noto Sans SC | Interface type (Chinese) | SIL OFL 1.1 | `Assets/Atlas/Resources/Atlas/Fonts/NotoSansSC-LICENSE.txt` |

## Oceana-URP

- **What the viewer uses:** Oceana's render feature, its compute and surface shaders, and its baked wave maps. They draw the
  sea surface in the Aircraft view's flight scene while the camera is between the water and 400 m above it.
- **How it is linked:** `Assets/Atlas/Viewer/Flight/AtlasFlightSeaFeature.cs` finds Oceana's feature by reflection. Without
  `Assets/Oceana` the viewer compiles and runs as before, with its own sea.
- **Changes made to it:** the three editor-only utility scripts (`ArrayPacker`, `MapPacker`, `SurfaceGenerator`) were moved
  to `Assets/Oceana/Editor`, so that a player build compiles. The viewer's copies of its settings and surface material are
  in `Assets/Oceana/Atlas`, with the radial surface mesh made by the menu (`FlightOceanaSurfaceRadial.asset`). Changed on
  16 Dec 2026, in `Assets/Oceana/Shaders/WaterSurface.shader` only, three properties whose defaults give upstream's look:
  `_GlareColor` multiplies the sun glare (upstream adds it as white; the viewer sets the key light's colour, golden at dawn);
  `_HeightMean` is taken from the baked height before it is scaled, so the surface lies round `_SeaLevel` (the mean sea
  level); `_EarthRadius` lowers each vertex by d^2/2R out to the horizon and, past it, onto the line from the eye through
  the horizon, so the surface ends at the computed sky's horizon and not above it (upstream's plane is flat). The radial
  mesh replaces upstream's plane (`Precomputed/Ocean_Plane.fbx`), whose four far corners cannot follow that drop. Changed
  again on 16 Dec 2026, in the same file: `_AtlasSky` (default 0, upstream's look) lights the front face as the viewer's own
  sea does (`AtlasFlightSea.shader`), so the far water's tone does not jump at the 400 m switch: the computed sky
  (`_SkyLut`, `_SkyTrans`, the viewer's global `_AtlasSky*` and `_AtlasRead*` values) mirrored with Schlick's Fresnel over
  the light out of deep water (`_WaterColor`, `_ReadWater`, copied from `FlightNearSea.mat`), then the air in front of it
  and the viewer's display curve; Oceana's own colour is kept where it shows foam or what is under the surface, and its
  glitter is added as before. `AtlasFlightSeaFeature` sets these on its copy of the material. Changed again on 17 Dec 2026,
  in the same file: `_AtlasGlint` (default 0, upstream's look) and `_GlintGain` add the viewer's own GGX glitter
  (`AtlasFlightSea.shader`'s `Specular`: the sun or reading light and the moon, roughness from the sea's Cox-Munk slope
  variance, `_GlintGain` copied from `FlightNearSea.mat`) in place of Oceana's glare, by the share `_AtlasGlint`, which
  `AtlasFlightSeaFeature` sets from 0 at 120 m to 1 at the 400 m switch (`FlightSea.OceanaGlintShare`). Oceana's wide
  glare had lit the near water at night about twice as bright as the viewer's sea just above the switch. Nothing else was
  changed.
- **On screen:** the caption reads "Ocean surface: Oceana-URP (Apache-2.0) baked waves, scaled to a generic 1.5 m sea; not
  from wave data". The wave pattern is illustrative. Only the significant wave height comes from the scenario (1.5 m
  generic, or Module D's value when it has one).
- **In git since 16 Dec 2026 (owner decision):** `Assets/Oceana` is committed; its textures, model and the two large generated assets (`Precomputed/PackArray.asset`, `Atlas/FlightOceanaSurfaceRadial.asset`) go through Git LFS (`.gitattributes`). The modified `Shaders/WaterSurface.shader` carries a change notice at its top, as Apache-2.0 §4(b) requires; the licence text is in `Docs/licenses/Oceana-URP-LICENSE.txt`.
- **Upstream:** https://github.com/ZloyKorovanovich/Oceana-URP, by the GitHub user ZloyKorovanovich, at commit
  5ac8adcb25dd28700cfc1f29221a18dc7f344bd9. The full source folder `Oceana/Assets/Oceana` was used, because the
  repository's `Oceana_v2.0_Unity_6.unitypackage` holds only the scripts and the foam map, with no shaders.
- **Licence:** the repository's LICENSE file (Apache-2.0, standard text, no copyright line filled in) is copied to
  `Docs/licenses/Oceana-URP-LICENSE.txt`. The repository has no NOTICE file. Before shipping, put that licence text and
  the list of changes above beside the Oceana files in each copy (Apache-2.0 section 4).
