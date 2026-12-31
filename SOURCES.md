# Where the facts are from

What each place in this package follows, beside the licences in [README.md](README.md). Photographs were looked at to learn what a building looks like. None of them is in the package.

## Motorway service areas

The [Swiss national road service-area list](https://de.wikipedia.org/wiki/Liste_der_Rastst%C3%A4tten_im_Nationalstrassennetz_der_Schweiz) guided coverage. The 37 Swiss locations below exclude the closed Walensee site and Basel-Weil in Germany. The models cover the main restaurant or shop buildings, including separate directional buildings where mapped. Parking, picnic-only stops, pumps and detached fuel canopies are outside this set.

- A1 and A2 include La Côte, Bavois, Rose de la Broye, Grauholz, Deitingen, Gunzgen, Kölliken, Würenlos, Kemptthal, Forrenberg, Thurau, St. Margrethen, Pratteln, Luzern-Neuenkirch, Gotthard, Stalvedro, San Gottardo Sud, Bellinzona Nord and Sud, and Coldrerio.
- A3 through A14 add Herrlisberg, Fuchsberg, Glarnerland, Bergsboden, Weinland, Knonaueramt, Pieterlen, Münsingen, Lavaux, Le Chablais, Relais du Grand St-Bernard, La Gruyère, Rheintal, Heidiland, Viamala Thusis, Campagnola and St. Katharina.

Building rings and lane positions follow the [Swiss OSM extract](https://download.geofabrik.de/europe/switzerland.html) of 29 December 2026. Rheintal West uses a simplified surveyed ground ring and matches by outline. For 46 models, [swissBUILDINGS3D 3.0](https://data.geo.admin.ch/api/stac/v1/collections/ch.swisstopo.swissbuildings3d_3_0) informs the roof geometry or elevations. The others have inferred roofs. The [swisstopo height service](https://api3.geo.admin.ch/rest/services/height?easting=2619739&northing=1264108&sr=2056) supplies terrain references (© swisstopo). The three bridge buildings and Lully use LN02 anchors.

Facades, entries, support positions and finishes are interpretations. The yellow-orange panels and oval windows at [Pratteln](https://architekturbasel.ch/autobahnraststaette-pratteln-baselbieter-baukultur-21) and timber and glazing at [Gotthard](https://www.gotthardraststaette.ch/fileadmin/dateien/infrastruktur/Gotthard_Raststaette_Factsheet_Architektur_DE.pdf) follow architectural descriptions.

## Buildings

- Stadion Letzigrund follows the [OSM roof rings](https://www.openstreetmap.org/relation/2249574) and [pitch](https://www.openstreetmap.org/way/168927595). Roof slopes approximate swissBUILDINGS3D sheet 1091-14 (2025, © swisstopo). The infield sits about 45 cm above the [terrain sample](https://api3.geo.admin.ch/rest/services/height?easting=2680431&northing=1248534) to keep the track visible. The [stadium specifications](https://stadionletzigrund.com/en/stadion-letzigrund/fact-figures/) and [steel construction drawings](https://www.szs.ch/wp-content/uploads/2017/08/2007-03-04_1_d_Stadion-Letzigrund-Z%C3%BCrich.pdf#page=4) inform the eight lanes, 31 trusses and leaning floodlight masts. Seating, supports, solar panels and colours are interpretations from those references and [SWISSIMAGE](https://map.geo.admin.ch/#/map?lang=en&center=2680431,1248534&z=12&bgLayer=ch.swisstopo.swissimage&topic=ech).

- The Cattaneo lift pavilion and Lugano Centro bus station use OBJ models fitted to the mapped roof. Their heights and clearances use swissSURFACE3D. The [architect’s description](https://botta.ch/it/CITT%C3%80%20E%20TERRITORIO?idx=3) informs the structure of the terminal.
- LAC, Zürich HB and the Landesmuseum use edited [swissBUILDINGS3D 3.0](https://www.swisstopo.admin.ch/en/landscape-model-swissbuildings3d-3-0-beta) surfaces from [CityGML](https://data.geo.admin.ch/api/stac/v1/collections/ch.swisstopo.swissbuildings3d_3_0), [© swisstopo](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices). The OBJ headers identify each sheet, year and building. The roofs and walls follow the survey. Colours, glazing and smaller architectural details are interpretations. The render mesh replaces the generated exterior. The semantic map keeps the individual OSM footprints and passages.

- Jelmoli uses the roof survey from sheet 1091-41 (2025). It depicts the building before the current renovation. The curved wing and lettering follow the [Uraniastrasse façade](https://www.swissinfo.ch/ger/sps-erh%C3%A4lt-baubewilligungen-f%C3%BCr-jelmoli-haus-und-%22yond-campus%22/88364970). The corner canopy, clock and lights draw on the [architect’s photographs](https://www.tillatheus.ch/projekte/jelmoli-zuerich/). The shop displays are illustrative.

- Centro Esposizioni Lugano joins five footprints to match the [seven exhibition halls](https://luganoconventions.com/it/strutture/centro-esposizioni#planimetry). The roof heights and vaults come from sheet 1353-21 (2024). The [Conza pavilion](https://luganoconventions.com/it/strutture/centro-esposizioni#photogallery) faces [Viale Castagnola](https://ingegnerispp.ch/portfolio/riqualifica-viale-castagnola-e-viale-dei-faggi/) and the main [MAC 1 entrance](https://luganoconventions.com/it/strutture/centro-esposizioni/mac-1) faces the forecourt on the other side.

## Zürich HB, Europaallee and Chinagarten

- The Zürich HB Perronhalle uses the existing [OpenStreetMap outline](https://www.openstreetmap.org/way/107635528) and levels informed by [swissBUILDINGS3D sheet 1091-23](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2025_1091-23/swissbuildings3d_3_0_2025_1091-23_2056_5728.citygml.zip) (2025, © swisstopo). The 22 frame positions draw on the [structural study](https://www.ost.ch/fileadmin/dateiliste/97_daten/abstracts/b_d.decourten_f_2013.pdf). The six inner spans, rising outer canopies and leaning piers follow [Meili Peter’s sections](https://www.meilipeterpartner.ch/assets/projects/perrondaecher-hauptbahnhof-zuerich/060-Perrondaecher-Hauptbahnhof-Zuerich_Web.pdf) and [Architekturbibliothek’s photos](https://www.architekturbibliothek.ch/bauwerk/perrondaecher-zuerich-hauptbahnhof/).
- Visual references for the shed include the [aerial view](https://commons.wikimedia.org/wiki/File:Gleishalle_und_einen_Teil_des_Vorbahnhofs.jpg), [platform steelwork](https://commons.wikimedia.org/wiki/File:Z%C3%BCrich_Central_Station_in_2019.22.jpg), [Seat 61 station gallery](https://www.seat61.com/stations/zurich-hb.htm) and [Amstein + Walthert’s Europaallee entrance photos](https://amstein-walthert.ch/de/projekte/sbb-infrastruktur-hauptbahnhof-zuerich/). The timber soffits, ring lights, clocks, signage, furniture and passage entrances are simplified geometry. No photographs are embedded. The map supplies rails and platforms.
- Zürich HB tracks 3–18, the nine surface platforms and the buffer stops follow [OpenStreetMap](https://www.openstreetmap.org/#map=19/47.37853/8.53816) via the [BBBike Zürich extract](https://download.bbbike.org/osm/bbbike/Zuerich/). The [SBB station plan](https://cdnsource.sbb.ch/content/dam/infrastruktur/trafimage/bahnhofplaene/plan-zuerich-hb-a4.pdf.sbbdownload.pdf) shows sectors A and B. The positions of individual signs are estimates. The paired plates and clock follow [tracks 4 and 5](https://commons.wikimedia.org/wiki/File:Zurich_HB_(Ank_Kumar_Infosys)_23.jpg), the buffers follow [tracks 9 and 10](https://commons.wikimedia.org/wiki/File:Railway_station_Zurich_(2018).jpg) and the static IC 5 example follows a [2019 photograph of track 13](https://commons.wikimedia.org/wiki/File:Z%C3%BCrich_Central_Station_in_2019.05.jpg). Other platform screens are idle.
- Europaallee covers Baufelder A–H. Building footprints, parts, street alignment and lamp locations follow [OpenStreetMap](https://www.openstreetmap.org/#map=18/47.3784/8.5330). Roof levels draw on sheets 1091-23 and 1091-41 (2025). The stepped blocks and façade materials draw on [Anliker](https://www.anliker.ch/referenzen/hochbau/referenz-hochbau-emmenbruecke-europaallee-zuerich) and [PORR](https://www.worldofporr.com/1752020/stadtquartier-europaallee-zuerich-hauptbahnhof). Windows, cladding, roof equipment, paving finish and promenade widths are estimates.
- The [city’s Chinagarten guide and plan](https://www.stadt-zuerich.ch/content/dam/web/de/stadtleben/sport-und-erholung/dokumente/parkanlagen/chinagarten-deutsch.pdf) informed the gilded roofs, island pavilion, double hexagonal roof, square pavilion, galleries, water palace, gates, lattice walls and two bridges. [OpenStreetMap](https://www.openstreetmap.org/#map=20/47.35496/8.55195) supplies outlines, the 2.5 m wall height and the rockery location. Roof curves, painted joinery, stones and shrub groups are interpretations. The pond, island, paths and trees come from the map.

## Promenades

| Site and layout | Reference | Detail |
| --- | --- | --- |
| Viale Castagnola | [City of Lugano](https://www.lugano.ch/la-mia-citta/la-citta-si-racconta/progetti/viale-castagnola.html) and [project photographs](https://ingegnerispp.ch/portfolio/riqualifica-viale-castagnola-e-viale-dei-faggi/) | Red permeable concrete on the south side, pale joints, tree guards, lamps and summer planting |
| Via Geretta | [Paradiso street works](https://ingegnerispp.ch/portfolio/sistemazione-e-riqualifica-varie-strade-a-paradiso/) and [porphyry paving](https://www.laregione.ch/cantone/luganese/1522896/selciato-veicoli-sosta-vietata-paradiso) | Porphyry setts on both sides, shrubs in weathering steel planters and [shop windows](https://www.floracity.ch/situazione/) on the north side |

## Baths, marinas and pitches

| Region | Site and reference | Treatment |
| --- | --- | --- |
| ch-lugano, ch-ticino-south | [Lido di Lugano](https://www.lugano.ch/vivere-lugano/cultura-e-tempo-libero/lidi-e-piscine/lido-lugano/) | Summer layout with [eight Olympic lanes](https://www.swiss-aquatics.ch/wp-content/uploads/2023/12/3.1.7_d_Homologierte-Wettkampfbecken_V2023.pdf#page=6), [starting blocks](https://www.badi-info.ch/fotos/Ticino/Lugano_Lido_45p.htm), floodlights, stand, teaching and children’s pools, 1, 3, 5 and 10 m boards, beach furniture and floating dock. Seasonal equipment and colours are estimates. |
| ch-lugano, ch-ticino-south | [Via Lido pavilion](https://www.badi-info.ch/fotos/Ticino/Lido-Lido-Pavillon_84p.htm) and [Via Foce entrance](https://www.badi-info.ch/fotos/Ticino/Lugano-Lido-Entrata.htm) | Timber gable, folded flags and entrance ramp based on the [city archive](https://patrimonio.luganocultura.ch/oggetti/107023-lido-di-lugano) and [laRegione](https://www.laregione.ch/cantone/luganese/1833765/lido-stagione-primo-maggio-lugano). The red arcade, terrace, parasols and kiosk face the beach. The pool house has a separate passage, folded flags, a hand-lettered sign and an original swimmer mural. |
| ch-lugano, ch-ticino-south | [Club Canottieri Lugano](https://www.clubcanottierilugano.com/il-club-nuova) and [boat storage](https://www.lugano.ch/downloadCc?name=Messaggio_11886.pdf&type=messaggi&unid=197B8AFB0207D8F1C1258B34004087DA#page=2) | The two roof levels and the low folded roof follow swissBUILDINGS3D sheet 1353-21. Use absolute elevations here because the footprints reach the water. The terrace, loggia, doors and small craft in the basin are estimates. |
| ch-lugano, ch-ticino-south | [Piscina coperta](https://www.vitruvio.ch/00_vitruvio_20/autoweb/opera.php?id=734) | Pre-renovation reading of Rino Tami’s indoor pool. Sloped clerestory, full-height garden glazing, [snack bar](https://www.badi-info.ch/fotos/Ticino/Lugano-Piscina-Coperta_2.htm), recessed entrance and [earlier street sign](https://www.badi-info.ch/fotos/Ticino/Lugano-Piscina-Coperta.htm). The [city’s renovation proposal](https://www.lugano.ch/downloadCc?name=Messaggio_12695.pdf&type=messaggi&unid=88D9F344A334DD04C1258DCD00273C6B#page=3) describes the original layout. |
| ch-lugano, ch-ticino-south | [TC Lido](https://www.tclido.ch/) | The `pitch` entries fit the shared doubles court to mapped tennis polygons. Dimensions follow the [ITF rules](https://www.itftennis.com/media/7221/2024-rules-of-tennis-english.pdf#page=5). |
| ch-lugano, ch-ticino-south | [Circolo Velico Lago di Lugano](https://www.ticino.ch/it/commons/details/Circolo-Velico-Lago-di-Lugano/50634.html) | 155 moorings around the piers. The club and [Porto Bello terrace](https://cvll.ch/consumazione-e-pagamento-a-porto-bello/) use the roofs on sheet 1353-21. The boatyard shows dinghies on launching trolleys. |
| ch-ticino-south | [Cassarate marina](https://map.geo.admin.ch/#/map?lang=en&center=2718362,1095999&z=12&bgLayer=ch.swisstopo.swissimage&topic=ech) | 69 moorings with motorboats, covered boats and sailing boats. |
| ch-ticino-south | [Cassarate shipyard](https://www.rsi.ch/cultura/societa/L%E2%80%99officina-del-Ceresio--4011674.html) | The double gable and open shelter follow swissBUILDINGS3D sheet 1353-21. Two passenger boats lie outside. The larger uses the [Lugano’s dimensions](https://www.lakelugano.ch/media/110026/lugano1961_it.pdf#page=1) of 47.25 × 9.10 m. |
| ch-ticino-south | [Lido Comunale Bissone](https://bissone.ch/lido-comunale/) | [Seven lanes](https://www.cdt.ch/news/ticino/torna-il-sereno-sopra-il-lido-bissone-vince-la-causa-civile-295168), teaching basin, paddling fountain, benches, breakwater, swimming enclosure and [café](https://www.tio.ch/ticino/attualita/1924234/inaugurata-la-stagione-del-bar-lido-di-bissone) on sheet 1353-41 (2024). |
| ch-zurich, ch-zurich-area | [Freibad Letzigraben](https://www.stadt-zuerich.ch/de/stadtleben/sport-und-erholung/sport-und-badeanlagen/sommerbaeder/letzigraben.html) | [Five marked lanes](https://map.geo.admin.ch/#/map?lang=en&center=2680144,1248168&z=13&bgLayer=ch.swisstopo.swissimage&topic=ech), [1 and 3 m diving boards](https://commons.wikimedia.org/wiki/File:Letzigraben_Schwimmerbecken_2014_HAL_009948.jpg), [wave pool tower](https://commons.wikimedia.org/wiki/File:Letzigraben_Sprungturm_2014_HAL_009947.jpg), learner channel and children’s pool |

Outlines and IDs © OpenStreetMap contributors. Layout references [SWISSIMAGE © swisstopo](https://www.swisstopo.admin.ch/en/orthoimage-swissimage). The [poolside gallery](https://www.badi-info.ch/ti/lugano-lido-piscina.html) and the city photographs informed the stepped stands, timber pool house, red cabins, guard chairs and diving tower. No photos ship with these models. Fittings, deck widths, paint, building heights and colours are interpretations.

Letzigraben’s [entrance](https://www.badi-info.ch/fotos/schwimmbad/Zuerich-Letzibad.htm), [changing rooms](https://commons.wikimedia.org/wiki/File:Freibad_Letzigraben_Umkleiden_1947_Max_Frisch.JPG), wave pool shelters and [garden pavilion](https://commons.wikimedia.org/wiki/File:Freibad_Letzigraben_Pavillon_1947_Max_Frisch.JPG) use the [city plan](https://www.stadt-zuerich.ch/content/dam/web/de/stadtleben/sport-und-erholung/dokumente/badeanlagen/situationsplan-letzigraben.pdf) and [swissBUILDINGS3D sheet 1091-14](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2025_1091-14/swissbuildings3d_3_0_2025_1091-14_2056_5728.citygml.zip) (2025, © swisstopo). The beams, stairs, glazing and summer furnishings are interpretations from the photographs.

## Summit landmarks

The terrain comes from many.town. These four models use ground placement. OpenStreetMap supplies the building outlines for the transmitters and observatory. [SWISSIMAGE](https://www.swisstopo.admin.ch/en/orthoimage-swissimage-10) (© swisstopo) informed the locations and plan dimensions. The small fittings, colours and intermediate heights are interpretations.

- [Rigi Kulm](https://map.geo.admin.ch/#/map?center=2679506,1212256&z=12&bgLayer=ch.swisstopo.swissimage) follows the [tower photographs and dimensions](https://de.wikipedia.org/wiki/Sender_Rigi), including the spiral access, low viewing platform and stacked antenna galleries.
- [Säntis](https://map.geo.admin.ch/#/map?center=2744127,1234912&z=12&bgLayer=ch.swisstopo.swissimage) uses the [mast height and end diameters](https://de.wikipedia.org/wiki/Sender_S%C3%A4ntis). Only the transmitter is modelled.
- [Jungfraujoch](https://map.geo.admin.ch/#/map?center=2641910,1155282&z=12&bgLayer=ch.swisstopo.swissimage) depicts the [Sphinx Observatory](https://de.wikipedia.org/wiki/Sphinx-Observatorium). The domes and window bays are inferred. The surrounding terrace and cliff are excluded.
- [Niesen Kulm](https://map.geo.admin.ch/#/map?center=2616360,1166129&z=12&bgLayer=ch.swisstopo.swissimage) follows the triangular summit lookout above Lake Thun. The supports, railings and panorama tables are schematic.

## Genève — Jet d’Eau and Broken Chair

- [Jet d’Eau](https://www.openstreetmap.org/node/60018172) follows [SIG](https://ww2.sig-ge.ch/a-propos-de-sig/nous-connaitre/sites_expositions/jet_deau) for the 140 m jet and eight rotunda lights. [SWISSIMAGE](https://map.geo.admin.ch/#/map?center=2501001,1118136&z=13&bgLayer=ch.swisstopo.swissimage) informed the platform and nozzle layout. The [swisstopo height service](https://api3.geo.admin.ch/rest/services/height?easting=2501000.71&northing=1118136.26) gives 372.4 m at the anchor. Spray is static and fittings are approximate.
- [Broken Chair](https://www.openstreetmap.org/node/846279674) uses [Handicap International’s photographs and 12 m height](https://www.handicap-international.ch/en/broken-chair) for Daniel Berset’s sculpture. [SWISSIMAGE](https://map.geo.admin.ch/#/map?center=2499714,1119872&z=13&bgLayer=ch.swisstopo.swissimage) informed the alignment facing the Palais des Nations. Timber proportions and splinters are interpretations.

Positions © OpenStreetMap contributors. Aerial imagery and elevation © swisstopo.

## Basel and Bettingen

- [Roche-Turm (Bau 1)](https://de.wikipedia.org/wiki/Roche-Turm_(Bau_1)) follows the footprint, street alignment and asymmetric setbacks on [swissBUILDINGS3D 1047-43, 2024](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2024_1047-43/swissbuildings3d_3_0_2024_1047-43_2056_5728.citygml.zip). The white bands, blinds, entrance and roof fittings are interpretations. [Ground reference](https://api3.geo.admin.ch/rest/services/height?easting=2612727&northing=1267579).
- [Fernsehturm St. Chrischona](https://de.wikipedia.org/wiki/Fernsehturm_St._Chrischona) uses the mast centre and gallery dimensions from [swissBUILDINGS3D 1047-42, 2021](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2021_1047-42/swissbuildings3d_3_0_2021_1047-42_2056_5728.citygml.zip). The tripod, southern solar array, northern reservoir and dishes are simplified. The mast reaches 250.57 m above the [ground reference](https://api3.geo.admin.ch/rest/services/height?easting=2618695&northing=1269038).

Survey and elevations © swisstopo. Both outlines are simplified projections of the original models.

## Lucerne and Pilatus Kulm

- [Wasserturm](https://www.openstreetmap.org/way/35862663) uses the roof centre and eaves from [swissBUILDINGS3D 1150-41](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2024_1150-41/swissbuildings3d_3_0_2024_1150-41_2056_5728.citygml.zip). The regularized octagon follows the [Artillerieverein’s 39 m perimeter and 34.5 m height](https://www.avluzern.ch/images/turm/2021_Wasserturm-Informationen.pdf#page=3). The 433 m waterline is approximate. Stonework, timber gallery and roof details interpret [this view from the Reuss](https://commons.wikimedia.org/wiki/File:Kapellenbr%C3%BCcke_Luzern.jpg).
- [Hotel Pilatus-Kulm](https://pilatus.ch/en/hotels/hotel-pilatus-kulm) in Alpnach uses [way 38314865](https://www.openstreetmap.org/way/38314865) for the outline and [swissBUILDINGS3D 1170-12](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2024_1170-12/swissbuildings3d_3_0_2024_1170-12_2056_5728.citygml.zip) for the angled wings, stepped roof heights and lower base. Windows, veranda, entrance and finishes are inferred from the hotel’s aerial view.

Both sheets © swisstopo (2024), LV95 / LN02. Map data © OpenStreetMap contributors.

## Bern and the Gurten

- [Zytglogge](https://www.openstreetmap.org/way/39374439) follows the mapped gate and southeast stair turret. The [architectural description and photographs](https://en.wikipedia.org/wiki/Zytglogge#Exterior) inform the 24 m eaves, 54.5 m overall height, dials and copper lantern. The figures and astronomical dial are simplified and the west fresco is omitted.
- [Gurtenturm, Köniz](https://www.openstreetmap.org/way/92420402) uses the mapped circular footprint. [Lignum, pp. 34–35](https://www.lignum.ch/files/images/Downloads_deutsch/18_Ingenieurholzbauten.pdf#page=36) gives the 6.58 m diameter, twelve radial timber supports, 22 m deck and 25.5 m height. The spiral uses [Gurtenpark’s 121 steps](https://www.gurtenpark.ch/de-ch/freizeit/aussichtsturm) (OSM lists 122). Bracing, stair alignment and finishes are approximate.

## Zürich skyline

Placement and simplified roof outlines use 2025 swissBUILDINGS3D 3.0 © swisstopo, converted from LV95 to true north. Both original models use local ground level.

- Prime Tower uses the eight corners on [sheet 1091-23](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2025_1091-23/swissbuildings3d_3_0_2025_1091-23_2056_5728.citygml.zip). The 126 m height and stepped cantilevers follow [Gigon/Guyer’s plans and sections](https://www.gigon-guyer.ch/de/project/prime-tower-annexbauten/). Glazing tones, entrances and roof equipment interpret the [exterior](https://commons.wikimedia.org/wiki/File:Zurich_Prime_Tower.jpg).
- Fernsehturm Uetliberg uses the cabin centre and radius on [sheet 1091-32](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2025_1091-32/swissbuildings3d_3_0_2025_1091-32_2056_5728.citygml.zip). The three ribs, flared cabin and 186.7 m assembly follow the [technical description](https://de.wikipedia.org/wiki/Fernsehturm_Uetliberg). Galleries, aerials and warning bands are estimates from the [tower photograph](https://commons.wikimedia.org/wiki/File:Zuerich_Uetliberg_Sendeturm.jpg).

## Thun, Bern

Footprints, orientation, LN02 ground points and roof dimensions follow [swissBUILDINGS3D 3.0, sheet 1207-23](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2021_1207-23/swissbuildings3d_3_0_2021_1207-23_2056_5728.citygml.zip) (2021, © swisstopo). The LV95 ground polygons were simplified and transformed to WGS84.

- [Schloss Thun](https://commons.wikimedia.org/wiki/File:SchlossThun.jpg) (F8124400) covers the keep with four round turrets and a steep tiled hip roof. The adjoining court buildings are excluded.
- [Schloss Schadau](https://commons.wikimedia.org/wiki/File:Schloss_Schadau_am_Thunersee.jpg) (B987152E) includes the [lake façade](https://commons.wikimedia.org/wiki/File:Schloss_Schadau_1.jpg), veranda, balconies, gables and slate spires.

Both models are original interpretations. Openings, colours, finials and ornamental details are approximate.

## Lausanne

Both models use roof centres from [swissBUILDINGS3D 3.0, sheet 1243-14 (2020, © swisstopo)](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2020_1243-14/swissbuildings3d_3_0_2020_1243-14_2056_5728.gdb.zip), checked against [SWISSIMAGE](https://map.geo.admin.ch/#/map?lang=en&center=2538619,1154088&z=12&bgLayer=ch.swisstopo.swissimage&topic=ech). Outlines follow the modelled portions.

- [Tour de Sauvabelin](https://fr.wikipedia.org/wiki/Tour_de_Sauvabelin) follows the published 19 m foundation, twin 151-step flights, 30.2 m deck and 35.2 m roof. The 670 m base follows the published deck elevation. Timber spacing, stair pitch and railing details approximate the photographs.
- [Tour Bel-Air](https://fr.wikipedia.org/wiki/Tour_Bel-Air) covers the tower and entrance block facing Place Bel-Air, excluding the long western wings of the [Métropole complex](https://www.espazium.ch/fr/actualites/structure-de-la-tour-bel-air). The survey sets the orientation and crown height above [Rue de Genève](https://api3.geo.admin.ch/rest/services/height?easting=2537865&northing=1152601). Windows, blinds and portico details interpret the photographs.

## Bern · Kramgasse south arcade

- Eight adjoining houses from [Brunnerhaus, 85–87](https://www.openstreetmap.org/way/39022174) to [number 71](https://www.openstreetmap.org/way/39022190) follow [OpenStreetMap footprints and address nodes](https://www.openstreetmap.org/#map=20/46.94784/7.44855). Street levels and individual roof sections approximate [swissSURFACE3D Raster 2600-1199, 2023](https://data.geo.admin.ch/ch.swisstopo.swisssurface3d-raster/swisssurface3d-raster_2023_2600-1199/swisssurface3d-raster_2023_2600-1199_0.5_2056_5728.tif) (© swisstopo).
- The [eastward street view](https://commons.wikimedia.org/wiki/File:Bern_-_panoramio_(122).jpg) informs the corner bay, grouped windows, iron rails and arches. [Bern’s conservation report, pp. 133–134](https://www.bernhard-furrer.ch/wp-content/uploads/2016/04/Denkmalpflege-in-der-Stadt-Bern_1993-1996.pdf#page=133) describes the separate entrance and window treatment at 83. Arcade depths, shopfronts, finishes, dormers and rear wings are interpretations.

## Basel · Roche campus along Grenzacherstrasse

[Roche’s numbered plan, p. 6](https://assets.roche.com/f/164639/75b49e525c/20201014-suedareal-update-presse.pdf#page=6) identifies Bauten 2, 29, 31, 52, 92 and 95. Positions, rotations, Bau 2’s north setbacks and the stepped plant rooms on 29 and 31 follow [swissBUILDINGS3D 1047-43, 2024](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2024_1047-43/swissbuildings3d_3_0_2024_1047-43_2056_5728.citygml.zip). Ground levels use the [height service](https://api3.geo.admin.ch/rest/services/height?easting=2612699&northing=1267652). [SWISSIMAGE](https://map.geo.admin.ch/#/map?lang=en&center=2612738,1267660&z=12&bgLayer=ch.swisstopo.swissimage) informed roofs and shows the cleared Bau 34 plot. Geodata © swisstopo.

[Bau 52, p. 11](https://www.ikg.unibe.ch/unibe/portal/fak_historisch/dkk/ikg/content/e40069/e40070/e581209/e904199/e905528/DokumentationundStellungnahmeRocheSdarealOkt2020_ger.pdf#page=11) informed the green spandrels and stone ends, [ZPF’s Bau 95 photographs](https://www.zpfing.ch/de/projekte/projekteliste/020_roche_bau95.html) the glass grid and lime panels, and [Herzog & de Meuron](https://www.herzogdemeuron.com/projects/100-roche-pharma-research-building-92/) the nine levels and varied shades of Bau 92. Entrances, number plates, window divisions, colours and roof equipment are interpretations.

## Zürich-West · Maagplatz

Five neighbours of Prime Tower use simplified roof outlines, canopy extent and relative roof levels from [swissBUILDINGS3D 3.0, sheet 1091-23](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2025_1091-23/swissbuildings3d_3_0_2025_1091-23_2056_5728.citygml.zip) (2025, © swisstopo). Each model uses local ground and true north.

- [Prime Tower Areal](https://www.primetower.ch/areal/) and [Gigon/Guyer’s plans and photographs](https://www.gigon-guyer.ch/project-group/maag-areal/) informed Cubus’s projecting glass screens, Diagonal’s steel window grids and Platform’s ribbon glazing, recessed courts and double-height passage towards Hardbrücke station.
- The [city’s industrial heritage account](https://www.stadt-zuerich.ch/de/planen-und-bauen/bauvorschriften-und-planerische-grundlagen/denkmalpflege-gartendenkmalpflege/denkmalpflege/gute-beispiele/industriegebaeude-und-kulturbetriebe/tonhallte-maag-zahnradstrasse-12.html) and [MAAG Halle plan](https://www.maag-halle.ch/) informed the Härterei workshops, narrow stair windows and adjoining hall complex. Window spacing, finishes, loading bays, rooflights, plant and canopy supports are interpretations.

## Lucerne · Kapellbrücke and Rathausquai

The [covered bridge](https://www.openstreetmap.org/way/396669328) follows the bends and roof elevations of [swissBUILDINGS3D 1150-41](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2024_1150-41/swissbuildings3d_3_0_2024_1150-41_2056_5728.citygml.zip) (© swisstopo, 2024, LV95 / LN02). The [Reuss view](https://commons.wikimedia.org/wiki/File:Kapellenbr%C3%BCcke_Luzern.jpg), [north entrance](https://www.desalpes-luzern.ch/wp-content/uploads/ID_17090005_Bruecke.jpg) and [Swiss Timber Bridges](https://www.swiss-timber-bridges.ch/detail/130) informed the timberwork, stone supports and flower boxes. Deck height, steps, pier spacing and the tower-side kiosk are estimates. The truss panels omit the paintings.

The same survey supplies simplified adjoining wall lines and roof profiles for [Hotel des Alpes](https://www.openstreetmap.org/way/87220887), the [narrow painted house](https://www.openstreetmap.org/way/87221152), [Haus Schwytzer von Buonas](https://www.openstreetmap.org/way/87220762) and [Engelbergerhaus](https://www.openstreetmap.org/way/87220838). The hotel’s [daylight](https://www.desalpes-luzern.ch/wp-content/uploads/JHribar_16040051.jpg) and [evening](https://www.desalpes-luzern.ch/wp-content/uploads/JHribar_17080074.jpg) views informed the balconies, dormers, shutters and signage. The mural is symbolic. Rear façades and quay level are inferred. Bridge outline and matching IDs © OpenStreetMap contributors.

## Bel-Air and the Flon, Lausanne

The six additions follow [swissBUILDINGS3D sheet 1243-14 (2020, © swisstopo)](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2020_1243-14/swissbuildings3d_3_0_2020_1243-14_2056_5728.gdb.zip) and [SWISSIMAGE](https://map.geo.admin.ch/#/map?lang=en&center=2537810,1152622&z=11&bgLayer=ch.swisstopo.swissimage&topic=ech). Outlines describe modelled portions including the covered docks and leaving the gallery passage clear. Base levels approximate terrain along [Terreaux](https://api3.geo.admin.ch/rest/services/height?easting=2537812&northing=1152676) and [Genève](https://api3.geo.admin.ch/rest/services/height?easting=2537806&northing=1152621).

- The [Métropole complex](https://www.espazium.ch/fr/actualites/structure-de-la-tour-bel-air) continues west from the existing tower in three sections. The two street wings and western return include the stepped terraces, lower courtyard roofs and glazed canopy. Bay spacing, shopfronts and roof plant interpret the [view from the Flon](https://flon.ch/fr/a-propos-du-flon/quartier/architecture-design/).
- [Les Jumeaux, rue de Genève 19 and 21](https://www.architectes.ch/fr/reportages/les-jumeaux-70166) follow the renovation photographs for terracotta render, corner masonry, ironwork, loading docks and the glazed gallery, divided at its ridge. [Rue de Genève 17](https://magasin-musique.ch/contact/) follows the survey for the offset roof lantern. Its windows and entrances are estimates. Addresses checked against the [federal address register](https://api3.geo.admin.ch/rest/services/api/SearchServer?searchText=rue%20de%20gen%C3%A8ve%2017%20lausanne&type=locations&origins=address&sr=2056&limit=1).

## Genève — Quai Gustave-Ador to the Phare des Eaux-Vives

- [SWISSIMAGE © swisstopo](https://map.geo.admin.ch/#/map?center=2501060,1118060&z=10&bgLayer=ch.swisstopo.swissimage) and [OpenStreetMap contributors](https://www.openstreetmap.org/#map=18/46.2067/6.1569) locate the stone jetty, rotunda access, stepped crossing, [mooring fingers](https://www.openstreetmap.org/way/25797531) and promenade. Lake structures share a [372.1 m LN02 reference](https://api3.geo.admin.ch/rest/services/height?easting=2501050&northing=1118082). Deck levels, revetment, piles and fittings are estimates.
- [INGENI](https://ingeni.ch/fr/projects/passerelle-du-jet-d-eau/) documents the oak pontoon and seating. The [12 m movable span](https://www.istructe.org/structural-awards/projects/2017/the-new-mobile-walkway-of-geneva-s-jet-d-eau/) is shown flat beside the old steps. The [1911 harbour light](https://phare-des-paquis.ch/galerie/) has a red lens, spiked gate and [octagonal tower](https://www.ibiblio.org/lighthouse/che.htm). The roof profile and finial are inferred.
- The [city’s summer scheme](https://www.geneve.ch/document/bains-jet-deau-cest-parti-communique-presse-ville-geneve) and [photo gallery](https://www.geneve.ch/bains-jet-eau) inform the [floating baths](https://www.openstreetmap.org/way/1561086831), two 10 × 27 m pools, gangway, refreshment counter and changing cabins. The seasonal buildings’ footprints, roof pitches and finishes are approximate.

## Thun, Schlossberg courtyards

Eleven additions around the keep use [swissBUILDINGS3D 3.0, sheet 1207-23](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2021_1207-23/swissbuildings3d_3_0_2021_1207-23_2056_5728.citygml.zip) (2021, © swisstopo) for simplified LV95 outlines, LN02 ground levels, passages and roof profiles. The survey IDs below are prefixes.

- South wing and gate tower D5D413, eastern court wing 974164 and north link 2B7B98. The [hotel courtyard photographs](https://www.schlosshotelthun.ch/de/restaurant/schlosshof.html) show the glazed arches and projecting metal window boxes. The [south elevation](https://www.schlosshotelthun.ch/) informed shutters and dormers.
- Gallery 0772A1, garden house EA89E4, tower house A2EBF3, eastern house D2B2BE, garden pavilion 779B57 and walls 6F8B5B, 7B7E61 and 75AEF4. The [oblique view from the south](https://commons.wikimedia.org/wiki/File:SchlossThun_6385.jpg) shows the timber gallery, roof forms and pavilion annex.

Names are descriptive. Façade rhythms, colours, arch clearances, wall finishes and less visible elevations are interpretations. The photographs are visual references only.

## Bern · Kramgasse 69–61 and Finstergässchen

- [OpenStreetMap](https://www.openstreetmap.org/#map=20/46.94781/7.44915) supplies the five footprints, addresses and [Finstergässchen passage](https://www.openstreetmap.org/way/686055433) through number 65. Street levels, roof sections and lower rear wings approximate [swissSURFACE3D Raster 2600-1199](https://data.geo.admin.ch/ch.swisstopo.swisssurface3d-raster/swisssurface3d-raster_2023_2600-1199/swisssurface3d-raster_2023_2600-1199_0.5_2056_5728.tif) (2023, © swisstopo).
- The [Kirchberger-Haus photograph](https://commons.wikimedia.org/wiki/File:Bern_Kirchbergerhaus-2.jpg) informs the six bays, pilasters, shield, ironwork and striped soffit. The [1949 shopfront at 63](https://commons.wikimedia.org/wiki/File:Stadtarchiv-Bern_SAB_1038_16_5_332-Kramgasse_63_08.05.1949.jpg) and [Kramgasse streetscape](https://commons.wikimedia.org/wiki/File:Kramgasse,_Bern_1.jpg) inform recessed glazing and detailing. Shop layouts, dormers, passage widths and finishes are interpretations.

## Basel · Münsterplatz 14–18

The five square-facing houses follow the street line, party walls and ridge heights of [swissBUILDINGS3D 1047-43, 2024](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2024_1047-43/swissbuildings3d_3_0_2024_1047-43_2056_5728.citygml.zip). Placement was checked against the [official building addresses](https://api3.geo.admin.ch/rest/services/api/SearchServer?searchText=Basel%20M%C3%BCnsterplatz%2016&type=locations&origins=address&sr=2056) with [ground heights](https://api3.geo.admin.ch/rest/services/height?easting=2611488.7&northing=1267314.0) at those points (© swisstopo). Outlines cover the front range only, excluding rear courtyard wings.

Tilman2007’s May 2023 views of [No. 14](https://commons.wikimedia.org/wiki/File:M%C3%BCnsterplatz_14_Basel_20230531_0103.jpg), [Nos. 15–17](https://commons.wikimedia.org/wiki/File:Schl%C3%BCsselberg_14,_Schule_auf_der_Burg,_M%C3%BCnsterplatz_15,_16,_17_Basel_20230531_0005.jpg) and [No. 18](https://commons.wikimedia.org/wiki/File:M%C3%BCnsterplatz_18_Basel_20230531_0127.jpg) informed the shutters, portal surrounds, dormers and hipped end. The rear elevations, decorative details and through route behind the arch at No. 16 are inferred. No photographs are embedded.

## Fribourg, Grand-Rue 66–58

Eight adjoining houses follow [swissBUILDINGS3D 3.0 sheet 1185-43](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2023_1185-43/swissbuildings3d_3_0_2023_1185-43_2056_5728.citygml.zip) (© swisstopo, June 2023). Ground polygons, lowest LN02 levels and roof sections informed the individual models. The outlines simplify small offsets and resolve the overlap at the party wall of 64 and 63.

| Grand-Rue | Survey ID prefix | OpenStreetMap way |
| --- | --- | --- |
| 66 | 05286C30 | [672306158](https://www.openstreetmap.org/way/672306158) |
| 65 | 8A08CBD4 | [672306157](https://www.openstreetmap.org/way/672306157) |
| 64 | BE9FD2D5 | [672306156](https://www.openstreetmap.org/way/672306156) |
| 63 | 0EE10922 | [672306155](https://www.openstreetmap.org/way/672306155) |
| 61 | 0C88186E | [672306154](https://www.openstreetmap.org/way/672306154) |
| 60 | F257F196 | [672306153](https://www.openstreetmap.org/way/672306153) |
| 59 | C02F1BCF | [672306152](https://www.openstreetmap.org/way/672306152) |
| 58 | C8256448 | [672306159](https://www.openstreetmap.org/way/672306159) |

Addresses and independent placement checks use © OpenStreetMap contributors (ODbL, survey tags dated 3 April 2016). [JoachimKohler-HB’s street view of 3 April 2019](https://commons.wikimedia.org/wiki/File:Fribourg_-_Grand-Rue.jpg) informed the deep eaves, window groupings, arched heads and pediment beyond [La Schweizerhalle at 67](https://la-schweizerhalle.ch/). The photograph was a visual reference only. Finishes, recessed entries, glazing, ironwork, dormers, chimney stacks and rear elevations are inferred. Rear additions share simplified roof slopes. Entry recesses end at doors.

## Lucerne · Rathausquai 6–11

[swissBUILDINGS3D 1150-41](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2024_1150-41/swissbuildings3d_3_0_2024_1150-41_2056_5728.citygml.zip) (2024, © swisstopo, LV95 / LN02) supplies the simplified wall lines, setbacks and roof profiles. The two river-facing volumes at [6–7](https://www.openstreetmap.org/way/87220667) share one feature. Across [Sepp-Ebinger-Gässli](https://www.openstreetmap.org/way/28372317), [8](https://www.openstreetmap.org/way/87220628), [9](https://www.openstreetmap.org/way/87221030), [10](https://www.openstreetmap.org/way/87220926) and [11](https://www.openstreetmap.org/way/87221001) extend to [Badergässli](https://www.openstreetmap.org/way/28372231). Addresses, matching IDs and passage alignments © OpenStreetMap contributors.

The [2022 river view](https://commons.wikimedia.org/wiki/File:Luzern_asv2022-10_Kapellbr%C3%BCcke_img1.jpg) informed the stepped sun gable, terraces and balconies. The [quay view](https://commons.wikimedia.org/wiki/File:Luzern_Rathausquai.jpg) shows the double dormer row, shutters and arches at 11. Arcade depth, shopfronts, rear elevations, roof details and the shared 434.25 m quay level are estimates. Separate rear buildings along Furrengasse are outside this group.

## Genève — Quai des Bergues 23, 25, 27, 29 et 31

The [five footprints](https://www.openstreetmap.org/#map=19/46.20655/6.14572) and entrance addresses are from © OpenStreetMap contributors. [swissBUILDINGS3D 3.0, sheet 1301-13 (2020)](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2020_1301-13/swissbuildings3d_3_0_2020_1301-13_2056_5728.gdb.zip) records a single roof across the row (Roof 1879). Its eaves, pitch changes and ridge informed the five adjoining roofs at 395.7, 399.1 and 399.8 m LN02. A shared [374 m quay level](https://api3.geo.admin.ch/rest/services/height?easting=2500171&northing=1118035) keeps the cornices aligned. Dormers, roof lights and metalwork follow [SWISSIMAGE](https://map.geo.admin.ch/#/map?center=2500206,1118057&z=12&bgLayer=ch.swisstopo.swissimage) © swisstopo.

[Patrimoine architectural genevois](https://geneve-archi.ch/index.php/batiments/quai-des-bergues-9-31) and its [2017 photograph](https://geneve-archi.ch/index.php/photos/1288) informed the arched mezzanines, four upper storeys, iron guards and corner masonry. Shopfronts, recessed entrances, awnings, rear elevations and colours are interpretations.

## Zermatt, Hinterdorfstrasse

Six original CC0 models use [swissBUILDINGS3D 3.0, sheet 1348-11](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2020_1348-11/swissbuildings3d_3_0_2020_1348-11_2056_5728.gdb.zip) (2020 release, © swisstopo). The model observation date comes from the survey records’ June 2012 source fields. LV95 floor centres anchor the walls. Outlines follow the surveyed roof perimeters, including the deep eaves. Ridge offsets, directions and pitches follow individual roof measurements. The [swisstopo height service](https://api3.geo.admin.ch/rest/services/height?easting=2623941&northing=1096639) supplied approximate LN02 ground levels at the following LV95 points.

| Building | Survey UUID prefix | East / north (m) | Ground (m) |
| --- | --- | --- | --- |
| Hinterdorfstrasse 5 | 00D7E9 | 2623941 / 1096639 | 1610.5 |
| Hinterdorfstrasse 7 | 636920 | 2623950 / 1096637 | 1609.7 |
| Hofspeicher | 0049CA | 2623945 / 1096644 | 1610.6 |
| Hinterdorfstrasse 17 | D21ED6, western part | 2623958 / 1096635 | 1609.1 |
| Hinterdorfstrasse 48 | 6EDAF4, northeastern part | 2623933 / 1096632 | 1610.8 |
| Hinterdorfstrasse 56 | DFE005 | 2623939 / 1096630 | 1610.3 |

[Address search](https://api3.geo.admin.ch/rest/services/api/SearchServer?searchText=Hinterdorfstrasse%20Zermatt&type=locations&sr=2056), [SWISSIMAGE © swisstopo](https://map.geo.admin.ch/#/map?center=2623945,1096636&z=12&bgLayer=ch.swisstopo.swissimage) and the [cantonal cadastral map](https://map.geo.admin.ch/#/map?center=2623945,1096636&z=12&layers=ch.kantone.cadastralwebmap-farbe) informed address matching and checks of the lane and yard gaps in December 2026. Hofspeicher is a descriptive label for the building behind no. 5. [Zermatt Tourism’s Hinterdorf account](https://zermatt.swiss/en/p/viewpoint-old-part-of-the-village-01tVj000005DpoLIAS) informs the dark timber, stone slab roofs and raised stores. Individual uses, supports, galleries, openings, hardware and colours are inferred.

## Winterthur · Sulzerareal, Lagerplatz

The five CC0 models use [OpenStreetMap](https://www.openstreetmap.org/copyright) outlines and names for [Halle 180](https://www.openstreetmap.org/way/50322188), [191](https://www.openstreetmap.org/way/50322189), [189](https://www.openstreetmap.org/way/50322183), [142](https://www.openstreetmap.org/way/209333291) and [194](https://www.openstreetmap.org/way/26503537). The frame under 142 leaves the [crossing](https://www.openstreetmap.org/way/209333296) open.

[swissBUILDINGS3D 3.0 sheet 1072-14](https://data.geo.admin.ch/api/stac/v1/collections/ch.swisstopo.swissbuildings3d_3_0/items/swissbuildings3d_3_0_2025_1072-14) (© swisstopo, June 2025) supplies roof spans, ridges, lantern spacing and ground references. The models split the grouped survey volumes by hall. The laboratory's high roof projects beyond the mapped base. Each local frame uses WGS84 geodesic offsets from its footprint centre after conversion from LV95.

[Stiftung Abendrot](https://www.abendrot.ch/fileadmin/editors/Immobilien/Winterthur_Lagerplatz_D.pdf) shows the Kesselschmiede brickwork, glazing and site plan. Hall 189 follows the text and [contractor’s account](https://hansstutzag.ch/customer/files/245/juli16.pdf#page=21) despite the plan label 198. [IN-KU](https://sgti.ch/site/wp-content/uploads/2019/05/In-Ku-03-Sulzer-Halle-180-Winterthur-ZH.pdf) identifies the Hofkranbahn. Bay counts, framing, doors, finishes, clearances and minor roof details are inferred.

## Zürich · Limmatquai near Rathaus

The five models use simplified outlines, ridge directions and roof levels from [swissBUILDINGS3D 3.0, sheet 1091-41](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2025_1091-41/swissbuildings3d_3_0_2025_1091-41_2056_5728.citygml.zip) (2025, © swisstopo). Addresses 42, 46, 48, 50 and 52 were checked against the [official address directory](https://api3.geo.admin.ch/rest/services/api/SearchServer?searchText=Limmatquai%2052%20Z%C3%BCrich&type=locations&origins=address&limit=1). The 2025 date refers to the survey.

[City drawings, pp. 3–4](https://www.stadt-zuerich.ch/content/dam/web/de/bildung/volksschule/unterricht/gang-dur-zueri/zuerich-unterwegs/b.1.12.-silhouetten-limmatquai-haeuser.pdf) and a [2010 quay view](https://commons.wikimedia.org/wiki/File:Limmatquai_-_Haue_-_Rüden_-_Zimmerleuten_-_Münsterbrücke_2010-10-08_14-53-48_ShiftN.jpg) informed the open arcades, Haus zum Rüden’s timber storey, Zur Käshütte’s clipped gable, the balconies at 50 and Zur Haue’s stepped front. Zur Kerze at 46 shares the Rüdenplatz 2 address and has a [candle relief](https://commons.wikimedia.org/wiki/File:Limmatquai_-_Rüdenplatz_-_Haus_zur_Kerze_2011-04-09_18-56-56.jpg). Passage depths, rear elevations, finishes and ornament are estimates.

## Thun, Bälliz-Freienhofgasse

Freienhofgasse 7, 9, 11, 13, 15, 17, 21 and 23 form a continuous arcade at the Bahnhofbrücke end of the island. Simplified footprints, LN02 ground levels and roof control points are from [swissBUILDINGS3D 3.0, sheet 1207-23](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2021_1207-23/swissbuildings3d_3_0_2021_1207-23_2056_5728.citygml.zip) (2021, © swisstopo). The [official address directory](https://data.geo.admin.ch/ch.swisstopo.amtliches-gebaeudeadressverzeichnis/amtliches-gebaeudeadressverzeichnis_ch/amtliches-gebaeudeadressverzeichnis_ch_2056.csv.zip) matches the eight EGIDs 1434989, 1434990, 1434991, 1434993, 1434995, 1434997, 1435000 and 1435001 respectively.

The [bridge view](https://commons.wikimedia.org/wiki/File:Blick_von_der_Bahnhofsbr%C3%BCcke_auf_B%C3%A4lliz-Freienhofgasse_in_Thun_(2014).jpg) informed the corner arcade, shutters, balconies and tiered dormers. A [historic street view](https://commons.wikimedia.org/wiki/File:Carrer_de_la_ciutat_su%C3%AFssa_de_Thun.jpg) informed the covered walkway. Bay spacing, clearances, colours, shop glazing, river terraces and roof details are inferred. No photos are embedded.

## St. Gallen — Klosterhof, Gallusstrasse and Marktgasse

Five original CC0 models use [swissBUILDINGS3D 3.0, sheet 1075-33](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2022_1075-33/swissbuildings3d_3_0_2022_1075-33_2056_5728.citygml.zip) (© swisstopo, June 2022) for simplified footprints, LN02 ground references and selected eaves, valleys and ridges. LV95 coordinates were converted to WGS84 with a local true-north correction per building. The survey date applies to the massing.

- The [St. Gallen heritage guide](https://regionalia.blb-karlsruhe.de/frontdoor/deliver/index/docId/24063/file/BLB_Huber_Kulturlandschaft_St_Gallen.pdf#page=65) identifies the former arsenal (Klosterhof 1, survey ID prefix 30EAE0C2), Schutzengelkapelle (2, 39E97F02) and former Catholic school (5, 36E778B6). The [view across Klosterhof](https://commons.wikimedia.org/wiki/File:St_Gallen_Schutzengelkapelle.jpg) informed the chapel portico, round arches, shutters, red frames and dormers. No image is embedded.
- The federal register links [Gallusstrasse 11](https://api3.geo.admin.ch/rest/services/ech/MapServer/ch.bfs.gebaeude_wohnungs_register/1072448_0?lang=de) (841BE018) and [Marktgasse 30](https://api3.geo.admin.ch/rest/services/ech/MapServer/ch.bfs.gebaeude_wohnungs_register/400000447_0?lang=de) (C104237C) to the two bent wings around the court.

The passage between the school and chapel remains open. Bay counts, window and door dimensions, materials, rear elevations, minor roof details and the arsenal’s low rear extension are inferred.

## Sion · Rue du Grand-Pont

Five adjoining survey groups flank [upper Grand-Pont](https://map.geo.admin.ch/#/map?lang=fr&center=2593972,1120380&z=11). The [federal address search](https://api3.geo.admin.ch/rest/services/api/SearchServer?searchText=Rue%20du%20Grand-Pont%20Sion&type=locations&origins=address&sr=2056&limit=50) locates the street. The original CC0 models use simplified Floor boundaries and selected eave, ridge and turret measurements from [swissBUILDINGS3D 3.0, sheet 1306-21, 2020](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2020_1306-21/swissbuildings3d_3_0_2020_1306-21_2056_5728.gdb.zip), © swisstopo. Building_solid records 1439 (east corner), 2180 (east turret), 1437 (uphill wings), 1451 (west court) and 769 (west spire) give June 2016 as the source month. These labels describe the models. Each retains connected wings as one unit.

LV95 positions were converted individually to WGS84 and local east/up/south metres. Approximate low ground levels of 520.4, 521.1, 522.1, 521.1 and 519.8 m respectively use [swisstopo height samples](https://api3.geo.admin.ch/rest/services/height?easting=2593975&northing=1120380) beside the blocks. The uphill thresholds are approximate. Lanes between blocks remain clear. The roof joins, chimneys, recessed arches, glazing, shutters, balconies, finishes and colours are interpretations. The date refers to the surveyed forms only.

## Interlaken — Postgasse at the Aare

Six houses flank the lane to the river. [swissBUILDINGS3D 3.0, 2021 sheet 1208-43, © swisstopo](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2021_1208-43/swissbuildings3d_3_0_2021_1208-43_2056_5728.citygml.zip) supplies simplified ground rings and ridge and eaves controls. Heights subtract the lowest [swisstopo height service](https://api3.geo.admin.ch/rest/services/height?easting=2631811&northing=1170897) sample at simplified hull corners from the surveyed roof maximum. Ground estimates are in metres LN02. [SWISSIMAGE © swisstopo](https://map.geo.admin.ch/#/map?center=2631810,1170890&z=11&bgLayer=ch.swisstopo.swissimage) informed roof tones, solar panels and spacing. The [federal building register](https://api3.geo.admin.ch/rest/services/all/MapServer/identify?geometry=2631740,1170850,2631870,1170930&geometryType=esriGeometryEnvelope&sr=2056&mapExtent=2631700,1170800,2631900,1171000&imageDisplay=800,800,96&tolerance=0&layers=all:ch.bfs.gebaeude_wohnungs_register&returnGeometry=false) supplied address checks (28 December 2026 export).

| Postgasse | EGID | Survey ID prefix | Ground | Roof interpretation |
| --- | --- | --- | --- | --- |
| 36 | 1346371 | 209B57C | 563.8 | Unequal pitches over a timber upper floor |
| 38 | 1346372 | CCDBF3E | 564.4 | Tall transverse gable and low flat entrance wing |
| 40 | 1346373 | 6916CD1 | 564.6 | Clay cross-gable and recessed porch |
| 45 | 1346366 | DD6F12A | 564.4 | Long river-parallel ridge and rooflights |
| 47 | 1346367 | 50D6E79 | 564.1 | Three shed dormers and a solar array |
| 49 | 1346368 | 3CF52B9 | 564.2 | Short gable with a flat-roofed offset wing |

Original CC0 models dated to the survey. Overhangs are simplified, especially at 40. Façade colours, openings, balconies, chimney details and roof finishes are inferred. Paths between buildings and spaces beneath balconies remain open. No interiors or terrain are included.

## Chur – Hofsteig and the western Hof

Six original CC0 models follow [swissBUILDINGS3D 3.0, 1195-24, 2022 release © swisstopo](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2022_1195-24/swissbuildings3d_3_0_2022_1195-24_2056_5728.gdb.zip). Floor, Wall and Roof record 2522A0… dates to June 2014. Simplified LV95 wall lines and roof control points were divided at inferred party walls with [OpenStreetMap contributors](https://www.openstreetmap.org/#map=20/46.84778/9.53465) and [federal address points](https://api3.geo.admin.ch/rest/services/api/SearchServer?searchText=Hof%20Chur&type=locations&origins=address&sr=2056&limit=30) as guides. LN02 bases approximate local ground from swisstopo heights at the [lower arch](https://api3.geo.admin.ch/rest/services/height?easting=2759785&northing=1190655), [south row](https://api3.geo.admin.ch/rest/services/height?easting=2759796&northing=1190634) and [north row](https://api3.geo.admin.ch/rest/services/height?easting=2759809&northing=1190652).

- Hof 1 and the adjoining Hofsteig south wing follow the [gate approach](https://www.openstreetmap.org/way/239188137) and [Chur Tourismus description](https://www.graubuenden.ch/de/ausflugsziele/bischoefliches-schloss-hof). The through stair, vault, railings and clearances are inferred.
- Hof 2 and 4 flank the south side. Hof 5 and 7 share the long northern hip. The [court view towards the tower](https://commons.wikimedia.org/wiki/File:Bisch%C3%B6flicher_Hof_Chur_mit_Hofturm.jpg) informed the flared tiled cap, dormers, window proportions and shutter colours. Bay counts, rear elevations, chimneys, entrances and finishes are estimates. Names are descriptive.

## Lausanne – Place de la Palud 7–11

The five street houses use roof planes from [swissBUILDINGS3D 3.0 sheet 1243-14](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2020_1243-14/swissbuildings3d_3_0_2020_1243-14_2056_5728.gdb.zip) (2020 release, 2015 survey) checked against [swissSURFACE3D 2025](https://data.geo.admin.ch/ch.swisstopo.swisssurface3d-raster/swisssurface3d-raster_2025_2538-1152/swisssurface3d-raster_2025_2538-1152_0.5_2056_5728.tif) and [SWISSIMAGE](https://map.geo.admin.ch/#/map?lang=en&center=2538134,1152635&z=12&bgLayer=ch.swisstopo.swissimage&topic=ech), © swisstopo. The survey joins the block. Roof breaks and [federal address points](https://api3.geo.admin.ch/rest/services/api/SearchServer?searchText=place%20de%20la%20palud%207%201003%20lausanne&type=locations&origins=address&sr=2056) guide the split into front ranges. Outlines describe the models. Base heights follow terrain samples along the frontage from [7](https://api3.geo.admin.ch/rest/services/height?easting=2538143&northing=1152631) to [11](https://api3.geo.admin.ch/rest/services/height?easting=2538123&northing=1152652).

The observation date follows the [May 2024 street view](https://commons.wikimedia.org/wiki/File:Pl_palud_lausanne_7.jpg). It and the [westward view](https://commons.wikimedia.org/wiki/File:Ouest_de_la_place_de_la_Palud.jpg) inform the arched gable and iron balconies at [Moutarlier](https://moutarlier.ch/nos-magasins/lausanne/), shutter colours, cornices and shop awnings. Opening dimensions, joinery and concealed party walls are inferred. Rear wings and interiors are outside this group.

## Kleinbasel · Messeplatz and Badischer Bahnhof

The three models use [swissBUILDINGS3D 1047-43, 2024](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2024_1047-43/swissbuildings3d_3_0_2024_1047-43_2056_5728.citygml.zip) for axes, roof levels and offsets, [SWISSIMAGE](https://map.geo.admin.ch/#/map?lang=en&center=2612140,1268110&z=11&bgLayer=ch.swisstopo.swissimage) for roof layouts and the [height service](https://api3.geo.admin.ch/rest/services/height?easting=2612664&northing=1268525) for ground references (© swisstopo).

- [Badischer Bahnhof](https://de.wikipedia.org/wiki/Basel_Badischer_Bahnhof) covers the historic reception frontage, including the round pavilion, [entrance arch](https://commons.wikimedia.org/wiki/File:Bad_Bhf_2015.jpg) and [clock tower](https://commons.wikimedia.org/wiki/File:Basel_-_Badischer_Bahnhof2.jpg). Platforms, trackside sheds and southern service extensions are omitted.
- [Neue Halle](https://www.herzogdemeuron.com/projects/213-messe-basel-new-hall/) spans the City Lounge. The surveyed opening is about 28 m across. The woven aluminium, glazed foyers, rooftop plant and solar arrays are simplified. The older hall to the north is separate.
- [Messeturm](https://commons.wikimedia.org/wiki/File:Basel_-_Messeturm2.jpg) has a 41 × 20 m tower above the square beside an offset 61 × 21 m low wing. The curtain wall follows the [Basel architecture award publication, p. 18](https://www.auszeichnunggutesbauen-bl-bs.ch/wp-content/uploads/2018/06/azgb-broschuere-2008-120dpi.pdf#page=18).

Window divisions, ornament, clock hands and material finishes are visual interpretations.

## Kleinbasel · Claraplatz to Claraturm

The eight models use edited building and roof surfaces from [swissBUILDINGS3D 3.0, 1047-43, 2024](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2024_1047-43/swissbuildings3d_3_0_2024_1047-43_2056_5728.gdb.zip), checked against [SWISSIMAGE](https://map.geo.admin.ch/#/map?lang=en&center=2611690,1267915&z=12&bgLayer=ch.swisstopo.swissimage) and [swissALTI3D](https://www.swisstopo.admin.ch/en/height-model-swissalti3d) 2 m terrain from 2025 (© swisstopo). The outlines at the square and the kiosk canopy follow [OpenStreetMap](https://www.openstreetmap.org/#map=19/47.56194/7.59371). Individual way IDs appear in the feature records. The tower and annex share one survey outline.

- [Clarakirche](https://commons.wikimedia.org/wiki/Category:Clarakirche_(Basel)) includes pointed windows, entrance portals and a ridge turret. The window tracery and cross are simplified.
- [Claraplatz 1–3](https://commons.wikimedia.org/wiki/Category:Wohn-_und_Gesch%C3%A4ftshaus_Claraplatz_1%E2%80%933_(Basel)), the kiosk at 7 and Untere Rebgasse 4–6 and 7 form the commercial frontage. The modelled details concentrate on the street sides. Rear and shared walls are largely plain.
- [Claraturm](https://commons.wikimedia.org/wiki/Category:Claraturm) includes its low wing, bronze-coloured frames and glazed bays.

The authored façades, ground offsets, glazing, finishes and canopy supports are estimates. Entrances have closed doors. The CC0 dedication applies to authored work. The underlying survey and map data retain the terms listed in the README.

## Zürich · Europaallee bicycle entrance

The [City of Zürich](https://www.stadt-zuerich.ch/misc/de/mitteilungsarchiv/medienmitteilungen/2017/09/170919a.html) identifies the Europaallee entrance to Velostation Europaplatz as a bicycle pushing ramp. The model replaces the [mapped stairway](https://www.openstreetmap.org/way/526215139) with 30 treads and side channels. The [2024 swissSURFACE3D scan, 2682-1248](https://data.geo.admin.ch/ch.swisstopo.swisssurface3d/swisssurface3d_2024_2682-1248/swisssurface3d_2024_2682-1248_2056_5728.copc.laz) (© swisstopo) shows a drop from approximately 408.63 to 404.09 m LN02 and guard tops near 409.77 m. The model allows for the raised paving layer. Its level apron bridges the terrain grid’s rounded shoulders. Apron extent, finish, rail details and bicycle sign are inferred. The model ends at the lower landing.

## Zürich · Stadelhofen and Hochschulquartier

The building shells use edited [swissBUILDINGS3D 3.0, 1091-41](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2025_1091-41/swissbuildings3d_3_0_2025_1091-41_2056_5728.gdb.zip) and [1091-23](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2025_1091-23/swissbuildings3d_3_0_2025_1091-23_2056_5728.gdb.zip) survey surfaces from 2025. Ground references and station cross sections use 2024 swissSURFACE3D point clouds [2683-1246](https://data.geo.admin.ch/ch.swisstopo.swisssurface3d/swisssurface3d_2024_2683-1246/swisssurface3d_2024_2683-1246_2056_5728.copc.laz), [2683-1247](https://data.geo.admin.ch/ch.swisstopo.swisssurface3d/swisssurface3d_2024_2683-1247/swisssurface3d_2024_2683-1247_2056_5728.copc.laz) and [2683-1248](https://data.geo.admin.ch/ch.swisstopo.swisssurface3d/swisssurface3d_2024_2683-1248/swisssurface3d_2024_2683-1248_2056_5728.copc.laz) (© swisstopo). Authored details and finish estimates are original. Survey and OpenStreetMap inputs retain their respective terms.

- Zürich Stadelhofen follows the mapped [reception building](https://www.openstreetmap.org/way/10677874), [platform 1](https://www.openstreetmap.org/way/32322653), [island platform](https://www.openstreetmap.org/way/88801244) and [glazed roof](https://www.openstreetmap.org/way/107958390). The curved decks rise from about 409.7 to 410.5 m LN02. The elevated promenade follows the island platform with its width and height estimated from the scan. [Calatrava’s project overview](https://calatrava.com/projects/stadelhofen-station-zuerich.html?view_mode=overview) informed the ribs and pergola. Bay spacing, clocks, benches and the opaque representation of the glass are approximate. The map supplies the tracks. The underground arcade, secondary bridges and vertical circulation are outside these models.
- [ETH Hauptgebäude](https://be-baukultur.ethz.ch/gebaeude/hg) combines the surveyed wings and dome in [one footprint](https://www.openstreetmap.org/way/192151232). The west entrance columns, dome ribs and window arrangement are interpretations.
- [Universität Zürich](https://uzh.ch/de/explore/info/hours.html) combines the tower and adjoining wings with the [mapped courtyard](https://www.openstreetmap.org/relation/123300). The [ETH observatory](https://www.openstreetmap.org/way/29232241) follows the Schmelzbergstrasse footprint and surveyed dome. Façade spacing and roof materials are inferred. Interiors are omitted.

## Zürich — Hardau II

The four towers follow the [Bullingerstrasse 60](https://www.openstreetmap.org/way/37492850), [63](https://www.openstreetmap.org/way/34129721), [73](https://www.openstreetmap.org/way/34129739) and [Norastrasse 34](https://www.openstreetmap.org/way/34129749) footprints. The setbacks and roof levels come from [swissBUILDINGS3D 1091-14](https://data.geo.admin.ch/ch.swisstopo.swissbuildings3d_3_0/swissbuildings3d_3_0_2025_1091-14/swissbuildings3d_3_0_2025_1091-14_2056_5728.citygml.zip) (2025). [swissSURFACE3D 2680-1248](https://data.geo.admin.ch/ch.swisstopo.swisssurface3d/swisssurface3d_2024_2680-1248/swisssurface3d_2024_2680-1248_2056_5728.copc.laz) (2024) gives canopy positions and the mast tip at no. 73, 522.99 m LN02, above the surveyed roof equipment at 504.78 m. The height claim there includes the mast. [SWISSIMAGE](https://map.geo.admin.ch/#/map?lang=en&center=2680890,1248380&z=11&bgLayer=ch.swisstopo.swissimage) informed the roof details (© swisstopo).

The [Stadt Zürich photo gallery](https://www.stadt-zuerich.ch/de/planen-und-bauen/portfolio/bauten-anlagen/wohnbauten/wohnsiedlung-hardau-2.html) shows the recessed loggias, warm metal frames, brown concrete panels and pale entrance fins. Individual blinds, glazing, lobby and service details are interpretations. The [shared podium](https://www.openstreetmap.org/way/334548294) has its own model. Its walkable surface follows the scan at approximately 412.7 m LN02. The oval lawn, planted beds, rooftop lights on the commercial pavilion and seating follow the aerial view. The [city inventory, page 93](https://www.stadt-zuerich.ch/content/dam/web/de/planen-bauen/bauvorschriften-und-planerische-grundlagen/dokumente/denkmalpflege/inventarergaenzungen/inventarergaenzung-bauten-gaerten-anlagen.pdf#page=93) describes the plaza. The fountain, luminaires, benches and retaining walls are simplified. The underground garage interior is omitted.
