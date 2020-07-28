Follow the links below for a list of all service paths that are used in data pacakges:
* https://csis.myclimateservice.eu/maintenance/resources/paths
* https://csis.myclimateservice.eu/maintenance/resources/paths2

***

The following are the currently available service endpoints that typically the CSIS is using for accessing data (from the DataPackage resources) or perform calculations carried out by external services (i.e., EMIKAT)

# Metadata Catalogue (CKAN):
  * https://ckan.myclimateservice.eu

# Geoserver instances (ATOS)
## Datasets referring to European land use and cities: 
    * WFS: https://geoserver.myclimateservice.eu/geoserver/clarity/ows?service=WFS&version=2.0.1&request=GetCapabilities
    * WMS: https://geoserver.myclimateservice.eu/geoserver/clarity/ows?service=WMS&version=1.3.0&request=GetCapabilities
  
## Datasets referring to European wide hazard indexes and population exposure:
    * WCS: https://geoserver.myclimateservice.eu/geoserver/europe/ows?service=WCS&version=2.0.1&request=GetCapabilities
    * WMS: https://geoserver.myclimateservice.eu/geoserver/europe/ows?service=WMS&version=1.3.0&request=GetCapabilities

# Hazard Index Lookup Service
  * REST API (Meteogrid legacy service): https://clarity.meteogrid.com/api/

# EMIKAT APIs

