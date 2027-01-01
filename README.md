# many-town-ch

3D landmark package for Switzerland for [many.town](https://many.town).

<details>
<summary>Browse the landmark previews</summary>

![Landmark previews](preview.png)

</details>

## Contents

- **420 features** with 439 CC0-1.0 GLB models and two shopfront claims.
- **Motorway service areas** — 58 models at 37 locations, including the shopping bridges at Pratteln, Würenlos and Knonaueramt, both Gotthard restaurants and the cantilever over the Lully ramp. [Coverage and sources](SOURCES.md#motorway-service-areas)
- **Basel and Bettingen** — Claraplatz and Untere Rebgasse, Claraturm, Neue Halle at Messeplatz, Messeturm, Badischer Bahnhof, Münsterplatz 14–18, seven Roche campus buildings along Grenzacherstrasse and the St. Chrischona transmitter
- **Bern and the Gurten** — Zytglogge, the adjoining Kramgasse arcades at 61–87 and the Gurten lookout
- **Geneva** — Quai des Bergues 23–31, Broken Chair, Jet d’Eau and the Eaux-Vives waterfront with jetties, crossings, marina, lighthouse and seasonal baths
- **Thun** — Freienhofgasse on the Aare island, Schloss Schadau and Schloss Thun with its neighbouring Schlossberg buildings, courtyard passages and garden walls
- **Lucerne** — Kapellbrücke, Wasserturm and the adjoining Rathausquai frontage
- **Lausanne** — Place de la Palud 7–11, Tour de Sauvabelin, Bel-Air Métropole and the Rue de Genève frontage in the Flon
- **St. Gallen and Winterthur** — northern Klosterhof and the Lagerplatz industrial halls
- **Fribourg and Sion** — Grand-Rue houses and the Rue du Grand-Pont blocks
- **Chur, Interlaken and Zermatt** — Hofsteig gate and courtyard, Postgasse houses and Hinterdorf timber buildings
- **Mountain sites** — Hotel Pilatus-Kulm, Rigi Kulm and Säntis transmitters, Niesen lookout and the Sphinx Observatory at Jungfraujoch. The map engine supplies the terrain.
- **[Zürich](#zürich)** — university and hospital campuses, the Old Town, Zürich-West, stations, sports grounds and skyline
- **Lugano** (`ch/ti/lugano/`): Viale Carlo Cattaneo lift pavilion, Lugano Centro bus terminal (with swissSURFACE3D canopy height claims), LAC Lugano Arte e Cultura, Centro Esposizioni Lugano (Padiglione Conza), Piscina coperta di Lugano, Lido di Lugano (Via Lido pavilion, entrance ramp, beach arcade/terrace, Via Foce pool house, boat storage, changing cabins), Club Canottieri Lugano, Circolo Velico Lago di Lugano, Porto Bello terrace, Cassarate shipyard & covered slip
- **Bissone** (`ch/ti/bissone/`): Lido Comunale Bissone entrance/changing rooms and open café
- **Pools, pitches, beaches, moorings and promenades** (`site` in `features.jsonl`): how each is laid out, with lamps, planting, boats and furniture. Lugano, Paradiso, Bissone, Freibad Letzigraben, Europaallee and the Chinagarten. Their models are in `models/shared` and `models/ch/*/props`
- **Paradiso** (`ch/ti/paradiso/`): 2 Via Geretta commercial shopfront claims (`ground.use`, `wall.colour`)

## Zürich

Select a landmark to open its view on the published map. The [models](models/ch/zh/zurich/) and [source notes](SOURCES.md#zürich--eth-hauptgebäude-architectural-detail) on `main` can be ahead of the latest world build.

- **ETH Zürich** — [Hauptgebäude](https://many.town/#47.375605,8.546115,540,57,-26) with its [tiled dome](https://many.town/#47.376142,8.548545,503.8,312,-22), lantern, glazed courts and [west portal](https://many.town/#47.376133,8.546500,454.3,75,12), [Polyterrasse and MM](https://many.town/#47.37642,8.54542,489,104,-19), Alumni-Pavillon, [Polybahn](https://many.town/#47.376671,8.545684,450,72,-9), [the Semper-Sternwarte](https://many.town/#47.377639,8.55110,504,318,-33) and its two neighbouring observatories, [CAB](https://many.town/#47.377884,8.547952,501,49,-26), [LFW](https://many.town/#47.377029,8.548211,497,49,-26) and [ETZ](https://many.town/#47.377045,8.55293,507.7,350,-20). The university quarter also includes [Universität Zürich’s Kollegiengebäude](https://many.town/#47.373950,8.547217,509,45,-19).
- **Hönggerberg** — [ETH’s HPP physics tower](https://many.town/#47.40713,8.51003,578,43,-10) and [Einsteinbrücke](https://many.town/#47.408596,8.50435,522,308,-3) over Emil-Klöti-Strasse.
- **[Universitätsspital](https://many.town/#47.37545,8.54912,616,32,-34)** — [Rämistrasse entrance](https://many.town/#47.376539,8.548889,457.35,70,9), emergency drive, ward blocks, lecture halls, [operating wing and helipad](https://many.town/#47.37662,8.55132,526,327,-46), laboratories, pathology, kitchen, staff restaurant, the Betriebstrakt roof garden, covered crossings, [Nord 1 and 2](https://many.town/#47.37805,8.54958,539,35,-18) and the [passage beneath the clinics](https://many.town/#47.379011,8.550127,472.16,136,1).
- **Zürich-West** — Prime Tower, five Maagplatz neighbours, [Mobimo Tower and the Renaissance Zürich Tower Hotel](https://many.town/#47.38749,8.51553,465,310,-12), [Zölly](https://many.town/#47.38616,8.51285,465,2,-13), [Fifty-One (Swisscom PFI51)](https://many.town/#47.387939,8.514989,420,359,-6), [Sheraton Zürich Hotel](https://many.town/#47.38994,8.50932,453,41,-7), [Toni-Areal](https://many.town/#47.392081,8.514874,523,236,-27), [Puls 5](https://many.town/#47.39195,8.51726,522,158,-35), [Schiffbau](https://many.town/#47.38858,8.51962,416,296,-5) and the [FREITAG store](https://many.town/#47.385346,8.51914,423,34,-4).
- **Industriequartier** — [Im Viadukt](https://many.town/#47.386775,8.524115,407,295,8) with 40 shop units and the [Markthalle](https://many.town/#47.38781,8.52718,447,255,-26), [Swissmill’s Kornhaus](https://many.town/#47.39078,8.52853,481,221,-9), the Stadtmühle, silos and [conveyor across Sihlquai](https://many.town/#47.38907,8.52728,409,314,15).
- **[Hardau](SOURCES.md#zürich--hardau-ii) and Wiedikon** — the four [Hardau II towers](https://many.town/#47.380300,8.512550,520,293,-17), their [pedestrian deck](https://many.town/#47.38083,8.50964,416,156,15), the [Bullingerstrasse footbridge and forecourt](https://many.town/#47.382055,8.509008,431,136,-18) and [Birmensdorferstrasse 123](https://many.town/#47.36972,8.52132,438,36,-27).
- **Skyline** — [Oerlikon One (former Swissôtel)](https://many.town/#47.41160,8.54324,496,149,-9) and the Uetliberg transmitter.
- **City centre** — [Urania-Sternwarte](https://many.town/#47.374585,8.539769,452,217,-10), Jelmoli with its original lettering, Landesmuseum with its open courtyard, the arcades at Limmatquai 42 and 46–52, Fraumünster, Grossmünster, St. Peter, Predigerkirche, Wasserkirche, Helmhaus, Rathaus and Opernhaus. Church roofs and spires follow the 2024 laser scan.
- **Stations** — Zürich HB with its skylit train shed, timber-lined canopies and Europaallee entrance, Europaallee’s promenade, bicycle station entrance and 17 buildings, Stadelhofen’s platforms, glazed roof and hillside promenade, and Saalsporthalle’s SZU bridge, retaining walls and covered platforms. The map draws the tracks at these stations. Both cars on the Polybahn to [Central](https://many.town/#47.376568,8.543754,417,96,4) are static.
- **Leisure** — Chinagarten gates, pavilions, Wasserpalais, galleries, bridges, rockery and walls, Stadion Letzigrund with stands, lights, eight-lane track and pitch, and Freibad Letzigraben with its changing wings, entrances, Max Frisch pavilion, terrace stair and drinking fountain.

## Materials

[Grossmünster](models/ch/zh/zurich/grossmuenster.glb) includes five embedded colour maps for sandstone walls, carved trim, clay tiles, sheet metal and wooden doors. See [surface sources](SOURCES.md#zürich--grossmünster).

GLBs use glTF metallic-roughness shading. Clear shop windows have sharp highlights, frosted glass diffuses them, and oxidized copper has a duller finish than bare metal. The finish estimates describe dry surfaces in daylight. Windows use opaque glazing where there is no interior. The map importer uses the material name and colour to choose a shared shader, so reflections can differ from those in a glTF viewer.

## Updates

[many.town](https://github.com/many-town/many-town) follows the package on `main`. To check what its importer sees, run `many-town unpack` on a repository archive with a top-level folder, then `many-town check` on the unpacked directory.

The map engine builds the sidewalks around landmarks. [Scan the published tiles](https://github.com/many-town/many-town/blob/main/docs/maps.md#checking-pavement-peaks-and-slopes) with `map-builder paving` for spikes or `map-builder paving slopes` for ramps against shopfronts. Compare heights across the whole sidewalk with nearby ground returns in swissSURFACE3D.

## Credit

- **Author:** Denys Vitali
- **Repository:** [https://github.com/denysvitali/many-town-ch/](https://github.com/denysvitali/many-town-ch/)

## Sources & Licences

What each place follows is in [SOURCES.md](SOURCES.md).

| Source | Licence | Notes |
| --- | --- | --- |
| [many-town-ch](https://github.com/denysvitali/many-town-ch/) (Denys Vitali) | `CC0-1.0` | Authored 3D landmark models and architectural interpretations |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | `ODbL-1.0` | Building footprints, courtyard rings, station and track layout, and OSM way/relation/node IDs (2026-12-26 to 2026-12-31) |
| [Amtliche Vermessung, Kanton Zürich](https://geolion.zh.ch/geodatensatz/3134) | [GIS-ZH Open Government Data](https://maps.zh.ch/help/index.html) (`LicenseRef-GIS-ZH-OGD`) | Piers at Einsteinbrücke and supports and ramp at the Hardau II crossing (© GIS-ZH, Kanton Zürich) |
| [Stadt Zürich, Geomatik + Vermessung](https://data.stadt-zuerich.ch/dataset/geo_3d_mesh_2025_stadt_zuerich) | `CC0-1.0` | 3D-Mesh 2025 as a visual reference for ETH and University of Zürich façades, Birmensdorferstrasse 123 and the USZ Betriebstrakt |
| [swisstopo swissBUILDINGS3D 3.0](https://www.swisstopo.admin.ch/en/landscape-model-swissbuildings3d-3-0-beta) | [swisstopo Free Geodata Terms of Use](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices) (`LicenseRef-swisstopo-OGD`) | Surveyed roof and building envelopes (2020–2025), LN02 elevations (`© swisstopo`) |
| [swisstopo swissSURFACE3D](https://www.swisstopo.admin.ch/en/height-model-swisssurface3d) | [swisstopo Free Geodata Terms of Use](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices) (`LicenseRef-swisstopo-OGD`) | Ground levels, façades, roofs, spires, canopies, bridges and railway profiles in Zürich (2018, 2024) and measured canopy heights in Lugano (`© swisstopo`) |
| [SWISSIMAGE](https://www.swisstopo.admin.ch/en/orthoimage-swissimage-10) | [swisstopo Free Geodata Terms of Use](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices) (`LicenseRef-swisstopo-OGD`) | Aerial reference for placement, orientation, roof equipment and site layouts (© swisstopo) |
| [swisstopo swissALTI3D](https://www.swisstopo.admin.ch/en/height-model-swissalti3d) | [swisstopo Free Geodata Terms of Use](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices) (`LicenseRef-swisstopo-OGD`) | Kleinbasel ground references and service-area terrain elevations (© swisstopo) |
