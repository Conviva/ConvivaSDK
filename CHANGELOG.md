# Changelog

## 4.5.1 (12/28/2026)
* Introduces a new constant CIS_SDK_OPTION_AUTO_REPORT_ERRORS to turn off the default error reporting behavior of AVPlayer. Pass false with this constant in the createVideoAnalytics: API.

## 4.4.1 (09/17/2026)
* Introduces the Time Behind Live feature (BETA): reporting of live latency (BETA) as a playback metric and an is-at-live-edge flag (BETA) through the existing `reportPlaybackMetric` API. (CWS 2.9)

### Live Latency and Is At Live Edge (CWS 2.9)
* Protocol version raised from 2.8 to 2.9.
* Two new playback metric keys, reported through the existing `reportPlaybackMetric` API. They are independent: neither call requires, orders itself against, or gates the other.

Swift:
```swift
videoAnalytics.reportPlaybackMetric(CIS_SSDK_PLAYBACK_METRIC_LIVE_LATENCY, value: NSNumber(value: 8200))
videoAnalytics.reportPlaybackMetric(CIS_SSDK_PLAYBACK_METRIC_IS_AT_LIVE_EDGE, value: NSNumber(value: true))
```

Objective-C:
```objc
[videoAnalytics reportPlaybackMetric:CIS_SSDK_PLAYBACK_METRIC_LIVE_LATENCY value:@(8200)];
[videoAnalytics reportPlaybackMetric:CIS_SSDK_PLAYBACK_METRIC_IS_AT_LIVE_EDGE value:@(YES)];
```

#### CIS_SSDK_PLAYBACK_METRIC_LIVE_LATENCY - wire key "lat" in HB.
* A single positive integer: milliseconds behind the live edge, computed and pushed by the application as wall clock now minus the programDateTime of the fragment on screen.
* Accepts a positive integer only. Zero, negatives, boolean values (`@(YES)` / `true`), and fractional values (`@(12.5)` / `12.5`) are discarded with a log. Under the expected wall-clock-minus-programDateTime derivation zero latency is not achievable, so a zero indicates a broken derivation rather than a viewer at the edge.
* Carried on a `CwsDataSamplesEvent` inside `evs`. It never appears at heartbeat top level: a sample describes one measured instant, so restating it in a later heartbeat would assert a moment nobody measured. When heartbeats are lost the backend sees a gap rather than a stale value.
* Each accepted call emits exactly one sample. Values are not de-duplicated, because an unchanged value is evidence the viewer is still that far behind, and no value is stored between calls.
* Report it every 5 seconds whenever the number is valid, at the live edge or deep in the DVR window. It is not restricted to live-edge viewing; distinguishing the two is Is At Live Edge's job.
* Reporting stops by not calling. There is no "off" call, no sentinel and no flag.

#### CIS_SSDK_PLAYBACK_METRIC_IS_AT_LIVE_EDGE - wire key "ule"
* A single boolean (`@YES` / `@NO` in Objective-C, `true` / `false` in Swift): whether the viewer is tracking the live edge, by the application's definition, as opposed to having deliberately time-shifted (DVR, start-over, scrub-back). Only boolean values are accepted; anything else (including a numeric `1`/`0`) is discarded with a log rather than coerced.
* Stateful and carried in `new`/`old` on a `CwsStateChangeEvent`, and restated at heartbeat top level once known, so a lost transition event is recoverable.
* Emitted only on a change. Repeating the current value is a successful no-op.
* The default is Unknown, and Unknown is expressed by the absence of `"ule"` rather than by a sentinel. It is not a reportable value, so a session that never calls stays Unknown for its whole life. Report IS_AT_LIVE_EDGE once at the start of every live session and then on every transition.

#### Common to both
* Live content only. On a session known to be VOD the value is rejected and an error is logged once per session, per metric. While the stream type is still unresolved the value is accepted. Switching to VOD mid-session stops new reports and omits beacon `"ule"` until the session is live again (last-known is kept in memory).
* Discarded during a client-side ad break, since the player has left the live stream. Reported normally under server-side ad insertion, where the player never leaves it — so both split across a client-side break and are continuous across a server-side one. A client-side break does not clear the last known IS_AT_LIVE_EDGE flag. A new SSAI ad session copies last-known IS_AT_LIVE_EDGE. After content becomes VOD, live metrics are not mirrored.
* Reporting either key through `reportAdMetric` (the ad analytics object) is a documented no-op.

## 4.3.4 (07/07/2026)
* Internal improvements.

## 4.3.3 (07/07/2026)
* Internal improvements.

## 4.3.2 (06/02/2026)
* Modified AdType enum to CISAdType.

## 4.3.1 (03/30/2026)
* Updating SPM Package to use artifacts from Github release CDN.

## 4.3.0 (12/16/2025)
* Supports reporting the Ad session events such as, Attempt, End, etc., to DPI.

