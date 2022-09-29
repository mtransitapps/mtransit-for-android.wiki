# How to add new transit agency module (WIP)

- Pick project directory ID: 
> `2 letter country code + city/area name + agency name + transport mode` (ca-city-transit-agency-bus)
- [Create new git repositories](https://github.com/organizations/mtransitapps/repositories/new) for Gradle, Android & Agency Parser projects.
    - https://github.com/mtransitapps/ca-city-transit-agency-bus-gradle
    - https://github.com/mtransitapps/ca-city-transit-agency-bus-android
    - https://github.com/mtransitapps/ca-city-transit-agency-bus-parser (if GTFS based, not GBFS)
- Checkout Gradle project (https://github.com/mtransitapps/ca-city-transit-agency-bus-gradle)
- Add git sub-modules
    - https://github.com/mtransitapps/commons
    - https://github.com/mtransitapps/commons-java
    - https://github.com/mtransitapps/parser (if GTFS based, not GBFS)
    - https://github.com/mtransitapps/commons-android
    - https://github.com/mtransitapps/ca-city-transit-agency-bus-android
    - https://github.com/mtransitapps/ca-city-transit-agency-bus-parser (if GTFS based, not GBFS)