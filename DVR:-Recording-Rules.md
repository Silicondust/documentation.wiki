### URL:
 `https://my.hdhomerun.com/api/recording_rules`

### List recording rules:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners. |
| RecordingRuleID | uint64 | Optional filter. |
| SeriesID | string | Optional filter. |

Specifying the SeriesID will match the one normal rule for the given SeriesID (if one exists). It will not match rules specifying an exact time to record (DateTimeOnly specified).

### Add recording rule:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners. |
| Cmd | string | "add" |
| SeriesID | string | SeriesID identifying the series to record. |
| ChannelOnly | string | Optional. Record only on this channel (virtual channel number). |
| DateTimeOnly | int64 | Optional. Record only if the start date and time exactly matches (UTC unixtime). |
| StartPadding | uint | Optional. Start recording early (seconds, default 30s, max 1h).
| EndPadding | uint | Optional. Continue recording past end (seconds, default 30s, max 3h).
