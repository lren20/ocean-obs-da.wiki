# Satellite Observations
Satellite remote sensing provides global, synoptic observations of ocean surface properties essential for understanding ocean dynamics, monitoring climate variability, and improving ocean forecasts through data assimilation.

## 🔵 Sea Surface Height Altimetry (SSH)

### Historical Missions (Retired)

| Mission | Agency | Period | Orbit Height | Repeat Cycle | Accuracy |
|---------|--------|--------|--------------|--------------|----------|
| **ERS-1** | ESA | 1991-2000 | 780 km | 35 days | ±5 cm | 
| **TOPEX/Poseidon** | NASA/CNES | 1992-2006 | 1,336 km | 9.9 days | ±2 cm | 
| **ERS-2** | ESA | 1995-2011 | 780 km | 35 days | ±5 cm | 
| **Jason-1** | NASA/CNES | 2001-2013 | 1,336 km | 9.9 days | ±2 cm | 
| **Envisat** | ESA | 2002-2012 | 790 km | 35 days | ±4 cm | 
| **Jason-2** | NASA/NOAA/CNES | 2008-2019 | 1,336 km | 9.9 days | ±2 cm | 
| **HY-2A** | CNSA | 2011-2020 | 971 km | 14 days | ±5 cm | 

### Currently Active Missions (2026)

| Mission | Agency | Launch | Status | Orbit Height | Repeat Cycle | Accuracy |
|---------|--------|--------|--------|--------------|--------------|----------|
| **Sentinel-6 MF** | ESA/NASA/NOAA | Nov 2020 | ✅ Operational | 1,336 km | 9.9 days | ±2 cm | 
| **Jason-3** | NASA/NOAA/CNES | Jan 2016 | ✅ Operational | 1,336 km | 9.9 days | ±2-3 cm |
| **Sentinel-3A** | ESA/EUMETSAT | Feb 2016 | ✅ Operational | 814 km | 27 days | ±3-4 cm | 
| **Sentinel-3B** | ESA/EUMETSAT | Apr 2018 | ✅ Operational | 814 km | 27 days | ±3-4 cm | 
| **SARAL/AltiKa** | CNES/ISRO | Feb 2013 | ✅ Operational | 800 km | Geodetic | ±3 cm | 
| **SWOT** | NASA/CNES | Dec 2022 | ✅ Operational | 891 km | 21 days | ±2-5 cm |
| **HY-2B** | CNSA | Oct 2018 | ✅ Operational | 973 km | 14 days | ±4-5 cm | 
| **HY-2C** | CNSA | Sep 2020 | ✅ Operational | 973 km | 14 days | ±4-5 cm | 
| **HY-2D** | CNSA | May 2021 | ✅ Operational | 973 km | 14 days | ±4-5 cm | 
| **CryoSat-2** | ESA | Apr 2010 | ✅ Ice/Ocean | 717 km | Non-repeat | ±5 cm |

### Future/Planned Missions

| Mission | Agency | Planned Launch | Purpose |
|---------|--------|----------------|---------|
| **Sentinel-3C** | ESA/EUMETSAT | 2024-2025 | Replace Sentinel-3A | 
| **Sentinel-6B** | ESA/NASA/NOAA | 2025-2026 | Jason continuity |
| **Sentinel-3D** | ESA/EUMETSAT | ~2028 | Long-term continuity |
| **HY-2E** | CNSA | TBD | Constellation expansion |
| **CRISTAL** | ESA | ~2027 | Ice/Ocean monitoring |
| **SWOT-2** | NASA/CNES | 2030s | Next-gen wide-swath |

### Data Access 
AVISO Global Ocean Along Track L 3 Sea Surface Heights Near-real-time (Nrt)

https://data.marine.copernicus.eu/product/SEALEVEL_GLO_PHY_L3_NRT_008_044

### Data Specifications
**Data Format**: NetCDF-4

**Spatial extent**: Global Ocean - Arctic Ocean Lat -78.56° to 85.75°Lon -180° to 180°

**Spatial resolution**: 7 × 7 km

**Update frequency**: Daily

## 🔵 Sea Surface Salinity (SSS)

**What it measures**: Ocean surface salinity in the top ~1 cm using L-band microwave radiometry

### Soil Moisture Active Passive (SMAP) - NASA: 2015-present
 - Data Access: NASA/JPL SMAP Level 2B CAP Sea Surface Salinity

   https://podaac.jpl.nasa.gov/dataset/SMAP_JPL_L2B_SSS_CAP_V5
 - Data format: 
 - Spatial extent: Global Ocean - Lat -90° to 90° Lon -180° to 180°
 - Spatial resolution: ~60km
 - Update frequency: Daily  
 - Reference: Boutin J., Vergely J.L., Marchand S., D'Amico F., Hasson A., Kolodziejczyk Nicolas, Reul Nicolas, Reverdin G., Vialard J. (2018). New SMOS Sea Surface Salinity with reduced systematic errors and improved variability. Remote Sensing of Environment, 214, 115-134.
### Soil Moisture and Ocean Salinity (SMOS) - ESA: 2009-present
 - Data Access: CATDS-PDC L3OS 2Q - Debiased daily valid ocean salinity values product from SMOS satellite


   ftp.ifremer.fr (login ext-catds-cpdc, passwd catds2010)
 - Data format: NETCDF-4
 - Spatial extent: Global Ocean - Lat -90° to 90° Lon -180° to 180°
 - Spatial resolution: 
 - Update frequency: Daily  
