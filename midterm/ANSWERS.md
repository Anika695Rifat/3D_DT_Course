# Midterm Assignment – Answer Sheet

**Student name:** Anika Tahsin Rifat
**Date:** 20.12.2026

## Preparation: existing Digital Twins

No existing digital twin has been followed. I will complete this assignment as a  small model that will help me to learn about digital twin preparation and its functionalities. I will follow the digital twin of Wuppertal city since it is directly linked to my thesis prototype and upcoming internship project. 


## 1. Decision Making

### 1.1 Your study case

**Study case:** The assignment will focus on the city of Wuppertal and for 3d modelling only one city, namely 
Oberbarmen will be focused on. Wuppertal is densely urbanised covering an area of 168.41 km², 
with an elevation ranging from 100 m to 350 m. It has a population of 358,193 as of the end of 
2024. The city has distinct landscape shaped by Wupper river valley with its steep slopes. The 
surrounding elevation differences of up to 250 m between the valley floor and the surrounding 
hilltops, which restrict airflow and cause heat to accumulate in built-up sections of the valley floor. 

**What is your Digital Twin goal?**

The objective is to design and develop a prototype of AI-assisted urban heat decision support 
system. This prototype will be a middle ground of web-based heat analysis and reliable AI 
assistance. The communication within between data layers, language model and necessary tools 
for analysis will follow json.rpc through the model context protocol, which also allow flexibility 
for further development and extension.  


**What questions can your Digital Twin answer?**

- Where is it hottest, and does it persist over the years?
- How much hotter is it than natural land (surface urban heat island, in °C)?
- Why is this area hot (greenness, built-up index, building height and density)?
- What could be done here (sealed open space, partly green areas, roof area and roof type, flat-roof potential)?
- Did it change between 2022 and 2024?
- Where does this information come from, and can I trust it?


**Who are your target audience and stakeholders?**

This protype will support decision maker by answering questions about surface urban heat in 
Wuppertal while keeping hallucination low. For example, a planner wants to know which school 
grounds stay hot every summer, so that shade trees can go there first. A twin model is expected to run 
better what-if scenarios with detailed and specified surface heat analysis that comes with map 
reading warning and scale description. The central design decision is the language model will 
answer based on a given dataset and no analysis will be conducted on-the-fly to ensure stable 
analysis. With this prototype, the planner will run first-hand analysis, generate spatial outputs, 
loads it herself – if necessary and sees necessary results to run what-if analysis without losing any 
meaning. 

**Summary of the user requirements: what are the expected outcomes and measurements?**

The planner expects to see:

- hotspot areas, ranked by district and shown on the map, and whether they persist in both 2022 and 2024;
- how much hotter an area is than the natural reference land inside the city, with the reference explained in plain words;
- the main heat factors of a chosen area: greenness, built-up index, building height and density;
- action-area types (sealed open space, partly green areas) and the flat-roof potential;
- a comparison between 2022 and 2024, with a warning that two years do not show a trend;
- the data source, resolution and limits in every answer;
- layers that can be switched on and off, results that stay available on the dashboard for 24 hours, and a 3D view of Oberbarmen.

**How will you measure these outcomes?**

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Persistent hotspot area | Area of 70 m grid cells that are statistically significant hotspots (Getis-Ord Gi*) in both 2022 and 2024, per district (Stadtbezirk) | Hectares and % of district area | Per summer season with available data (2022, 2024) |
| Surface urban heat island (SUHI) | Surface temperature of an area minus the surface temperature of the natural reference land in the city | °C | Per summer season |
| Heat factors | Greenness (NDVI), built-up index (NDBI), building height and building density of an area | Index value; metres; % built-up | Per summer season for the indices; building data per data release |
| Sealed and partly green open space | Open space that is sealed, and open space that is partly green, as candidates for action | Hectares per district | Per data update (yearly) |
| Flat-roof potential | Roof area and roof type of buildings from the LoD2 model of Oberbarmen | m² of flat roof | Per release of the LoD2 data (2025 data used) |
| Change between years | Difference in SUHI and hotspot area between 2022 and 2024 | °C; hectares | When a new summer is processed |

## 2. Collection and Interactions

### 2.1 Data needs

All data will be processed in the coordinate system EPSG:25832 (ETRS89 / UTM 32N).

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| 70 m grid with surface temperature, SUHI, NDVI, NDBI, MNDWI, albedo, LCZ and morphometrics (35,324 cells; 2022 and 2024) | Hotspots, SUHI, heat factors and comparison between years | Yes | Derived from open satellite data (ECOSTRESS, Sentinel-2) and the global Local Climate Zone map; source licences not yet checked. Probably shareable as derived data | Derived in my thesis (link to add) | Already available as a GeoPackage from my thesis; QGIS is used to reprocess the NDVI, MNDWI and LST rasters into data layers for the web app |
| LoD2 buildings, 221 tiles of 1 km (2025) | 3D model of Oberbarmen; roof shape and roof area | Yes | To be confirmed | State of North Rhine-Westphalia (NRW), CityGML (link to add) | Download the tiles for Oberbarmen; convert one test tile to 3D Tiles in FME and, if it works, all tiles |
| Building footprints with heights | LoD1 blocks as a fallback; building height and density | Yes | To be confirmed | Municipal outlines (2025), processed in my thesis; shapefile | Taken from my thesis files |
| District boundaries (Stadtbezirke) | Ranking and comparing districts | Yes | Open, CC BY 4.0; may be shared with attribution | City of Wuppertal | Download the shapefile and show the attribution |
| City boundary | Extent of the analysis | Partly | Source and licence not found | GeoJSON | Use as is |
| Base map tiles | Base map under the 3D and heat layers | Yes | Open | OpenStreetMap, https://www.openstreetmap.org | Streamed as web tiles in the web map |

