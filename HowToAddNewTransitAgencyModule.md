# How to add new transit agency module (WIP) ➕🆕

## Git repository setup

- Pick project directory ID: 
> 2 letter country code + location + agency name + transport mode 
(xx-location-transit-agency-bus)

- [Use template repository](https://github.com/new?template_name=xx-location-transit-agency-type-android&template_owner=mtransitapps): https://github.com/mtransitapps/xx-location-transit-agency-type-android
```
gh repo create mtransitapps/<countrycode-location-agency-name-type-android> --disable-wiki --public --template mtransitapps/xx-location-transit-agency-type-android --clone
```
<!--
- _(Alternative: use an existing module repository as a starting point)_
-->

- _(OR [Create new git repository](https://github.com/organizations/mtransitapps/repositories/new) `https://github.com/mtransitapps/xx-location-transit-agency-bus-android` with default branch `master` (default for `mtransitapps` org) and a README & LICENSE to have 1 commit on the default branch <!-- or use `git commit --allow-empty -m "First commit" & git push` after cloning --> ([gh repo create](https://cli.github.com/manual/gh_repo_create)))_
```
gh repo create mtransitapps/xx-location-transit-agency-bus-android --disable-wiki --public --add-readme --license=apache-2.0 --clone
```
<!-- TODO links to main wiki in repo wiki? -->
<!-- AUTO: - Set repo description
```
gh repo edit --description "DSsdas" --homepage ""
```
-->
<!--
- Clone the repo project (https://github.com/mtransitapps/xx-location-transit-agency-bus-android)
```
git clone git@github.com:mtransitapps/xx-location-transit-agency-bus.git
```
-->
- Create setup branch:
```
git switch -c <username>/setup
```
- Create Setup issue from [template](https://github.com/mtransitapps/xx-location-transit-agency-type-android/blob/master/.github/ISSUE_TEMPLATE/module-setup.md):
```
gh issue create --assignee "@me" --template "Setup module" --title "Setup" --type "Feature"
```
Local git submodules setup:
```
./sh/git/submodules_init.sh
```

<!-- TODO: init repo values from GTFS/GBFS url -->
## Agency config setup

- in `/config` directory: 
  - `agency_name`: all valid agency names (short -> long) <!-- TO BE OPTIONAL LATER -->
  - `cities`: static list of cities deserved by the agency <!-- TO BE GENERATED LATER -->
  - `input_url`: GTFS static url
  - `input_url_next`: (optional) another GTFS static url for future schedule
  - `parent_agency_name`: (optional) all valid parent agency names (short -> long)
  - `parent_agency_color`: (optional) the parent agency color
  - `pkg`: package name for Play Store like `org.mtransit.android.ca_location_transit_agency_bus`
  - `source_url`: web page URL where the GTFS static feed is shared
  - `state`: (optional) state/territories/provinces names (short -> long)
  - `gtfs`: 
    - `agency.json`: JSON file containing agency settings ([source](https://github.com/mtransitapps/parser/blob/master/src/main/java/org/mtransit/parser/config/gtfs/data/AgencyConfig.kt))
      - `target_route_type_id`: (required) route type integer from GTFS Static [routes.route_type](https://gtfs.org/documentation/schedule/reference/#routestxt)
      - `default_color`: (required) default color if not extracted from routes colors
      <!-- optional
      - `default_strings_cleaner_enabled`: (recommended) default string cleaner enabled/disabled (based on language/country/field)
      - `default_color_enabled`: (recommended) default color enabled/disabled for agency (based on routes colors)
      - `service_id_cleanup_regex`: (recommended) regex to clean `service_id` so it's more stable across schedule changes
      - `service_id_clean_merged`: (recommended) remove `_merged_*` from `service_id`
      -->
      - ...
    - `route.json`: JSON file containing route settings ([source](https://github.com/mtransitapps/parser/blob/master/src/main/java/org/mtransit/parser/config/gtfs/data/RouteConfig.kt))
      <!-- optional
      - `default_route_id_enabled`: (recommended) default route ID number generated from `routes.route_id` string
      - `use_route_short_name_for_route_id`: (recommended) generate route ID number from `routes.route_short_name` instead of `routes.route_id`
      - `[route/trip/stop]_id_cleanup_regex`: (recommended) regex to clean `[route/trip/stop]_id` so it's more stable across schedule changes
      - `[route/trip/stop]_id_clean_merged`: (recommended) remove `_merged_*` from `[route/trip/stop]_id`
      - `direction_finder_enabled`: (recommended) turn on direction string finder from `trips.trip_headsign`
      -->
      - ...
    - _(only set values when different from default)_
    - _(to add comments to the JSON config related to a field: append `_comment` the field name like `field_name_comment` for comments about `field_name`)_
  - `lang`: (optional) language code for the agency (default: `en`)
    - `fr`: file presence indicate that agency supports french language
  - `store`:
    - `internal`: empty file presence indicating to automation that this module is available in `Internal` channel
    <!--
    - `alpha`: empty file presence indicating to automation that this module is available in `Alpha` channel
    - `beta-private`: empty file presence indicating to automation that this module is available in `Beta (Private)` channel
    -->
    <!--
    - `production`: empty file presence indicating to automation that this module is available in Production channel
    -->
- in `/app-android` directory:
  - `src/main/res/values/`
    - route/direction/stop agencies: `#GTFS`
      - `gtfs_rts_values.xml`: GTFS static settings ([source](https://github.com/mtransitapps/commons-android/blob/master/src/main/res/values/gtfs_rts_values.xml))
        - `gtfs_rts_db_version`: `integer` that will be automatically overwritten (`0`)
        - `gtfs_rts_contact_us[_fr]`: `string` with the URL of the contact us web page
        - `gtfs_rts_fares[_fr]`: `string` with the URL of the fares web page
      <!-- Not needed anymore
      - `gtfs_rts_values_gen.xml`: GTFS static settings (generated) <- [so](https://github.com/mtransitapps/commons-android/pull/57)[on](https://github.com/mtransitapps/commons/pull/557) not required
        - `gtfs_rts_agency_type`: route type integer from GTFS Static [routes.route_type](https://gtfs.org/documentation/schedule/reference/#routestxt)
      -->
      - `gtfs_real_time_values.xml`: GTFS Real-Time settings ([source](https://github.com/mtransitapps/commons-android/blob/master/src/main/res/values/gtfs_real_time_values.xml))
      - `next_bus_values.xml`: Next Bus settings ([source](https://github.com/mtransitapps/commons-android/blob/master/src/main/res/values/next_bus_values.xml))
    - bikes agencies: `#GBFS`
      - `bike_station_values.xml`: GBFS settings ([source](https://github.com/mtransitapps/commons-android/blob/master/src/main/res/values/bike_station_values.xml))
    - common:
      <!--
      - `instagram_values.xml`: Instagram news settings ([source](https://github.com/mtransitapps/commons-android/blob/master/src/main/res/values/instagram_values.xml)) (not working at the moment)
      -->
      - `rss_values.xml`: RSS news settings ([source](https://github.com/mtransitapps/commons-android/blob/master/src/main/res/values/rss_values.xml))
      - `twitter_values.xml`: Twitter/X news settings ([source](https://github.com/mtransitapps/commons-android/blob/master/src/main/res/values/twitter_values.xml))
      - `youtube_values.xml`: YouTube news settings ([source](https://github.com/mtransitapps/commons-android/blob/master/src/main/res/values/youtube_values.xml))
  - `src/play/listings/` (automatically generated)
  <!--
    - generate images with:
    ```
    gh workflow run mt-image-gen.yml --ref $(git rev-parse --abbrev-ref HEAD) -f commitDirectly=true
    ```
  -->

## Initial pull request
- Deploy shared & generated files with [commons:sh/shared_setup.sh](https://github.com/mtransitapps/commons/blob/master/sh/shared_setup.sh)
```
./commons/sh/shared_setup.sh
```
- verify generated files (git submodules...) and stage all current changes with `git add .`
- (RDS agencies only) <- this _should be_ done automatically when opening the PR <!-- TODO: check this for next agency -->
  - download input data with [commons:shared-opt-dir/agency-parser/sh/download.sh](https://github.com/mtransitapps/commons/blob/master/shared-opt-dir/agency-parser/sh/download.sh):
  ```
  ./agency-parser/sh/download.sh
  ```
  - prepare downloaded input data with [commons:shared-opt-dir/agency-parser/sh/prepare_only.sh](https://github.com/mtransitapps/commons/blob/master/shared-opt-dir/agency-parser/sh/prepare_only.sh):
  ```
  ./agency-parser/sh/prepare_only.sh
  ```
  - parse current data with [commons:shared-opt-dir/agency-parser/sh/parse_current.sh](https://github.com/mtransitapps/commons/blob/master/shared-opt-dir/agency-parser/sh/parse_current.sh)
  ```
  ./agency-parser/sh/parse_current.sh
  ```
  <!-- - parse next data with [commons:shared-opt-dir/agency-parser/sh/parse_next.sh](https://github.com/mtransitapps/commons/blob/master/shared-opt-dir/agency-parser/sh/parse_next.sh) DONE automatically in PR -->
  - verify and stage all new changes with with `git add .`
<!-- - Create "setup" branch with `git switch -C setup` -->
- Commit and push staged changes with `git commit -m "Setup" && git push`
- Open pull request for this branch with `gh pr create --draft --assignee "@me" --fill-first`

- Once PR looks good✨, it can be merged🔀.
<!-- - (?) Then manually trigger `mt-sync-code-data.yml` workflow to generate 1st GitHub release with an release APK asset -->
<!-- - (?) Can trigger `mt-release.yml` workflow to generate 1st AAB. -->

- Trigger [app screenshots](/#app-screenshots) workflow with:
```
gh workflow run mt-record-screenshots.yml --ref $(git rev-parse --abbrev-ref HEAD) -f buildFromSource=true
```
- Once app screenshots are captured, review them to ensure they are correct and can be merged🔀. (if not during service hours, plan to retake screenshot next business day during service hours)
- Add to agency modules list [data/modules.json](https://github.com/mtransitapps/mtransitapps.github.io/blob/master/data/modules.json) in [mtransitapps.github.io](https://github.com/mtransitapps/mtransitapps.github.io) with "internal" "store" channel
<!-- - Update [ISSUE_TEMPLATE/modules-list.md](https://github.com/mtransitapps/mtransit-for-android/blob/master/.github/ISSUE_TEMPLATE/modules-list.md) -->
<!--
- ... (WIP)
-->
<!-- DONE: 
- trigger `MT sync code & data` workflow to sync latest code (+generate) & download & parse latest data <- this _should be_ done automatically when opening the PR
-->
<!-- TODO HERE NOW -->
<!-- - After `MT sync code & data` workflow has run on PR, pull latest changes with `git pull` -->
## Play Store setup
_(need (Admin?) Play Store console access)_
- Create new app on [Play Store console](https://play.google.com/console/developers/create-new-app)
  - `App name`: from `/app-android/src/main/play/listings/en-US/title.txt`
  - `Package name`: from `/config/pkg`
  - `Default language`: `English (United States)` (default)
  - `App or game`: 🔘 `App`
  - `Free or paid`: 🔘 `Free`
  - `You'll get automatic protection`: `Turn off` (do NOT want to prevent unauthorized redistribution outside of Play Store)
  - `Declarations`: ☑️ Developer Program Policies & ☑️ US export laws
<!--
- `Test and release` > `App integrity` > `Play app signing` > `Settings` (available later?)
  - `App Signing`: _do NOT use Play App Signing_, instead re-use signing key from main "MonTransit" app
-->
- `Grow users` > `Store presence`
  - `Store listings`
```
gh workflow run mt-store-listing-push.yml --ref $(git rev-parse --abbrev-ref HEAD) -f allowNonDefault=true
```
  <!--   - `Create default store listing`: use texts & images from `/app-android/src/main/play/listings/` -->
  - `Store settings`
    - `Category`: `Maps & Navigation`
    - `Tags`: `Bus`(?), `Public transport`, `Train`(?), `Travel & local`
    <!-- - `Email address`: from `/app-android/src/main/play/contact-email.txt` -->
    <!-- - `Website`: from `/app-android/src/main/play/contact-website.txt` -->
- `Monitor and improve`
  - `Policy and programs` > `App content`
    - `Advertising ID` > 🔘 `No`
    - `Ads` > 🔘 `No, my app does not contain ads`
    - `App access` > 🔘 `All functionality in my app is available without any access restrictions`
    - `App-level trader status and Terms of Service` > 🔘 `No, my trader status does not apply to this app`
    - `Content ratings`
      - `Email address`, `All Other App Types`, ☑️ `I agree... IARC`
      - 🔘 `No` for all questions.
    - `Data safety`
      - `Data collection and security` > 🔘 `No`
    - `Financial features` > 🔘 `My app doesn't provide any financial features`
    - `Government apps`-> 🔘 `No`
    - `Health apps` > 🔘 `My app does not have any health features`
    - `Target audience and content` > ☑️ `18 and over`
    - `Privacy Policy`:
      ```
      https://mtransitapps.github.io/privacy
      ```
- `Test and release`
  - `Advanced settings`
    - `Inline Installs` > ☑️ `Enable Inline Installs`
  - `Production`
    - 🗺️ `Countries/regions`: target All countries/regions
  - `Testing`
    - `Closed testing`: _(optional, only if not intended for immediate `Production` release)_
      <details>

      - `Create track` with name:
        ```
        Beta (Private)
        ```
      - `Testers`:
        - 🔘 Google Groups:
          ```
          montransit-beta@googlegroups.com
          ```
        - Feedback URL:
          ```
          https://groups.google.com/g/montransit-beta
          ```

      </details>
    <!-- INTERNAL trak is enough for team testing
    - `Alpha` > `Manage track`
      - `Testers`:
        - 🔘 Email lists: ☑️`MonTransit Alpha` & ☑️`MonTransit Team`
    -->
    - `Internal testing`
      - `Testers`:
        - 🔘 Email lists: ☑️`MonTransit Team`
        <!-- - Click on 🔗`Copy link` to get the testing URL (available after 1st bundle is uploaded) -->
- `Protected with Play` > `Play Store protection` > `Manage Play app signing`
  - **IMPORTANT** ⚠️ > `Change signing key` 🔐 > Confirm:
    - `Use the same key as another app in this developer account` > select any app
    - ☑️ Confirm change key is set in `Protected with Play` > `App signing` (`.../keymanagement` in URL)
      - `App signing key certificate`
        - `MD5 certificate fingerprint`: `6C:73...F0:D9`
        - `SHA-1 certificate fingerprint`: `EE:6B...F6:39`
        - `SHA-256 certificate fingerprint`: `F8:EA...DA:7A`
      - `Upload key certificate`
        - `MD5 certificate fingerprint`: `51:ED...43:BE`
        - `SHA-1 certificate fingerprint`: `B7:86...75:52`
        - `SHA-256 certificate fingerprint`: `60:3D...B4:3B`
  <!-- - Make an App bundle with (and _Upload_ it.): 
    ```
      gh workflow run mt-release.yml --ref $(git rev-parse --abbrev-ref HEAD) -f allowNonDefault=true -f skipPublishRelease=true
      ```
  - `Release name` should auto-fill (like: `YY.MM.DDr0000`)
  - `Release notes` should come from `/app-android/src/main/play/release-notes/*/default.txt`
  - `NEXT` > `Save` -->
- Use workflow to publish release to `Internal`
```
gh workflow run mt-release.yml --ref $(git rev-parse --abbrev-ref HEAD) -f allowNonDefault=true
```
- `Test and release` > `Testing` > `Internal testing` > `Testers`
  - 🔗`Copy link` to get the testing URL (available after 1st bundle is uploaded)
-  ⬇️Install & 🧪test the app quickly
<!-- - `Publishing overview`
  - `Sent X changes for review`
-->
<!-- 
**WAIT** 🔄 until `Alpha` channel is published.

- `Test and release` > `Latest releases and bundles`
  - Select the `Alpha` track
  - Click on `Promote release` > `Closed testing` > `Beta (Private)`
  - Click on `Next` then `Save`
- `Publishing overview`
  - `Sent X changes for review`

**WAIT** 🔄 until `Beta (Private)` channel is published.

## Alpha/Beta (private) release
 - Update [wiki/BETA](https://github.com/mtransitapps/mtransit-for-android/wiki/BETA) to add the app
 - In `/config/store` directory, add:
   - `alpha`: empty file presence indicating to automation that this module is available in `Alpha` channel
   - `beta-private`: empty file presence indicating to automation that this module is available in `Beta (Private)` channel
-->

<!--
## App screenshots

Use `mt-record-screenshots.yml` workflow ([original](https://github.com/mtransitapps/commons/blob/master/shared-overwrite/.github/workflows/mt-record-screenshots.yml)):
```
gh workflow run mt-record-screenshots.yml --ref $(git rev-parse --abbrev-ref HEAD) -f buildFromSource=true
```
-->

<!-- _(using the **debug** builds might work as well)_ -->
<!-- Or can:
- Use [app-signing-release-keys](https://github.com/mtransitapps/commons/blob/master/shared/app-android/app-signing-release-keys.properties):
    - with manual values or with `MT_ENCRYPT_KEY` & [app-android/keys_setup.sh](https://github.com/mtransitapps/commons/blob/master/shared/app-android/keys_setup.sh)
    - then `./app_install_release.sh`
-->
<!--
- Using a physical device connected with USB or an emulator.
- Make sure [the latest Play Store version](https://play.google.com/store/apps/details?id=org.mtransit.android) of the main app is installed.
- Install the **release** build of the app from the Play Store (Alpha/Beta channel)
- Make screenshots for the default language (`en-US`):
```
./commons-android/pub/module-app-screenshot.sh en-US phone 1
./commons-android/pub/module-app-screenshot.sh en-US phone 2
./commons-android/pub/module-app-screenshot.sh en-US phone 3
```
- If the module supports french, make screenshots for the french language (`fr-FR`):
```
./commons-android/pub/module-app-screenshot.sh fr-FR phone 1
./commons-android/pub/module-app-screenshot.sh fr-FR phone 2
./commons-android/pub/module-app-screenshot.sh fr-FR phone 3
```
- Commit the app screenshots in `/app-android/src/main/play/listings/*/graphics/*-screenshots`
-->

<!-- >
## Beta (private) release (optional)
If app is not going directly to `Production`, you can release it to the `Beta (Private)` channel first:
- `Test and release` > `Latest releases and bundles`
  - Select the `Internal testing` track
  - Click on `Promote release` -> `Closed Testing` -> `Closed Testing - Beta (Private)`
  - Click on `Next` then `Save`
- `Publishing overview`
  - `Sent X changes for review`

**WAIT** 🔄 until `Beta (Private)` channel is published.
-->
## Production or Beta (Private) release
_(If the app is not going to `Production` directly, use the `Beta (Private)` channel)_
<!-- - Check if the Play Store listing looks good -->
Publish in `Production` or `Beta (Private)` on the Play Store:
- `Test and release` > `Latest releases and bundles`
  - Select the the latest release in `Internal` or `Beta (Private)` track
  <!-- - Select the `Beta (Private)` track -->
  - Click on `Promote release` -> `Production` or `Beta (Private)`
  - Click on `Next` then `Save`
- `Publishing overview`
  - `Sent X changes for review`

**WAIT** 🔄 until `Production` or `Beta (Private)` channel is published.

## Post Production or Beta (Private) release tasks
- Use `mt-store-channels.yml` to <!-- add an empty `/config/store/production` file to --> enable automatic app updates in `Production` or `Beta (Private)` channel
```
gh workflow run mt-store-channels.yml --ref $(git rev-parse --abbrev-ref HEAD) -f production=enable
```
```
gh workflow run mt-store-channels.yml --ref $(git rev-parse --abbrev-ref HEAD) -f beta-private=enable
```
- Update [data/modules.json](https://github.com/mtransitapps/mtransitapps.github.io/blob/master/data/modules.json) in [mtransitapps.github.io](https://github.com/mtransitapps/mtransitapps.github.io) to set `"store": "production"` or `"store": "beta-private"` for the agency module.
  <!--
  - add agency inside [modules.json](https://github.com/mtransitapps/mtransit-for-android/blob/master/app-android/src/main/res/raw/modules.json)
  - bump version [modules_values.xml [module_db_version]](https://github.com/mtransitapps/mtransit-for-android/blob/master/app-android/src/main/res/values/modules_values.xml)
  -->
- Update [wiki/Apps](https://github.com/mtransitapps/mtransit-for-android/wiki/Apps) or [wiki/BETA](https://github.com/mtransitapps/mtransit-for-android/wiki/BETA)
- Close the `Setup` issue for the agency module 🎉

## `Setup` issue template

- [xx-location-transit-agency-type-android/ISSUE_TEMPLATE/module-setup.yml](https://github.com/mtransitapps/xx-location-transit-agency-type-android/blob/master/.github/ISSUE_TEMPLATE/module-setup.yml)

```
- [ ] Created initial `Setup` PR with agency module configuration [ℹ️](https://github.com/mtransitapps/mtransit-for-android/wiki/HowToAddNewTransitAgencyModule#agency-config-setup)
- [ ] [Generated screenshots](../actions/workflows/mt-record-screenshots.yml) _during service hours_
- [ ] [Generated images](../actions/workflows/mt-image-gen.yml)
- [ ] [Created initial Store listing](https://play.google.com/console/developers/create-new-app) [ℹ️](https://github.com/mtransitapps/mtransit-for-android/wiki/HowToAddNewTransitAgencyModule#play-store-setup)
- [ ] Added agency module to [mtransitapps.github.io/data/modules.json](https://github.com/mtransitapps/mtransitapps.github.io/blob/master/data/modules.json)
- [ ] [Published to store `Internal` channel](https://play.google.com/console/)
- [ ] [Published to store `Production` or `Beta (Private)` channel](https://play.google.com/console/)
- [ ] [Enabled store `Production` or `Beta (Private)` channel](../actions/workflows/mt-store-channels.yml) for the repo.
- [ ] Updated agency module `"store"` to `"production"` or `"beta-private"` to [mtransitapps.github.io/data/modules.json](https://github.com/mtransitapps/mtransitapps.github.io/blob/master/data/modules.json)
- [ ] Updated [wiki/Apps](https://github.com/mtransitapps/mtransit-for-android/wiki/Apps) or [wiki/BETA](https://github.com/mtransitapps/mtransit-for-android/wiki/BETA)

[More info](https://github.com/mtransitapps/mtransit-for-android/wiki/HowToAddNewTransitAgencyModule)

```
<!--
- [ ] Updated [ISSUE_TEMPLATE/modules-list.md](https://github.com/mtransitapps/mtransit-for-android/blob/master/.github/ISSUE_TEMPLATE/modules-list.md)
- [ ] [Enabled store `Internal` channel](../actions/workflows/mt-store-channels.yml) for the repo
- [ ] [Generated release AAB](../actions/workflows/mt-release.yml)
- [ ] [Published to store `Alpha` channel](https://play.google.com/console/)
- [ ] [Enabled store `Alpha` channel](../actions/workflows/mt-store-channels.yml) for the repo
- [ ] [Published to store `Beta (private)` channel](https://play.google.com/console/)
- [ ] [Enabled store `Beta (private)` channel](../actions/workflows/mt-store-channels.yml) for the repo.
- [ ] Updated recommended [modules](https://github.com/mtransitapps/mtransit-for-android/blob/master/app-android/src/main/res/raw/modules.json)
- [ ] Updates [wiki/BETA](https://github.com/mtransitapps/mtransit-for-android/wiki/BETA)
-->

## Related
- [Agencies data sources](AgenciesDataSources)