## [Hazard Event Lookup Service](https://github.com/clarity-h2020/emikat/issues/11) - Displace all Events typically for Study Area
This service is needed for HC Steps in advanced screening studies.
  * REST API (AIT's EMIKAT legacy service, returns data in JSON format, replace ${emikat_id} by 2846): https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/tab.CLY_HAZARD_EVENTS_STUDY.2036/table/data

## [Exposure data (Population)](https://github.com/clarity-h2020/emikat/issues/10) calculated from EMIKAT:
This service is needed for EE Steps in advanced screening studies.
  * EMIKAT REST: (replace ${emikat_id} by 2846) https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/tab.CLY_EL_POPULATION_INTERPOLATED.2016/table/data?rownum=1000

  * or EMIKAT GeoJSON: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/tab.CLY_EL_POPULATION_INTERPOLATED.2016/table/geojson?rownum=1000

  * or CSV: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/tab.CLY_EL_POPULATION_INTERPOLATED.2016/table/csv?rownum=1000

  * or WMS: https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity:view.2955&bbox=4673500.0,1980000.0,4691500.0,1988000.0&width=768&height=341&srs=EPSG:3035&format=image/gif&CQL_FILTER=SZ_ID=${emikat_id}

  * A WCS endpoint is not available.

## [Local Effects or Heatwaves](https://github.com/clarity-h2020/emikat/issues/12) - displays Mean Radiation Temperature, UTCI and Aparent Temperature for each Scenario, Time period, typical Events and for each Adaptation Project:

This service is needed for HC-**LE** Steps in advanced screening studies.

  * EMIKAT REST: (replace ${emikat_id} by 2846) 
https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2974/table/data?rownum=1000&filter=STUDY_VARIANT%3D${study_variant}&filter=TIME_PERIOD%3D${time_period}&filter=EMISSIONS_SCENARIO%3D${emissions_scenario}&filter=EVENT_FREQUENCY%3D${event_frequency}&filter=SZ_ID%3D${emikat_id}

  * or EMIKAT GeoJSON: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2974/table/geojson?rownum=1000&filter=STUDY_VARIANT%3D${study_variant}&filter=TIME_PERIOD%3D${time_period}&filter=EMISSIONS_SCENARIO%3D${emissions_scenario}&filter=EVENT_FREQUENCY%3D${event_frequency}&filter=SZ_ID%3D${emikat_id}


  * or CSV: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2974/table/csv?rownum=1000&filter=STUDY_VARIANT%3D${study_variant}&filter=TIME_PERIOD%3D${time_period}&filter=EMISSIONS_SCENARIO%3D${emissions_scenario}&filter=EVENT_FREQUENCY%3D${event_frequency}&filter=SZ_ID%3D${emikat_id}

  * or WMS: https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity%3Aview.2974&bbox=4672000.0%2C1979500.0%2C4687500.0%2C1988000.0&width=768&height=421&srs=EPSG%3A3035&format=image%2Fgif&CQL_FILTER=STUDY_VARIANT%3D%27${study_variant}%27%20and%20TIME_PERIOD=%27${time_period}%27%20AND%20EMISSIONS_SCENARIO=%27${emissions_scenario}%27%20AND%20EVENT_FREQUENCY=%27${event_frequency}%27%20AND%20SZ_ID=${emikat_id}&styles=T_A

  * In this link you can adapt the following parameters:
>     STUDY_VARIANT=${study_variant} - can be BASELINE or ADAPTATION-xx, currently just ADAPTATION-01
>     TIME_PERIOD=${time_period} - can be 'Baseline', '20110101-20401231', '20410101-20701231' and '20710101-21001231'
>     EMISSIONS_SCENARIO=${emissions_scenario}  can be 'Baseline', 'rcp26', 'rcp45' and 'rcp85'
>     EVENT_FREQUENCY=${event_frequency} can be 'Rare', 'Occassional' or 'Frequent'

>     SZ_ID has to be set to the current ${emikat_id}

>     styles=T_A for Apparent temperature
>     styles=T_TMRT for Mean Radiant Temperature
>     styles=T_UTCI for UTCI Temperature

>     The color schemas (STYLE colors) are currently fixed but not optimized !!

## [Local Effects for pluvial flood] - displays propability of flood events for each Scenario, Time period, typical Events and for each Adaptation Project:

The logic is the same as in the case of Local Effects for Heatwaves. 
Replace only the featurename view.2974  by view.3136.

For WMS service the supported styles are:   !!!TBS!!

## [Local Effects combined] displays results of local efect calculation for different event types for each Scenario, Time period, typical Events and for each Adaptation Project:

This service is needed for HC-**LE** Steps in advanced screening studies.

  * EMIKAT REST: (replace ${emikat_id} by 2846) 
https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.3154/table/data?rownum=1000&filter=STUDY_VARIANT%3D${study_variant}&filter=TIME_PERIOD%3D${time_period}&filter=EMISSIONS_SCENARIO%3D${emissions_scenario}&filter=EVENT_FREQUENCY%3D${event_frequency}&filter=SZ_ID%3D${emikat_id}

  * or EMIKAT GeoJSON: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.3154/table/geojson?rownum=1000&filter=STUDY_VARIANT%3D${study_variant}&filter=TIME_PERIOD%3D${time_period}&filter=EMISSIONS_SCENARIO%3D${emissions_scenario}&filter=EVENT_FREQUENCY%3D${event_frequency}&filter=SZ_ID%3D${emikat_id}


  * or CSV: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.3154/table/csv?rownum=1000&filter=STUDY_VARIANT%3D${study_variant}&filter=TIME_PERIOD%3D${time_period}&filter=EMISSIONS_SCENARIO%3D${emissions_scenario}&filter=EVENT_FREQUENCY%3D${event_frequency}&filter=SZ_ID%3D${emikat_id}

  * or WMS: https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity%3Aview.3154&bbox=4672000.0%2C1979500.0%2C4687500.0%2C1988000.0&width=768&height=421&srs=EPSG%3A3035&format=image%2Fgif&CQL_FILTER=STUDY_VARIANT%3D%27${study_variant}%27%20and%20TIME_PERIOD=%27${time_period}%27%20AND%20EMISSIONS_SCENARIO=%27${emissions_scenario}%27%20AND%20EVENT_FREQUENCY=%27${event_frequency}%27%20AND%20SZ_ID=${emikat_id}&styles=${styles}

  * In this link you can adapt the following parameters:
>     STUDY_VARIANT=${study_variant} - can be BASELINE or ADAPTATION-xx, currently just ADAPTATION-01
>     TIME_PERIOD=${time_period} - can be 'Baseline', '20110101-20401231', '20410101-20701231' and '20710101-21001231'
>     EMISSIONS_SCENARIO=${emissions_scenario}  can be 'Baseline', 'rcp26', 'rcp45' and 'rcp85'
>     EVENT_FREQUENCY=${event_frequency} can be 'Rare', 'Occassional' or 'Frequent'

>     SZ_ID has to be set to the current ${emikat_id}

>     styles=HW_T_A for Apparent temperature 
>     styles=HW_T_TMRT for Mean Radiant Temperature
>     styles=HW_T_UTCI for UTCI Temperature
>     styles=HW_DISCOMFORT_LEVEL for discomfort level (1..5)
>     styles=PF_PROP for flood propability (0..100)


## [Impact Calculation Service (Mortality)](https://github.com/clarity-h2020/emikat/issues/9) for each Scenario, Time period, typical Events and for each Adaptation Project:

  * EMIKAT REST: (replace ${emikat_id} by 2846 for testing) https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2975/table/data?rownum=1000&filter=STUDY_VARIANT%3D’${study_variant}’&filter=TIME_PERIOD%3D’${time_period}’&filter=EMISSIONS_SCENARIO%3D’${emissions_scenario}’&filter=EVENT_FREQUENCY%3D’${event_frequency}’&filter=SZ_ID%3D${emikat_id}
  * or EMIKAT GeoJSON: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2975/table/geojson?rownum=1000&filter=STUDY_VARIANT%3D’${study_variant}’&filter=TIME_PERIOD%3D’${time_period}’&filter=EMISSIONS_SCENARIO%3D’${emissions_scenario}’&filter=EVENT_FREQUENCY%3D’${event_frequency}’&filter=SZ_ID%3D${emikat_id}
  * or CSV: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2975/table/csv?rownum=1000&filter=STUDY_VARIANT%3D’${study_variant}’&filter=TIME_PERIOD%3D’${time_period}’&filter=EMISSIONS_SCENARIO%3D’${emissions_scenario}’&filter=EVENT_FREQUENCY%3D’${event_frequency}’&filter=SZ_ID%3D${emikat_id}
  * or WMS: https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity%3Aview.2975&bbox=4672000.0%2C1979500.0%2C4687500.0%2C1988000.0&width=768&height=421&srs=EPSG%3A3035&format=image%2Fgif&CQL_FILTER=STUDY_VARIANT%3D%27${study_variant}%27%20and%20TIME_PERIOD=%27${time_period}%27%20AND%20EMISSIONS_SCENARIO=%27${emissions_scenario}%27%20AND%20EVENT_FREQUENCY=%27${event_frequency}%27%20AND%20SZ_ID=${emikat_id}


  * In these links you can adapt the following parameters:
>     STUDY_VARIANT=BASELINE ... (for future selection of an alternative ADAPTATION variants)
>     TIME_PERIOD='Baseline' ... (Alternatives are: '20110101-20401231', '20410101-20701231' and '20710101-21001231')
>     EMISSIONS_SCENARIO='Baseline' ... (Alternatives are: 'rcp26', 'rcp45' and 'rcp85')
>     EVENT_FREQUENCY='Rare' ... (Alternatives are: 'Occassional' or 'Frequent')

>     SZ_ID=2846 has to be set to the current $emikatID


>     The color schemas (STYLE colors) are currently fixed but not optimized !!!!


## [Impact results combined] for each Scenario, Time period, typical Events and for each Adaptation Project:

  * EMIKAT REST: (replace ${emikat_id} by 2846 for testing) https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.3155/table/data?rownum=1000&filter=STUDY_VARIANT%3D’${study_variant}’&filter=TIME_PERIOD%3D’${time_period}’&filter=EMISSIONS_SCENARIO%3D’${emissions_scenario}’&filter=EVENT_FREQUENCY%3D’${event_frequency}’&filter=SZ_ID%3D${emikat_id}
  * or EMIKAT GeoJSON: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.3155/table/geojson?rownum=1000&filter=STUDY_VARIANT%3D’${study_variant}’&filter=TIME_PERIOD%3D’${time_period}’&filter=EMISSIONS_SCENARIO%3D’${emissions_scenario}’&filter=EVENT_FREQUENCY%3D’${event_frequency}’&filter=SZ_ID%3D${emikat_id}
  * or CSV: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.3155/table/csv?rownum=1000&filter=STUDY_VARIANT%3D’${study_variant}’&filter=TIME_PERIOD%3D’${time_period}’&filter=EMISSIONS_SCENARIO%3D’${emissions_scenario}’&filter=EVENT_FREQUENCY%3D’${event_frequency}’&filter=SZ_ID%3D${emikat_id}
  * or WMS: https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity%3Aview.3155&bbox=4672000.0%2C1979500.0%2C4687500.0%2C1988000.0&width=768&height=421&srs=EPSG%3A3035&format=image%2Fgif&CQL_FILTER=STUDY_VARIANT%3D%27${study_variant}%27%20and%20TIME_PERIOD=%27${time_period}%27%20AND%20EMISSIONS_SCENARIO=%27${emissions_scenario}%27%20AND%20EVENT_FREQUENCY=%27${event_frequency}%27%20AND%20SZ_ID=${emikat_id}


  * In these links you can adapt the following parameters:
>     STUDY_VARIANT=BASELINE ... (for future selection of an alternative ADAPTATION variants)
>     TIME_PERIOD='Baseline' ... (Alternatives are: '20110101-20401231', '20410101-20701231' and '20710101-21001231')
>     EMISSIONS_SCENARIO='Baseline' ... (Alternatives are: 'rcp26', 'rcp45' and 'rcp85')
>     EVENT_FREQUENCY='Rare' ... (Alternatives are: 'Occassional' or 'Frequent')

>     SZ_ID=2846 has to be set to the current $emikatID

>     styles=HW_EXPOSEDQUANTITY for number of exposed persons
>     styles=HW_DAMAGEPROBABILITY for damage propability
>     styles=HW_DAMAGEQUANITITY for the number of affected persons
>     styles=HW_DISCOMFORT_LEVEL for discomfort level (1..5)
>     styles=HW_POPULATION_DENSITY_CLASS for population density class (1..5)
>     styles=HW_HEAT_WAVE_IMPACT for heat wave impact (1..25)
>     styles=AO_COST_DEVELOPMENT for the adaptation cost for development in €
>     styles=AO_COST_MAINTENANCE for the adaptation cost for maintenance in €
>     styles=AO_COST_RETROFITTING for the adaptation cost for retrofitting in €
>     styles=PF_DAMAGEPROPABILITY for flood damage propability
>     styles=PF_DAMAGE_CLASS for flood damage class
>     styles=PF_FLOOD_IMPACT_EURO for the flood impacts in Euro


## [Aggregated impact for all event types] for each Scenario, Time period, typical Events and for each Adaptation Project:

  * EMIKAT REST: (replace ${emikat_id} by 2846 for testing) https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2994/table/data?rownum=1000&filter=STUDY_VARIANT%3D’${study_variant}’&filter=TIME_PERIOD%3D’${time_period}’&filter=EMISSIONS_SCENARIO%3D’${emissions_scenario}’&filter=EVENT_FREQUENCY%3D’${event_frequency}’&filter=SZ_ID%3D${emikat_id}
  * or CSV: https://service.emikat.at/EmiKatTst/api/scenarios/${emikat_id}/feature/view.2994/table/csv?rownum=1000&filter=STUDY_VARIANT%3D’${study_variant}’&filter=TIME_PERIOD%3D’${time_period}’&filter=EMISSIONS_SCENARIO%3D’${emissions_scenario}’&filter=EVENT_FREQUENCY%3D’${event_frequency}’&filter=SZ_ID%3D${emikat_id}

  * In these links you can adapt the following parameters:
>     STUDY_VARIANT=BASELINE ... (for future selection of an alternative ADAPTATION variants)
>     TIME_PERIOD='Baseline' ... (Alternatives are: '20110101-20401231', '20410101-20701231' and '20710101-21001231')
>     EMISSIONS_SCENARIO='Baseline' ... (Alternatives are: 'rcp26', 'rcp45' and 'rcp85')
>     EVENT_FREQUENCY='Rare' ... (Alternatives are: 'Occassional' or 'Frequent')

 The following columns will be returned:
`    "STUDY_VARIANT",`
    `"TIME_PERIOD",`
    `"EMISSIONS_SCENARIO",`
    `"EVENT_FREQUENCY",`
    `"SZM_SZENARIO_REF",`
    `"HW_EXPOSEDQUANTITY",`
    `"HW_DAMAGEQUANTITY",`
    `"HW_DISCOMFORT_LEVEL",`
    `"HW_HEAT_WAVE_IMPACT",`
    `"COST_DEVELOPMENT",`
    `"COST_MAINTENANCE",`
    `"COST_RETROFITTING",`
    `"PF_FLOOD_IMPACT_EURO",`
    `"PF_DAMAGEPROBABILITY",`
    `"PF_DAMAGE_CLASS"`