## 4.2.4 (11/05/2025)
* Handling multiple unbalanced ad start/end or user wait start/end calls gracefully.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.2.3 (05/23/2025)
* Removed deprecated api's.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.1.2 (03/31/2025)
* Internal improvements.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.1.1 (03/21/2025)
* Minor improvements.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.1.0 (02/28/2025)
* Minor improvements.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.52 (01/29/2025)
* Enhances collection by sending urgent heartbeats on following events:
    - First PLAYING state for Content Sessions
    - Application Background for Content/Ad Sessions(autocollected by Conviva)
    - FATAL Errors for Content/Ad Sessions

## 4.0.51 (09/13/2024)
* Minor improvements.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.49 (05/21/2024)
* Fixed an issue for average bitrate reporting on switching from one content to another.
* Fixes an inconsistent crash on subtitles/audio language change. 
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.47 (02/10/2024)
* Clearing the cached values of audio Language, subtitles/closed captions language at the end of session.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.45 (01/31/2024)
* Supports VisionOS 1.0.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.43 (01/11/2024)
* Privacy manifest file support is added.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.41 (10/09/2023)
* Supports iOS 17.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.40 (10/09/2023)
* Supports iOS 17.
* Supports Advertising identifier collection.

## 4.0.39 (06/02/2023)
* Changed pod position constant values to Pre-roll, Mid-roll & Post-roll.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.38 (06/02/2023)
* Changed pod position constant values to Pre-roll, Mid-roll & Post-roll.
* Supports Advertising identifier collection.

## 4.0.37 (04/04/2023)
* Introduces new keys CIS_SSDK_PLAYBACK_METRIC_AUDIO_LANGUAGE, CIS_SSDK_PLAYBACK_METRIC_SUBTITLES_LANGUAGE, CIS_SSDK_PLAYBACK_METRIC_CLOSED_CAPTIONS_LANGUAGE within reportPlaybackMetric() API for setting audio track changes, subtitle track changes and closed caption track changes respectively.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.36 (04/04/2023)
* Introduces new keys CIS_SSDK_PLAYBACK_METRIC_AUDIO_LANGUAGE, CIS_SSDK_PLAYBACK_METRIC_SUBTITLES_LANGUAGE, CIS_SSDK_PLAYBACK_METRIC_CLOSED_CAPTIONS_LANGUAGE within reportPlaybackMetric() API for setting audio track changes, subtitle track changes and closed caption track changes respectively.
* Supports Advertising identifier collection.

## 4.0.35 (01/02/2023)
* Fixed an issue where connection type is not reported properly for mobile netwoek.
* Changes to support latest video events schema(1-0-4) for App Analytics. Use 0.2.6 version of app analytics library for compatability. For non AppAnalytics customers, there is not impact.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.34 (01/02/2023)
* Fixed an issue where connection type is not reported properly for mobile netwoek.
* Changes to support latest video events schema(1-0-4) for App Analytics. Use 0.2.6 version of app analytics library for compatability. For non AppAnalytics customers, there is not impact.
* Supports Advertising identifier collection.

## 4.0.33 (11/18/2022)
* Fixed an issue for metrics collection when setPlayer is called before having a valid playerItem on AVPlayer.
* Fixed an issue for bitrate reporting on switching from one content to another using AVQueuePlayer.
* Support to collect playback events from AppAnalytics SDK provided by conviva. For non AppAnalytics customers, there is not impact.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.32 (11/18/2022)
* Fixed an issue for metrics collection when setPlayer is called before having a valid playerItem on AVPlayer.
* Fixed an issue for bitrate reporting on switching from one content to another using AVQueuePlayer.
* Support to collect playback events from AppAnalytics SDK provided by conviva. For non AppAnalytics customers, there is not impact.
* Supports Advertising identifier collection.

## 4.0.31 (09/21/2022)
* Supports iOS 16.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.30 (09/21/2022)
* Supports iOS 16.
* Supports Advertising identifier collection.

## 4.0.29 (07/29/2022)
* Supports auto detection of AirPlay start & end events.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.28 (07/29/2022)
* Supports auto detection of AirPlay start & end events.
* Supports Advertising identifier collection.

## 4.0.27 (03/15/2022)
* Internal Improvements
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.26 (03/15/2022)
* Internal Improvements
* Supports Advertising identifier collection.

## 4.0.25 (02/14/2022)
* Internal Improvements
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.24 (02/14/2022)
* Internal Improvements
* Supports Advertising identifier collection.

## 4.0.23 (08/12/2021)
* Marked Legacy integration (2.x) API’s as deprecated.
* Removed support of Legacy integration (3.x) API’s.
* Supports iOS 15.1
* Does not collect Advertising Identifier to comply with Apple guide lines.


## 4.0.22 (08/12/2021)
* Marked Legacy integration (2.x) API’s as deprecated.
* Removed support of Legacy integration (3.x) API’s.
* Supports iOS 15.1
* Supports Advertising identifier collection.

## 4.0.20 (27/10/2021)
* Fixed an inconsistent crash in network layer.
* Supports Advertising identifier collection.

## 4.0.19 (30/09/2021)
* Support iOS 15.x.
* Auto collect App version.
* Marked Legacy integration API’s as deprecated.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.18 (30/09/2021)
* Support iOS 15.x.
* Auto collect App version.
* Marked Legacy integration API’s as deprecated.
* Supports Advertising identifier collection.

