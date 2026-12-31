# many-town-ch

3D landmark package for Switzerland for [many.town](https://many.town).

![Landmark previews](preview.png)

## Contents

- **319 features** with 338 CC0-1.0 GLB models and two shopfront claims.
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
- **Zürich** (`ch/zh/zurich/`): Zürich Stadelhofen (station building, platforms 1–3, glazed roof and hillside promenade), ETH Hauptgebäude and Semper-Sternwarte, Universität Zürich main building, Europaallee bicycle station entrance, Limmatquai arcades at 42 and 46–52, Prime Tower, the four [Hardau II towers and pedestrian deck](SOURCES.md#zürich--hardau-ii), five Maagplatz neighbours, Uetliberg transmitter, Fraumünster, Grossmünster, St. Peter, Predigerkirche, Wasserkirche, Helmhaus, Rathaus and Opernhaus (roofs and spires follow the 2024 laser scan, façade details are inferred), Jelmoli (real lettering kept, no AI textures), Landesmuseum Zürich (with courtyard hole), Zürich HB (historic station, skylit steel train shed, timber-lined platform canopies and Europaallee entrance), Europaallee (promenade and 17 models across Baufelder A–H), Chinagarten Zürich (gates, pavilions, Wasserpalais, galleries, bridges, rockery and garden walls), Stadion Letzigrund (roof, stands, floodlights, eight-lane track and football pitch), Freibad Letzigraben (south ticket/changing wing, north changing wing, north entrance canopy, Max Frisch pavilion + terrace stair, stone drinking fountain), Zürich Saalsporthalle station (SZU railway bridge, two platforms with roofs, retaining walls; the map draws the tracks; shape measured, piers and details inferred)
- **Lugano** (`ch/ti/lugano/`): Viale Carlo Cattaneo lift pavilion, Lugano Centro bus terminal (with swissSURFACE3D canopy height claims), LAC Lugano Arte e Cultura, Centro Esposizioni Lugano (Padiglione Conza), Piscina coperta di Lugano, Lido di Lugano (Via Lido pavilion, entrance ramp, beach arcade/terrace, Via Foce pool house, boat storage, changing cabins), Club Canottieri Lugano, Circolo Velico Lago di Lugano, Porto Bello terrace, Cassarate shipyard & covered slip
- **Bissone** (`ch/ti/bissone/`): Lido Comunale Bissone entrance/changing rooms and open café
- **Pools, pitches, beaches, moorings and promenades** (`site` in `features.jsonl`): how each is laid out, with lamps, planting, boats and furniture. Lugano, Paradiso, Bissone, Freibad Letzigraben, Europaallee and the Chinagarten. Their models are in `models/shared` and `models/ch/*/props`
- **Paradiso** (`ch/ti/paradiso/`): 2 Via Geretta commercial shopfront claims (`ground.use`, `wall.colour`)

## Materials

GLBs use glTF metallic-roughness shading. Clear shop windows have sharp highlights, frosted glass diffuses them, and oxidized copper has a duller finish than bare metal. The finish estimates describe dry surfaces in daylight. Windows use opaque glazing where there is no interior. The map importer uses the material name and colour to choose a shared shader, so reflections can differ from those in a glTF viewer.

## Updates

[many.town](https://github.com/denysvitali/many-town) follows the package on `main`. To check what its importer sees, run `many-town unpack` on a repository archive with a top-level folder, then `many-town check` on the unpacked directory.

The map engine builds the sidewalks around landmarks. [Scan the published tiles](https://github.com/denysvitali/many-town/blob/main/docs/maps.md#checking-pavement-peaks-and-slopes) with `map-builder paving` for spikes or `map-builder paving slopes` for ramps against shopfronts. Compare heights across the whole sidewalk with nearby ground returns in swissSURFACE3D.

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
| [Stadt Zürich, Geomatik + Vermessung](https://data.stadt-zuerich.ch/dataset/geo_3d_mesh_2025_stadt_zuerich) | `CC0-1.0` | 3D-Mesh 2025 as a visual reference for Birmensdorferstrasse 123 and the USZ Betriebstrakt |
| [swisstopo swissBUILDINGS3D 3.0](https://www.swisstopo.admin.ch/en/landscape-model-swissbuildings3d-3-0-beta) | [swisstopo Free Geodata Terms of Use](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices) (`LicenseRef-swisstopo-OGD`) | Surveyed roof and building envelopes (2020–2025), LN02 elevations (`© swisstopo`) |
| [swisstopo swissSURFACE3D](https://www.swisstopo.admin.ch/en/height-model-swisssurface3d) | [swisstopo Free Geodata Terms of Use](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices) (`LicenseRef-swisstopo-OGD`) | Ground and canopy references in Zürich (2024), measured canopy heights in Lugano, platforms, roofs and track levels of Zürich Saalsporthalle (2018, 2024); roofs, spires and heights of the churches, Helmhaus, Rathaus and Opernhaus in Zürich (2024) (`© swisstopo`) |
| [SWISSIMAGE](https://www.swisstopo.admin.ch/en/orthoimage-swissimage-10) | [swisstopo Free Geodata Terms of Use](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices) (`LicenseRef-swisstopo-OGD`) | Aerial reference for placement, orientation and site layouts (© swisstopo) |
| [swisstopo swissALTI3D](https://www.swisstopo.admin.ch/en/height-model-swissalti3d) | [swisstopo Free Geodata Terms of Use](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices) (`LicenseRef-swisstopo-OGD`) | Kleinbasel ground references and service-area terrain elevations (© swisstopo) |