If a dataset may not be shared, `final/data/README.md` will describe how to obtain it, and the data itself will stay out of the repository.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

All layers are brought into one coordinate system (EPSG:25832) so that they can be joined spatially. The 70 m heat grid is the core. Each cell carries the heat values and the morphometrics, and it is joined to the district boundaries to rank and compare districts. Building footprints with heights, and the LoD2 buildings of Oberbarmen, add building height, density and roof area to the cells, so that a hot cell can be explained by its heat factors and linked to possible actions. The language model will not touch the data directly. It calls predefined tools, and each tool reads one prepared layer and returns values with their source and limits.

### 3.2 How can you process the data?

1. Reprocess the NDVI, MNDWI and LST rasters in QGIS to create the data layers of the web app.
2. Identify hotspots in the 70 m grid with Getis-Ord Gi* (Getis & Ord, 1992), and check which hotspots appear in both 2022 and 2024.
3. Convert the LoD2 CityGML tiles to 3D Tiles in FME and compute roof data (area and roof type). One tile is converted first to inspect the geometry, the ground fit and the roof-type coding.
4. If the test tile does not work, extrude LoD1 blocks from the urban morphometrics layer instead. This is enough to relate building height and density to heat (Biljecki et al., 2016), and the roof analysis then reduces to building area.
5. Store the results as a GeoPackage and web files, and expose them to the language model through 8 to 9 predefined tools in an MCP server.

### 3.3 Flowchart

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Reprocess satellite-derived rasters | Reprocess the NDVI, MNDWI and LST rasters into data layers | QGIS | Already used in my thesis workflow; it fits the file-based design |
| Find hotspots | Getis-Ord Gi* on the 70 m grid, for 2022 and 2024 | Thesis workflow (already done) | A statistical test shows where heat is significantly clustered, and not only where it is high |
| Convert 3D buildings | Convert LoD2 CityGML tiles to 3D Tiles; test with one tile first | FME | Web viewers need tiled 3D data; the test tile limits the risk before all Oberbarmen tiles are converted |
| Compute roof data | Roof area and roof type per building | FME | The user needs roof area and flat-roof potential; roof material and load capacity are out of scope because LoD2 does not hold them |
| Give the AI controlled access to the data | MCP server with 8 to 9 predefined tools, called by the language model through an API | MCP server, language model API (open models such as gemma-4 or sonnet 5) | Predefined functions favour stable execution over the flexibility of generated code (Luo et al., 2026) and keep every number traceable to a tool |
| Show the results | Interactive dashboard with a 3D map, layer visibility control and an AI chat | Cesium map library; OpenStreetMap base map tiles | Cesium displays 3D Tiles and the dashboard components in the browser; OSM tiles give a free base map |
| Store the data | File-based storage | GeoPackage and web files | Quick to design and light to compute, as a trade-off against running a spatial database |
| Test the twin | About 18 test questions, including questions that should be rejected | Manual test following benchmark practice (Krechetova et al., 2025) | Tests that the assistant refuses tasks it cannot solve instead of inventing an answer |

![method framework ](figures/flowchart.png) 

The system is designed in three steps:  
1. Data flows from the sources through FME and QGIS processing into repository files. QGIS 
will be used to reprocess NDVI, MNDWI, LST, raster dataset to create the data layer of 
web-app. FME will be used to convert the LOD2 tiles to 3D tiles as well as to compute 
roof data.  
2. Eight to Nine tools will be designed to fetch necessary information and generate answers 
based on user’s need. The language model will be connected through API to choose which 
tool to call and the web app will be built to connect all three parts.  
3. Services: OpenStreetMap tiles for the base map, the Cesium map library for 3D map tiles 
as well as the other components of dashboard, and a language model API for the chat will 
be used following this architecture. In this architecture, the file-based services 
(GeoPackage and web files) has been considered for the trade-off of quick design and 
lightweight computation.

![Architecture design of the prototype](figures/architecture.png)

## 4. Insights

### 4.1 UI mockup

![UI mockup ](figures/ui-mockup.png)

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

The user will be provided with an interactive dashboard with hotspot, parameters and 3D 
representation with LOD 2 urban morphometrics. The dashboard will come with an AI-assistant 
supported by open language models such as gemma-4 or sonnet 5. The hotspot data will be 
included as stressors or environmental parameters. All layers will come with visibility control and 
the generated results will be accessible through dashboard for next 24-hour. 

**What are the expected outcomes?**

- A ranked view of hotspot areas per district, with the information on whether they persist in 2022 and 2024.
- A clear statement of how much hotter an area is than the natural reference land, in °C.
- An explanation of the main heat factors of a chosen area.
- Suggested action-area types and the flat-roof potential for Oberbarmen.
- A comparison between the two years, with the warning that two years show no trend.
- Answers that always carry their source and limits, and a clear refusal of questions that the data cannot answer, such as roof material or load capacity.
