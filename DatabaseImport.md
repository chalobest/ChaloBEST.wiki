This page is for documenting step-by-step how we go from raw BEST datasets for routes, stops, and schedules to the final ChaloBEST database, and GTFS. 

## 1. Database from BEST

The BEST datasets are officially updated every four months of the year, with effect from 1 March, 1 July, and 1 November annually. BEST has shared these datasets with us reliably since January 2011. 

Data comes in spreadsheet (xlsx) format with the following interlinked tables, on which ChaloBEST database depends for complete import:
* **RouteAtlas** contains schedules of every current bus route in detail, especially time, date, and route variations. 
* **RouteDetails** contains the current list of all routes with with a 4 digit code, all stops in each route with a 4 digit code, and distance between major stops every 1km or so. 
* **RouteMaster** contains a formatted list of all current routes, with mappings between the 4 digit code found in RouteDetails and its matching alias in RouteAtlas. 
* **StopMaster** contains the current list of all bus stops with a 4 digit code each, and an area code of 4 digits for the area in which the stop falls, and a road code of 4 digits for the road on which the stop falls.
* **AreaMaster** contains the current list of areas in Mumbai with a 4 digit code each. 
* **RoadMaster** contains the current list of areas in Mumbai with a 4 digit code each. 


## 2. Stops, Areas, Roads, Route Import

Import of StopMaster, AreaMaster and RoadMaster as given by BEST, with foreign keys for StopCode, AreaCode and RoadCode which link them together.


## 3. UniqueRoutes Import

As given in RouteAtlas, every route has unique variations, from the full extent of the From-To route to midway stops and morning and night routes while buses are shunted between home depots. Therefore every Route has several UniqueRoutes. 


## 4. **MatchStops** of First/Last Stops in RouteAtlas 
* http://chalobest.in/matchstops


## 5. **EditStops** to Geo-Locate StopMaster
* http://chalobest.in/editstops

## 6. **EditStops** to add Marathi and Alternative Stop Names
* http://chalobest.in/editstops

## 7. **Stats** to Track Progress of StopMapping
* http://chalobest.in/stats

## 8. **ChaloBEST Admin** to add Marathi Areas and Road Names 
* Areas Admin http://chalobest.in/admin/mumbai/area/
* Roads Admin http://chalobest.in/admin/mumbai/road/
* Stops Admin http://chalobest.in/admin/mumbai/stop/

## 9. **ChaloBEST Admin** to add and verify Holidays
* Holidays Admin http://chalobest.in/admin/mumbai/holiday/

## 10. Database Checking and Reporting
* Error Log for BEST
* Questions for BEST

## 11. Fix Missing Values in RouteAtlas

As given in RouteAtlas, in many instances the Headway/Frequency and Runtime for UniqueRoutes are missing for some variations. What we do in this case is to copy up and down... back and forth...

## 12. Convert to GTFS

* http://gtfs.chalobest.in

## 13. GTFS Validation & Error Checking

* GTFS Validation Results http://gtfs.chalobest.in/gtfs_0.9.5.log.html

## 14. Deploy OpenTripPlanner

* http://trip.chalobest.in
* Amalgamate Mumbai Suburban Railways schedules/timetable

## 15. Build ChaloBEST Android Application

* http://droid.chalobest.in