## 4.0.17 (02/07/2021)
* Supports iOS 14.5
* Supports Mac Catalyst
* Supports detailed error logging
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.16 (02/07/2021)
* Supports iOS 14.5
* Supports Mac Catalyst
* Supports detailed error logging
* Supports Advertising identifier collection.

## 4.0.15 (23/06/2021)

## 4.0.14 (23/06/2021)

## 4.0.13 (26/04/2021)
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.12 (26/04/2021)
* Supports Advertising identifier collection.

## 4.0.11 (01/03/2021)
* Supports iOS 14.4
* Added XCFramework Support.
* Added Swift Package Manager Support.
* Does not collect Advertising Identifier to comply with Apple guide lines.

## 4.0.10 (01/03/2021)
*  Supports iOS 14.4
* Added XCFramework Support.
* Added Swift Package Manager Support.
* Supports Advertising identifier collection.

## 4.0.9 (15/01/2021)
* Fixes an inconsistent crash on network switch(Wifi to Cellular and viceversa)
* Reports sdk version as 4.0.9L if legacy api used. If simplified api is used, it is reported as 4.0.9
* Does not collect Advertising Identifier to comply with Apple guide lines

## 4.0.8 (15/01/2021)
* Fixes an inconsistent crash on network switch(Wifi to Cellular and viceversa)
* Reports sdk version as 4.0.8L if legacy api used. If simplified api is used, it is reported as 4.0.8
* Supports Advertising identifier collection

## 4.0.7 (10/07/2020)
* Supports iOS 14 
* Support for auto collection of screen resolution
* Support for collection of dropped frame count
* Using Network.framework to detect connection type for iOS/tvOS 12 and above
* Using latest api "serviceCurrentRadioAccessTechnology" from CoreTelephony framework to detect cellular connection type for iOS 13 and above
* Does not collect Advertising Identifier to comply with Apple guide lines

## 4.0.6 (10/07/2020)
* Supports iOS 14 
* Support for auto collection of screen resolution
* Support for collection of dropped frame count
* Using Network.framework to detect connection type for iOS/tvOS 12 and above
* Using latest api "serviceCurrentRadioAccessTechnology" from CoreTelephony framework to detect cellular connection type for iOS 13 and above
* Using "AppTrackingTransparency" to collect Advertising Identifier from iOS/tvOS 14 and above
* Supports Advertising identifier collection

## 4.0.5 (07/15/2020)
* Fixes attachplayer issue when detachplayer and attachplayer methods are called back to back for legacy integration
* Does not collect Advertising Identifier to comply with Apple guide lines

## 4.0.4 (07/15/2020)
* Fixes attachplayer issue when detachplayer and attachplayer methods are called back to back for legacy integration
* Supports Advertising identifier collection


## 4.0.3 (06/25/2020)
* Support for auto detection of connection type (Ethernet) in tvOS.
* Uses 2.143.xx series versioning for older integrations that uses Core SDK version 4.x.x+.
* Bug Fixes.

## 4.0.2 (06/25/2020)
* Support for auto detection of connection type (Ethernet) in tvOS.
* Uses 2.143.xx series versioning for older integrations that uses Core SDK version 4.x.x+.
* Bug Fixes.

## 4.0.1 (05/29/2020)
* Simplified SDK with simple and fewer api's and less integration steps. Does not collect AD Identifier to comply with Apple guide lines.

## 4.0.0 (05/29/2020)
* Simplified SDK with simple and fewer api's and less integration steps. 

## 2.142.6 (04/22/2020)
* Fixes an issue where same version is reported in heart beat for both Advertising Identifier enabled and disabled frameworks.

## 2.142.5 (12/13/2019)
* Supports Data collection and Data compliance as per GDPR and CCPA. Does not collect AD Identifier to comply with Apple guide lines.
* Introduces new API setUserPreferenceForDataCollection() for setting user preferences to opt-out of user data collection.
* Introduces new API setUserPreferenceForDataDeletion() for setting user preferences to delete previously collected user data.

## 2.141.4 (08/17/2019)
* Supports iOS 12.3.
* Introduces a new API for customers to set CDN Edge Server IP Address.

## 2.141.3 (06/28/2019)
* Fixes an issue which was preventing proper session closing.
* There are metadata values which need to be updated before first video frame appears (Viewer ID, Stream Type, Player Name, Content Length, Custom Tags).
* If any/all of these metadata values are not reported at the time of session creation, we log a warning for the same metadata value(s) from this release.

## 2.141.2 (11/29/2018)
* Supports iOS/tvOS 12
* Fixes an issue where video monitoring session was not seen on Experience Insights when gatewayURL was not provided.

## 2.141.1 (07/11/2018)
* Fixes issue of logBuffer access by multiple threads
* Fixes x-code warnings

## 2.141.0 (05/31/2018)
* Supports Cocoapods deployment method
* Enhances tag handling: ignores non-string tag value and sets tag value to "null" if application provides empty string
* Deprecates updateContentMetadata API from CISPlayerStateManagerProtocol and moves it to CISClientProtocol
