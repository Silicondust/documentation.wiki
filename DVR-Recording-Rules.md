### Introduction:

There are two main types of recording rules - Series and DateTimeOnly.

A Series rule will record every unique episode that matches the given criteria and continue to do so until the rule is deleted. Only one Series rule can exist per series.

A DateTimeOnly rule will record a single episode at the exact specified date/time then automatically expire. Multiple DateTimeOnly rules can exist for the same series.

### URL:
 `https://my.hdhomerun.com/api/recording_rules`

### List recording rules:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners. |
| RecordingRuleID | uint64 | Optional. Return only the matching rule. |
| SeriesID | string | Optional. Return only the matching Series rule. |

Specifying the SeriesID will return the matching Series rule (if any). It will not return DateTimeOnly rules.

### Add recording rule:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners. |
| Cmd | string | "add" |
| SeriesID | string | SeriesID identifying the series to record. |
| RecentOnly | bool | Optional. Record only recent episodes (default 0). |
| ChannelOnly | string | Optional. Record only on this channel (virtual channel number). |
| DateTimeOnly | int64 | Optional. Record only if the start date and time exactly matches (UTC unixtime). |
| StartPadding | uint | Optional. Start recording early (seconds, default 30s, max 1h).
| EndPadding | uint | Optional. Continue recording past end (seconds, default 30s, max 3h).

### Delete recording rule:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners. |
| Cmd | string | "delete" |
| RecordingRuleID | uint64 | Optional. ID identifying the rule to delete. |
| SeriesID | string | Optional. SeriesID identifying the series being recorded. |

The RecordingRuleID or the SeriesID must be specified. Specifying the SeriesID will delete the matching Series rule (if any). It will not delete DateTimeOnly rules.