### Aquarius (NASA) - 2011-2015 (Retired)

**Typical accuracy**: ±0.2 psu (monthly averaged)

**Data latency**: 1-3 days (NRT) 

**Spatial resolution**: 40-60 km
## 🔵 Sea Surface Temperature (SST)
'''What it measures''': Ocean surface temperature in the top few millimeters of the ocean, typically using infrared and microwave radiometry.

=== Advanced Very High Resolution Radiometer (AVHRR) - NOAA: 1981-present ===
* '''Data Access''': [https://coastwatch.noaa.gov/ NOAA/NESDIS AVHRR Sea Surface Temperature]
* '''Data format''': NetCDF, HDF
* '''Spatial extent''': Global Ocean - Lat -90° to 90° Lon -180° to 180°
* '''Spatial resolution''': ~1 km
* '''Update frequency''': Daily
* '''Reference''': Reynolds, R. W., & Smith, T. M. (1994). Improved Global Sea Surface Temperature Analysis. ''Journal of Climate'', 7(5), 929-948.

=== Moderate Resolution Imaging Spectroradiometer (MODIS) - NASA: 2000-present ===
* '''Data Access''': [https://earthdata.nasa.gov/ MODIS/Aqua Sea Surface Temperature]
* '''Data format''': HDF, GeoTIFF
* '''Spatial extent''': Global Ocean - Lat -90° to 90° Lon -180° to 180°
* '''Spatial resolution''': ~1 km (Level 1A), ~4 km (Level 2)
* '''Update frequency''': Daily
* '''Reference''': Huang, D., & Lee, M. (2018). The MODIS Sea Surface Temperature Product: A Review of Its Applications and Future Directions. ''Remote Sensing'', 10(12), 1903.


=== Visible Infrared Imaging Radiometer Suite (VIIRS) - NOAA/NASA: 2011-present ===
* '''Data Access''': [https://coastwatch.noaa.gov/cwn/products/acspo-global-sst-viirs.html NOAA CoastWatch ACSPO Global SST from VIIRS]
* '''Data format''': NetCDF4 (GHRSST-compliant L2P and L3U)
* '''Spatial extent''': Global Ocean
* '''Spatial resolution''': Native swath and gridded products; CoastWatch also provides ~750 m sector products and ~4 km global mapped products
* '''Update frequency''': Daily / near-real-time granules
* '''Reference''': NOAA CoastWatch ACSPO VIIRS SST documentation.

=== Advanced Microwave Scanning Radiometer 2 (AMSR2) - JAXA: 2012-present ===
* '''Data Access''': [https://www.eorc.jaxa.jp/AMSR/download/ JAXA AMSR Data Catalog]
* '''Data format''': HDF5
* '''Spatial extent''': Global Ocean
* '''Spatial resolution''': Sensor/product dependent
* '''Update frequency''': Daily
* '''Reference''': JAXA AMSR data documentation.

=== Sentinel-3 Sea and Land Surface Temperature Radiometer (SLSTR) - ESA/Copernicus: 2016-present ===
* '''Data Access''': [https://dataspace.copernicus.eu/explore-data/data-collections/sentinel-data/sentinel-3 Copernicus Sentinel-3 Data Space]
* '''Data format''': NetCDF
* '''Spatial extent''': Global Ocean
* '''Spatial resolution''': ~1 km grid for Level-2 water surface temperature products
* '''Update frequency''': Daily
* '''Reference''': Sentinel-3 SLSTR Water Surface Temperature product documentation.

=== GOES-East / GOES-West Advanced Baseline Imager (ABI) - NOAA: 2017-present ===
* '''Data Access''': [https://coastwatch.noaa.gov/cwn/product-families/sea-surface-temperature.html NOAA CoastWatch SST Products]
* '''Data format''': NetCDF4 (GHRSST-compliant)
* '''Spatial extent''': Regional to basin-scale coverage from geostationary orbit
* '''Spatial resolution''': Product dependent
* '''Update frequency''': Near real time
* '''Reference''': NOAA ACSPO ABI SST documentation.

=== Himawari-8/9 Advanced Himawari Imager (AHI) - JMA/NOAA distribution: 2015-present ===
* '''Data Access''': [https://coastwatch.noaa.gov/cwn/products/acspo-global-sst-ahi.html NOAA CoastWatch ACSPO Global SST from AHI]
* '''Data format''': NetCDF4 (GHRSST-compliant)
* '''Spatial extent''': Indo-Pacific / Western Pacific geostationary coverage
* '''Spatial resolution''': Product dependent
* '''Update frequency''': Near real time
* '''Reference''': NOAA ACSPO AHI SST documentation.

=== Typical Accuracy ===
* '''MODIS''': ±0.2°C
* '''AVHRR''': ±0.3°C
* '''Sentinel-3 SLSTR''': ~high-accuracy SST product
* '''VIIRS''': sensor/product dependent
* '''AMSR2''': sensor/product dependent
* '''GOES ABI''': sensor/product dependent
* '''Himawari AHI''': sensor/product dependent

=== Data Latency ===
* '''MODIS''': 1-3 days (NRT)
* '''AVHRR''': 1-7 days (NRT)
* '''Sentinel-3 SLSTR''': typically short-latency operational distribution
* '''VIIRS''': near-real-time granules available
* '''AMSR2''': product dependent
* '''GOES ABI''': ~2-6 hours (NRT)
* '''Himawari AHI''': ~2-6 hours (NRT)