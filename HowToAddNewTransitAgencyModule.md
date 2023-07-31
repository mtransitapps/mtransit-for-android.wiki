# How to add new transit agency module (WIP)

- Pick project directory ID: 
```
2 letter country code + city/area name + agency name + transport mode 
(ca-city-transit-agency-bus)
```
- [Create new git repositories](https://github.com/organizations/mtransitapps/repositories/new) for Gradle, Android & Agency Parser projects.
    - https://github.com/mtransitapps/ca-city-transit-agency-bus-gradle
    - https://github.com/mtransitapps/ca-city-transit-agency-bus-android
    - https://github.com/mtransitapps/ca-city-transit-agency-bus-parser (if GTFS based, not GBFS)
- Checkout Gradle project (https://github.com/mtransitapps/ca-city-transit-agency-bus-gradle)
```
git clone -b mmathieum git@github.com:mtransitapps/ca-city-transit-agency-bus-gradle.git
```
- Add git sub-modules
```
git submodule add https://github.com/mtransitapps/commons.git commons
git submodule add https://github.com/mtransitapps/commons-java.git common-java
git submodule add https://github.com/mtransitapps/parser.git parser (if GTFS based, not GBFS)
git submodule add https://github.com/mtransitapps/commons-android.git commons-android
git submodule add https://github.com/mtransitapps/ca-city-transit-agency-bus-parser.git agency-parser (if GTFS based, not GBFS)
git submodule add https://github.com/mtransitapps/ca-city-transit-agency-bus-android.git app-android
```
Or to add existing submodule
```bash
git submodule add -- "$(git -C ./submodule-directory/ remote get-url origin)" ./submodule-directory/
```