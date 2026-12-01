# DS 422 Geocomputation – Final Project Proposal
 
**Name:**
 Elora Tonaki
**Date:**
 12/01/2026
---
 
Fill this out before you start on your analysis. Write your answers under each question. A few sentences is fine for most of them. Be specific, though: "I'll look at land use" is too vague, but "I'll compare sugar land change across Maui from 2001 to 2021" is better.
 
Download this file and add it to your DS422 Repository, then edit right in the github browser.
 
---
 
## 1. My research question
 
What do you want to find out? Phrase it as a question. Mention the place and time period if they are relevant.
 
<!-- Write your answer below this line -->
 Which census tracts within Austin, Texas, showed the largest declines in satellite-observed nighttime light during February 1–5, 2023, the outage and early restoration period of Winter Storm Mara, compared with January 16–29, 2023? How did the dates of those satellite observations line up with reported power outages in Travis County?
 
 
 
 
---
 
## 2. The dataset(s) I will use to approach my research question
 
List each dataset and where it comes from (agency, website, link). Note the format (shapefile, raster, CSV with coordinates, etc.) and the spatial and temporal coverage if you know it.
 
<!-- Write your answer below this line -->
 | Dataset | Format and coverage | Variables I’ll use |
|---|---|---|
| [NASA Black Marble VNP46A2](https://ladsweb.modaps.eosdis.nasa.gov/missions-and-measurements/products/VNP46A2) | Daily global HDF5 rasters at roughly 500 m resolution. I’ll download the Austin area for January 16–29 and February 1–5, 2023. | Corrected nighttime radiance from the actual observation date and the mandatory quality flag. |
| [U.S. Census Bureau 2023 cartographic boundaries](https://www.census.gov/geographies/mapping-files/2023/geo/carto-boundary-file.html) | Polygon shapefiles for Texas places and census tracts. | The Austin incorporated-place boundary defines the study area. Tract `GEOID` identifies each area on the map and in the results table. |
| [Oak Ridge National Laboratory EAGLE-I 2023](https://doi.ccs.ornl.gov/dataset/2e1dac8d-800d-5e09-812e-8abf52f11e27) | National CSV with county-level outage observations at 15-minute intervals. | County FIPS to select Travis County (`48453`), observation time, and customers without power. |
| [Austin Energy Winter Storm Mara after-action report](https://austinenergy.com/-/media/project/websites/austinenergy/about/after-action-reports/february-2023-winter-storm-mara-after-action-report-08-2023.pdf) | PDF covering the storm and restoration across Austin Energy’s service territory. | Outage and restoration milestones for interpreting the county time series and choosing the comparison dates. |
 
 
 
 
---
 
## 3. The specific geocomputation techniques I will use to answer my research question
 
What methods will you actually run? For example, image segmentation, spatial statistics, time series analysis etc.
 
<!-- Write your answer below this line -->
 
 I’ll use raster change detection and zonal statistics. I’ll clip 2023 census tracts to Austin’s city boundary. For each satellite pixel, I’ll calculate median nighttime radiance before and during the event, using high-quality, non-gap-filled observations. I’ll calculate percent change for pixels with sufficient observations in both periods and a measurable pre-storm baseline.

I’ll summarize pixel changes within each clipped tract, weighting each pixel by the fraction that overlaps the tract. I’ll map the mean percent change and show where coverage is too sparse to report a result. I’ll plot the Travis County outage counts in Austin local time to see whether usable satellite dates overlap the outage and restoration period. If the storm nights have sparse coverage, I’ll report which parts of the city were observable and limit the ranking to those tracts.
 
 
 
---
 
## 4. 3-5 peer-reviewed publications or news articles surrounding my research question
 
Give the link below. Add a sentence or two on why each source is relevant to your project.
 
1. “Power outage and environmental justice in Winter Storm Uri.” This peer-reviewed study uses daily Black Marble observations to study outages during a different Texas winter storm and provides a precedent for the satellite change analysis. 
 
2. Texas Tribune reporting on the Austin ice storm. This article describes how freezing rain, falling trees, and damage to power lines affected Austin during Mara. It gives local context for interpreting the maps. 
 
3. “A dataset of recorded electricity outages by United States county 2014–2022.” This peer-reviewed data paper explains how EAGLE-I collects outage counts and helps justify using the 2023 archive for county-level timing.
 
4. “What Daily Nighttime Lights Can and Cannot Show About Power Outage and Recovery.” This Harris County case study explains how cloud cover and quality screening affect which places can be compared, supporting the decision to publish a coverage map alongside the change map.
 
5. 
 
---
