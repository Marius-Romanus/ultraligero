<!-- Este archivo lo escribe flight-world (paginas/, npm run paginas): los cambios hechos aquí se pierden -->

<p align="center">
  <a href="../../README.md#english"><b>← Ultraligero</b></a>
</p>

<p align="center">
  <a href="aircraft.md">The aircraft</a> ·
  <a href="launch.md">Launching</a> ·
  <a href="flying.md">How to fly</a> ·
  <a href="controls.md">Controls</a> ·
  <a href="world.md">The world</a> ·
  <a href="weather.md">The weather</a> ·
  <a href="vr.md">Virtual reality</a> ·
  <a href="multiplayer.md">Fly with friends</a> ·
  <a href="install.md">Install</a> ·
  <b>Credits</b>
</p>

<p align="center">
  <a href="../es/credits.md"><b>Español</b></a> · <b>English</b> · <a href="../pt/credits.md"><b>Português</b></a> · <a href="../it/credits.md"><b>Italiano</b></a> · <a href="../fr/credits.md"><b>Français</b></a> · <a href="../de/credits.md"><b>Deutsch</b></a>
</p>

# Credits

Created by **Mario** · blog and other projects at [creativecode.es](https://creativecode.es/) · if you like it,
[buy me a coffee on Ko-fi](https://ko-fi.com/mario_creativecode) ☕

## Maps and data

- **Aerial photos**: PNOA © Instituto Geográfico Nacional ([scne.es](https://www.scne.es)), IGN France, swisstopo,
  USGS, USDA, GSI Japan and the other national and regional bodies that publish them (the full list, with
  licences, is under *Credits* in the game); beyond them, Esri World Imagery.
- **Terrain**: [Mapterhorn](https://mapterhorn.com/attribution), which brings together each country's open models,
  and Copernicus DEM. Google Photorealistic 3D Tiles © Google.
- **Buildings, roof shapes, water, bridges, obstacles, cable cars, forests and the streets, tracks and harbours
  of the traffic** © OpenStreetMap contributors (ODbL), tiles by [OpenFreeMap](https://openfreemap.org) /
  OpenMapTiles. Roof shapes outside Spain and the buildings seen by satellite (Microsoft and Google) come via
  [Overture Maps](https://overturemaps.org).
- **Buildings from official registries**: © [Dirección General del Catastro](https://www.catastro.hacienda.gob.es)
  (INSPIRE data), BD TOPO® © IGN France, © swisstopo, ACT Luxembourg, © 3DBAG, ETAK Estonia, RÚIAN © ČÚZK, Stadt
  Wien, PLATEAU (Japan) and the Hong Kong Lands Department.
- **Heights**: WSF3D © DLR and GHS-BUILT-H © European Union, JRC (CC BY 4.0) · [EUBUCCO](https://eubucco.com)
  v0.2 (ODbL).
- **Land cover and forest type**: © ESA WorldCover 2021 and Copernicus Global Land Service (CC BY 4.0).
- **Power lines** © OpenStreetMap contributors (ODbL): in Spain, from the
  [Geofabrik](https://download.geofabrik.de) extracts; elsewhere, tiles by
  [Open Infrastructure Map](https://openinframap.org).
- **Bridge types** (suspension, cable-stayed, arch, truss): [Wikidata](https://www.wikidata.org) (CC0).
- **World map**: airfields from [OurAirports](https://ourairports.com/data/) (public domain), runways and place search © OpenStreetMap contributors (OpenFreeMap and
  [Nominatim](https://nominatim.openstreetmap.org)) and [GeoNames](https://www.geonames.org) (CC BY 4.0).
- **Live weather**: weather data by [Open-Meteo.com](https://open-meteo.com/)
  ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

## Radio voices

[Piper](https://huggingface.co/rhasspy/piper-voices) models, run with [ONNX Runtime Web](https://onnxruntime.ai):

- `es_ES-sharvard` (Sharvard corpus, [University of Edinburgh](https://datashare.ed.ac.uk/handle/10283/574),
  CC BY 3.0)
- `en_US-libritts_r` ([LibriTTS-R](https://www.openslr.org/141/), CC BY 4.0)
- `pt_PT-tugão` ([NabuCasa](https://github.com/NabuCasa/voice-datasets), CC0)
- `it_IT-paola` ([Paola Persico](https://huggingface.co/datasets/paolapersico1/Voice-Dataset-Italian), CC0)
- `fr_FR-mls` and `de_DE-mls` ([Multilingual LibriSpeech](https://www.openslr.org/94/), CC BY 4.0)

## Software

[3d-tiles-renderer](https://github.com/NASA-AMMOS/3DTilesRendererJS) (NASA-AMMOS),
[three-geospatial](https://github.com/takram-design-engineering/three-geospatial) (takram) for the atmosphere
and clouds, [Three.js](https://threejs.org), [Rapier](https://rapier.rs), [Tauri](https://tauri.app),
[straight-skeleton](https://github.com/StrandedKitty/straight-skeleton) (vHawk, MIT) for the roofs and
[fflate](https://github.com/101arrowz/fflate) to unpack the Catastro data.

## The aircraft

- **The 3D models** are built from photos and, where they exist, drawings from [Wikimedia Commons](https://commons.wikimedia.org) and from
  their makers. The physics comes from published manuals, data sheets, flight tests and specifications; where there is no
  figure, it is an estimate.
- **Santos-Dumont Demoiselle**: *Popular Mechanics* plans (1910) on [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Schematics_of_the_Santos-Dumont_Demoiselle) and [Wikipedia](https://en.wikipedia.org/wiki/Santos-Dumont_Demoiselle).
- **Mignet HM.14 Pou-du-Ciel**: records of the [Shuttleworth Collection](https://www.shuttleworth.org/discover/collection/aircraft/mignet-hm14-pou-du-ciel-flying-flea) and the [Smithsonian](https://airandspace.si.edu/collection-objects/mignet-hm14-pou-du-ciel-la-cucaracha/nasm_A19610020000), and *Kitplanes*' analysis of the RAE wind tunnel test.
- **Colomban MC-15 Cri-Cri**: [AOPA Pilot](https://www.aopa.org/news-and-media/all-news/2011/january/pilot/big-fun-in-a-small-package) flight test (2011), the British LAA's TADS 133 data sheet and [Wikipedia](https://en.wikipedia.org/wiki/Colomban_Cri-cri).
- **Eipper Quicksilver MX**: all-aero.com's history and table of variants and [Wikipedia](https://en.wikipedia.org/wiki/Eipper_Quicksilver).
- **Pterodactyl Ascender II+**: all-aero.com's table of variants and photos from Wikimedia Commons.
- **Solar Wings Pegasus XL-R**: operator's manual (1992) and reports of the [British AAIB](https://www.gov.uk/aaib-reports/pegasus-xl-r-g-mtkg-9-february-2009).
- **Zenair STOL CH 701**: Czech Aircraft Works flight manual (1999) and [Zenith](https://zenithair.net/?p=1125) data.
- **Polaris F.I.B.**: [Wikipedia](https://en.wikipedia.org/wiki/Polaris_FIB), *Aviation Week* and Pilotmix.
- **Denney Kitfox IV**: *Kitplanes* buying guide, GlobalAir and Pilotfriend specifications and [Wikipedia](https://en.wikipedia.org/wiki/Denney_Kitfox).
- **Tecnam P92 Echo**: P92 Eaglet flight manual (same airframe), Echo Super specifications on Pilotfriend and [Wikipedia](https://en.wikipedia.org/wiki/Tecnam_P92).
- **Ikarus C42**: The Light Aircraft Co. owner's manual, the German flight manual (2002) and the [DAeC](https://lsgb.daec.de/media/files/2022/Luftsportgeraete_Buero/Kennblatt/66141-1.pdf) type data sheet.
- **Colyaer Freedom S100**: [Wikipedia](https://en.wikipedia.org/wiki/Colyaer_Freedom_S100) and *Plane & Pilot* (2006).
- **Flight Design CTSW**: manual from [P&M](https://www.pmaviation.co.uk/download/upload_pdf/CTSW&SL%20manual%202.0.pdf), the British importer, and [Flight Design](https://flightdesignusa.com/wp-content/documents/flight_training_supplement.pdf)'s flight training supplement.
- **Pipistrel Virus SW**: [Pipistrel](https://pipistrel-aircraft.com/products/virus-sw) brochure and specifications and a [BEA](https://bea.aero/fileadmin/user_upload/G-OVSI_EN.pdf) report.
- **P&M QuikR**: operator's manual and maker's table, [P&M Aviation](https://www.pmaviation.co.uk/quikr.html).
- **Shark.Aero Shark**: [Shark.Aero](https://shark.aero/uploads/support/manuals/shark600-ma-075-rev-e-flight-manual-en.pdf) Shark 600 flight manual and [Wikipedia](https://en.wikipedia.org/wiki/Shark.Aero_Shark).
- **ICON A5**: [ICON Aircraft](https://www.iconaircraft.com/a5) data, [AOPA Pilot](https://www.aopa.org/news-and-media/all-news/2015/august/pilot/f_icon) flight test (2015) and *Plane & Pilot* specifications.
- **Pipistrel Alpha Electro**: [Pipistrel](https://www.pipistrel.si/products/light-sport-microlight/alpha-electro/) specifications, an AvWeb article and extracts from its flight manual (2017).
- **Swiss Excellence Risen**: the [maker's data sheet](https://www.flyrisen.com/media/downloads/Risen_912-915_Data-Sheet-Risen_metrics_EU.pdf), a *Kitplanes* article and [Wikipedia](https://en.wikipedia.org/wiki/Swiss_Excellence_Risen).
- **Zlin Savage Shock Ultra**: [Zlin Aviation](https://www.zlinaero.com/shock-ultra/) specifications and *Plane & Pilot* articles.
- **Opener BlackFly**: [Wikipedia](https://en.wikipedia.org/wiki/Pivotal_BlackFly), evtol.news, a journalist's flight for [IEEE Spectrum](https://spectrum.ieee.org/i-fly-opener-s-blackfly-evtol) and the [USAF](https://www.af.mil/News/Article-Display/Article/3856745) evaluation.
