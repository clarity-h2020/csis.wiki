Follow the links below for a list of all service paths that are used in data pacakges:
* https://csis.myclimateservice.eu/maintenance/resources/paths
* https://csis.myclimateservice.eu/maintenance/resources/paths2

***

The following are the currently available service endpoints that typically the CSIS is using for accessing data (from the DataPackage resources) or perform calculations carried out by external services (i.e., EMIKAT)

* Metadata Catalogue (CKAN):
  * https://ckan.myclimateservice.eu

* Geoserver instances
  * ATOS (hosts datasets referring to European land use and cities): 
    * WFS: http://services.clarity-h2020.eu:8080/geoserver/clarity/ows?service=WFS
    * WMS: http://services.clarity-h2020.eu:8080/geoserver/clarity/ows?service=WMS
  
  * Meteogrid (hosts datasets referring to European wide hazard indexes and population exposure)
    * WCS: https://clarity.meteogrid.com/geoserver/ows?service=WCS&version=2.0.1&request=GetCapabilities
    * WMS: https://clarity.meteogrid.com/geoserver/ows?service=wms&version=1.3.0&request=GetCapabilities

* Hazard Index Lookup Service
  * REST API (Meteogrid legacy service): https://clarity.meteogrid.com/api/

* Hazard Event Lookup Service - Displace all Events typically for Study Area
  * REST API (AIT's EMIKAT legacy service, returns data in CSV format): https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/tab.CLY_HAZARD_EVENTS_STUDY.2036/table/data
  * WFS:
  * WMS: https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity:view.2813&styles=DamageLevel1Q&bbox=4650500.0,1942000.0,4713000.0,1995500.0&width=768&height=657&srs=EPSG:3035&format=image/gif&cql_filter=HAZARD_EVENT='HW.6d_34C'

* Exposure data (Population) calculated from EMIKAT:
  EMIKAT REST: (replace 2846 by $emikatId) https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/tab.CLY_EL_POPULATION_INTERPOLATED.2016/table/data?rownum=1000

   or EMIKAT GeoJSON: https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/tab.CLY_EL_POPULATION_INTERPOLATED.2016/table/geojson?rownum=1000

   or CSV: https://service.emikat.at/EmiKatTst/api/scenarios/2846/feature/tab.CLY_EL_POPULATION_INTERPOLATED.2016/table/csv?rownum=1000

   or WMS: https://service.emikat.at/geoserver/clarity/wms?service=WMS&version=1.1.0&request=GetMap&layers=clarity:view.2955&bbox=4673500.0,1980000.0,4691500.0,1988000.0&width=768&height=341&srs=EPSG:3035&format=image/gif&CQL_FILTER=SZ_ID=2846

   A WCS endpoint is not available.

* Impact Calculation Service (damage level functions)
  * REST API (AIT's EMIKAT legacy service, returns data in CSV format): 



