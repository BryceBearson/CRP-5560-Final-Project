# CRP-5560-Final-Project
CRP 5560 Final Project
MARGINAL LAND MODEL - README
Bryce Bearson (bearson@iastate.edu)
CRP 5560 Final Project, December 2026
CYBOX https://iastate.box.com/s/qtaig8n4kdhgmgprthuozxundvl44eac


PURPOSE
This script tool finds marginal cropland in the 11 HUC12 watersheds that
drain to Lake Panorama, Iowa. It scores six layers from 0 (prime farmland)
to 1 (marginal), combines them using the weights in weights.csv, finds the
average score of every field, and makes one CSV and one histogram for each
watershed.

NEEDED
- ArcGIS Pro with a Spatial Analyst license
- An internet connection (NHD streams are downloaded every run)
- The FinalProject folder with:
    Scripts.atbx   (toolbox with the MarginalLand tool)
    Data.gdb       (input data)
    weights.csv    (layer weights)


RUN
1. Open ArcGIS Pro.
2. In the Catalog pane, add Scripts.atbx (Toolboxes > Add Toolbox).
3. Open the MarginalLand tool.
4. For Project folder, choose the FinalProject folder.
5. Click Run. Messages show under View Details.


TOOL PARAMETER
Project folder (Folder, required)
    The folder that holds Data.gdb and weights.csv. All inputs and
  outputs are found from this folder.


WEIGHTS.CSV
Needs a "layer" column and a "weight" column. Weights should add to 1.0.

    layer,weight
    profitability,0.25
    slope,0.15
    stream,0.15
    habitat,0.15
    drainage,0.15
    floodplain,0.15


OUTPUTS
In Data.gdb:
    fields_scored       fields with average score, acres and class
    opportunity_score   weighted overlay raster (0 to 1)
    streams, profit_raster, drainage_raster, floodplain_raster,
    field_scores        working layers

In the Outputs folder:
    fields_<watershed>.csv      every field in that watershed
    histogram_<watershed>.png   histogram of field scores
    streams.geojson             downloaded NHD streams

Field classes:
    High opportunity (marginal       score 0.7 or higher
    Moderate opportunity   score 0.45 to 0.7
    Low opportunity (prime farmland)       score below 0.45


DATA SOURCES
- ACPF field boundaries (edited)
- USGS National Hydrography Dataset (downloaded by the script)
- USDA NRCS SSURGO soils (drainage class)
- Iowa DNR / Iowa Flood Center 5-year floodplain
- USDA NASS Cropland Data Layer
- Elevation model (DEM)
- Subfield profitability layer
