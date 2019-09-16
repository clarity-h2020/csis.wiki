Follow the links below for a list of all service paths that are used in data pacakges:
* https://csis.myclimateservice.eu/maintenance/resources/paths
* https://csis.myclimateservice.eu/maintenance/resources/paths2

***

The following are the currently available service endpoints that typically the CSIS is using for accessing data (from the DataPackage resources) or perform calculations carried out by external services (i.e., EMIKAT)

# Metadata Catalogue (CKAN):
  * https://ckan.myclimateservice.eu

# Geoserver instances
## ATOS (hosts datasets referring to European land use and cities): 
    * WFS: http://services.clarity-h2020.eu:8080/geoserver/clarity/ows?service=WFS
    * WMS: http://services.clarity-h2020.eu:8080/geoserver/clarity/ows?service=WMS
  
## Meteogrid (hosts datasets referring to European wide hazard indexes and population exposure)
    * WCS: https://clarity.meteogrid.com/geoserver/ows?service=WCS&version=2.0.1&request=GetCapabilities
    * WMS: https://clarity.meteogrid.com/geoserver/ows?service=wms&version=1.3.0&request=GetCapabilities

# Hazard Index Lookup Service
  * REST API (Meteogrid legacy service): https://clarity.meteogrid.com/api/

# [Hazard Event Lookup Service](https://github.com/clarity-h2020/emikat/issues/11) - Displace all Events typically for Study Area
This service is needed for HC Steps in advanced screening studies.
  * REST API (AIT's EMIKAT legacy service, returns data in JSON format, replace 2846 by $emikatId): https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/tab.CLY_HAZARD_EVENTS_STUDY.2036/table/data

# [Exposure data (Population)](https://github.com/clarity-h2020/emikat/issues/10) calculated from EMIKAT:
This service is needed for EE Steps in advanced screening studies.
  * EMIKAT REST: (replace 2846 by $emikatId) https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/tab.CLY_EL_POPULATION_INTERPOLATED.2016/table/data?rownum=1000

  * or EMIKAT GeoJSON: https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/tab.CLY_EL_POPULATION_INTERPOLATED.2016/table/geojson?rownum=1000

  * or CSV: https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/tab.CLY_EL_POPULATION_INTERPOLATED.2016/table/csv?rownum=1000

  * or WMS: https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity:view.2955&bbox=4673500.0,1980000.0,4691500.0,1988000.0&width=768&height=341&srs=EPSG:3035&format=image/gif&CQL_FILTER=SZ_ID=2846

  * A WCS endpoint is not available.

# [Local Effects or Heatwaves](https://github.com/clarity-h2020/emikat/issues/12) - displays Mean Radiation Temperature, UTCI and Aparent Temperature for each Scenario, Time period, typical Events and for each Adaptation Project:

This service is needed for HC-**LE** Steps in advanced screening studies.

  * EMIKAT REST: (replace 2846 by $emikatId) https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/view.2974/table/data?rownum=1000&filter=PROJECT%3D'BASELINE'&filter=PERIOD%3D'Baseline'&filter=RCP%3D'Baseline'&filter=FREQUENCE%3D'Rare'&filter=SZ_ID%3D2846

NEW: 
https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2974/table/data?rownum=1000&filter=PROJECT%3D${study_variant}&filter=PERIOD%3D${time_period}&filter=RCP%3D${emissions_scenario}&filter=FREQUENCE%3D${event_frequency}&filter=SZ_ID%3D$emikat_id

  * or EMIKAT GeoJSON: https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/view.2974/table/geojson?rownum=1000&filter=PROJECT%3D'BASELINE'&filter=PERIOD%3D'Baseline'&filter=RCP%3D'Baseline'&filter=FREQUENCE%3D'Rare'&filter=SZ_ID%3D2846

NEW: 
https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2974/table/geojson?rownum=1000&filter=PROJECT%3D${study_variant}&filter=PERIOD%3D${time_period}&filter=RCP%3D${emissions_scenario}&filter=FREQUENCE%3D${event_frequency}&filter=SZ_ID%3D$emikat_id


  * or CSV: https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/view.2974/table/csv?rownum=1000&filter=PROJECT%3D'BASELINE'&filter=PERIOD%3D'Baseline'&filter=RCP%3D'Baseline'&filter=FREQUENCE%3D'Rare'&filter=SZ_ID%3D2846

NEW: 
https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2974/table/csv?rownum=1000&filter=PROJECT%3D${study_variant}&filter=PERIOD%3D${time_period}&filter=RCP%3D${emissions_scenario}&filter=FREQUENCE%3D${event_frequency}&filter=SZ_ID%3D$emikat_id

  * or WMS: https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity%3Aview.2974&bbox=4672000.0%2C1979500.0%2C4687500.0%2C1988000.0&width=768&height=421&srs=EPSG%3A3035&format=image%2Fgif&CQL_FILTER=PROJECT%3D%27BASELINE%27%20and%20PERIOD=%27Baseline%27%20AND%20RCP=%27Baseline%27%20AND%20FREQUENCE=%27Rare%27%20AND%20SZ_ID=2846&styles=T_A

NEW:
https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity%3Aview.2974&bbox=4672000.0%2C1979500.0%2C4687500.0%2C1988000.0&width=768&height=421&srs=EPSG%3A3035&format=image%2Fgif&CQL_FILTER=PROJECT%3D%27${study_variant}%27%20and%20PERIOD=%27${time_period}%27%20AND%20RCP=%27${emissions_scenario}%27%20AND%20FREQUENCE=%27${event_frequency}%27%20AND%20SZ_ID=${emikat_id}&styles=T_A

  * In this link you can adapt the following parameters:
>     PROJECT=${study_variant} - can be BASELINE or ADAPTATION-xx, currently just ADAPTATION-01
>     PERIOD=${time_period} - can be 'Baseline', '20110101-20401231', '20410101-20701231' and '20710101-21001231'
>     RCP=${emissions_scenario}  can be 'Baseline', 'rcp26', 'rcp45' and 'rcp85'
>     FREQUENCE=${event_frequency} can be 'Rare', 'Occassional' or 'Frequent'

>     SZ_ID=2846 has to be set to the current ${emikat_id}

>     styles=T_A for Apparent temperature
>     styles=T_TMRT for Mean Radiant Temperature
>     styles=T_UTCI for UTCI Temperature

>     The color schemas (STYLE colors) are currently fixed but not optimized !!!!

# [Impact Calculation Service (Mortality)](https://github.com/clarity-h2020/emikat/issues/9) for each Scenario, Time period, typical Events and for each Adaptation Project:

  * EMIKAT REST: (replace 2846 by $emikatId) https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/view.2975/table/data?rownum=1000&filter=PROJECT%3D'BASELINE'&filter=PERIOD%3D'Baseline'&filter=RCP%3D'Baseline'&filter=FREQUENCE%3D'Rare'&filter=SZ_ID%3D2846

  * or EMIKAT GeoJSON: https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/view.2975/table/geojson?rownum=1000&filter=PROJECT%3D'BASELINE'&filter=PERIOD%3D'Baseline'&filter=RCP%3D'Baseline'&filter=FREQUENCE%3D'Rare'&filter=SZ_ID%3D2846

  * or CSV: https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/view.2975/table/csv?rownum=1000&filter=PROJECT%3D'BASELINE'&filter=PERIOD%3D'Baseline'&filter=RCP%3D'Baseline'&filter=FREQUENCE%3D'Rare'&filter=SZ_ID%3D2846

  * or WMS: https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity%3Aview.2975&bbox=4672000.0%2C1979500.0%2C4687500.0%2C1988000.0&width=768&height=421&srs=EPSG%3A3035&format=image%2Fgif&CQL_FILTER=PROJECT%3D%27BASELINE%27%20and%20PERIOD=%27Baseline%27%20AND%20RCP=%27Baseline%27%20AND%20FREQUENCE=%27Rare%27%20AND%20SZ_ID=2846

  * In this link you can adapt the follwing parameters:
>     PROJECT=BASELINE ... (for future selection of an alternative ADAPTATION variants)
>     PERIOD='Baseline' ... (Alternatives are: '20110101-20401231', '20410101-20701231' and '20710101-21001231')
>     RCP='Baseline' ... (Alternatives are: 'rcp26', 'rcp45' and 'rcp85')
>     FREQUENCE='Rare' ... (Alternatives are: 'Occassional' or 'Frequent')

>     SZ_ID=2846 has to be set to the current $emikatID


>     The color schemas (STYLE colors) are currently fixed but not optimized !!!!


