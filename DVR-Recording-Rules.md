### Introduction:

A Series rule will record every unique episode that matches the given criteria within a TV series. The rule does not expire. Only one Series rule can exist per TV series.

A Movie rule will record the first showing of the movie that matches the given criteria. The rule will automatically expire after the movie has been recorded. Only one Movie rule can exist per movie.

A DateTimeOnly rule will record a single airing of the specified TV series or movie at the specified date and time. The rule will automatically expire once the time has passed, even if it did not result in a recording. Multiple DateTimeOnly rules can exist for the same series.

### API URL:
 `https://my.hdhomerun.com/api/recording_rules`

### List recording rules:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners. |
| RecordingRuleID | string | Optional. Return only the matching rule. |
| SeriesID | string | Optional. Return only the matching Series or Movie rule. |

Specifying the SeriesID will return the matching Series or Movie rule (if any). It will not return DateTimeOnly rules.

Returns: Details of one or all recording rules, or "null" if no matching rules exist.

### Add a recording rule:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners. |
| Cmd | string | "add" |
| SeriesID | string | SeriesID identifying the series or movie to record. |
| RecentOnly | bool | Optional. Record only recent episodes (default 0). |
| ChannelOnly | string | Optional. Record only on this channel (virtual channel number). |
| AfterOriginalAirdateOnly | int64 | Optional. Record only if the original airdate is the same or after (UTC unixtime). |
| DateTimeOnly | int64 | Optional. Record only if the start date and time exactly matches (UTC unixtime). |
| StartPadding | uint | Optional. Start recording early (seconds, default 30s, max 1h).
| EndPadding | uint | Optional. Continue recording past end (seconds, default 30s, max 3h).

A DateTimeOnly rule is created when DateTimeOnly is specified, otherwise a Series or Movie rule is created.

If a Series or Movie rule for the given SeriesID already exists the request is ignored.

Returns: Details of the recording rule that was created, details of the recording rule that already existed, or "null" on failure.

### Modify a recording rule:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners. |
| Cmd | string | "change" |
| RecordingRuleID | string | Optional. ID identifying the rule to modify. |
| SeriesID | string | Optional. SeriesID identifying the series or movie to delete. |
| RecentOnly | bool | Optional. Record only recent episodes (default 0). |
| ChannelOnly | string | Optional. Record only on this channel (virtual channel number or "null" to remove channel restriction). |
| AfterOriginalAirdateOnly | int64 | Optional. Record only if the original airdate is the same or after (UTC unixtime). |
| StartPadding | uint | Optional. Start recording early (seconds, default 30s, max 1h).
| EndPadding | uint | Optional. Continue recording past end (seconds, default 30s, max 3h).

The RecordingRuleID or the SeriesID must be specified. Specifying the SeriesID will modify the matching Series or Movie rule (if any). To modify a DateTimeOnly rule the RecordingRuleID must be specified.

It is not possible to convert between a Series, Movie, or DateTimeOnly rule or to modify the DateTimeOnly property.

Returns: Details of the recording rule after modification, or "null" on failure.

### Change the priority of a recording rule:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners. |
| Cmd | string | "change" |
| RecordingRuleID | string | ID identifying the rule to modify. |
| AfterRecordingRuleID | string | The new priority of the rule by specifying which rule it should be directly after, or 0 to make the highest priority. |

Returns: Details of the recording rule after modification, or "null" on failure.

### Delete a recording rule:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners. |
| Cmd | string | "delete" |
| RecordingRuleID | string | Optional. ID identifying the rule to delete. |
| SeriesID | string | Optional. SeriesID identifying the series or movie to delete. |

The RecordingRuleID or the SeriesID must be specified. Specifying the SeriesID will delete the matching Series or Movie rule (if any). The RecordingRuleID must be specified to delete DateTimeOnly rules.

Returns: "null".

### Result format:
    [
        {
            "RecordingRuleID": "403922",
            "SeriesID": "11579711",
            "Title": "Skyfall",
            "Synopsis": "With MI6 under attack, James Bond comes to M's rescue when her daunting past comes back to haunt her, forcing him to seek revenge and take down whoever gets in his way in an effort to find the dangerous assassin before its too late. (3.5/4.0)",
            "ImageURL": "http://my.hdhomerun.com/fyimediaservices/v_3_3_6_1/Program.svc/96/1579711/Primary",
            "ChannelOnly": "2.1",
            "AfterOriginalAirdateOnly": 1351209600,
            "DateTimeOnly": 1455212160,
            "Priority": 1,
            "StartPadding": 30,
            "EndPadding": 30
        },
        {
            ...
        }
    ]

### Additional Details:
Specifying AfterOriginalAirdateOnly will restrict recordings to first-airings and shows with an original airdate greater than or equal to the given date. A first-airing will match regardless of the original airdate - this ensures shows without per-episode information are recorded. Repeats without a known original airdate are not recorded.

Movie rules and DateTimeOnly rules do not currently expire. The expire functionality requires an update to the recording engine due for release in February 2016.

### History:
20160218: The OriginalAirdate associated with the series is no longer reported in the recording rule results.