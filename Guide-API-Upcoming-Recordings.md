### Introduction:

The upcoming_recordings API returns the upcoming list of airings that match recording rules.

A maximum of 100 results are returned.

### API URL:
GET `https://api.hdhomerun.com/api/upcoming_recordings`

### API Parameters:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners |

### Result format:
	[
		{
			"RecordingRuleID": "12345",
			"SeriesID": "C8204516EN701D",
			"ProgramID": "EP025271250002",
			"Title": "Sherlock on Masterpiece",
			"EpisodeNumber": "S03E03",
			"EpisodeTitle": "His Last Vow",
			"Synopsis": "Sherlock investigates Charles Augustus Magnussen, a master blackmailer who knows the weaknesses of every prominent figure in the Western world; in his pursuit of clues, Sherlock makes a discovery about Mary that threatens her future with John.",
			"ImageURL": "https://img.hdhomerun.com/titles/C8204516EN701D.jpg",
			"StartTime": 1759095000,
			"EndTime": 1759100400,
			"RecordStartTime": 1759094970,
			"RecordEndTime": 1759100430,
			"ChannelNumber": "8.1",
			"ChannelName": "KAETDT",
			"ChannelImageURL": "https://img.hdhomerun.com/channels/US25102.png",
			"RecordingRuleExt": "RecordIfNotRecorded"
		},
		{
			...
		}
	]

### Additional Details:

RecordingRuleExt is one of RecordDuplicate, RecordIfNotRecorded, DeletedDontRerecord.

### History:
20250928:
* Initial documentation.

Copyright © 2016-2025 Silicondust USA Inc. \<www.silicondust.com\>.