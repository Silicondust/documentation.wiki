### Introduction:

The up_next API returns series airing information grouped into 30-minute timeslots suitable for the Discover-Now UI view. Data is available looking forward up to 2 weeks (typical) and looking back up to 2 weeks.

### API URL:
 `https://api.hdhomerun.com/api/up_next`

### API Parameters:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| V=2 || Request API Version 2 (latest) |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners |
| Start | int64 | Optional. Unix timestamp of the first timeslot to return. Default = current time |
| Count | int | Optional. Number of 30 minute timeslots to return. Defualt = 8, Max = 48 |

### Result format:
    {
        "1759086000": [
            {
                "SeriesID": "C8204516EN701D",
                "Title": "Sherlock on Masterpiece",
                "ImageURL": "https://img.hdhomerun.com/titles/C8204516EN701D.jpg",
                "RecordingRule": 1,
                "Airings": [
                    {
                        "StartTime": 1759084200,
                        "EndTime": 1759089600,
                        "RecordingRule": 1
                    }
                ]
            },
            {
                "SeriesID": "C191277EN186U",
                "Title": "NFL Football",
                "ImageURL": "https://img.hdhomerun.com/titles/C191277EN186U.jpg",
                "Airings": [
                    {
                        "StartTime": 1759078800,
                        "EndTime": 1759089600
                    },
                    {
                        "StartTime": 1759078800,
                        "EndTime": 1759091100
                    }
                ]
            },
        ],
        "1759095000": [
            ...
        ]
    }

### Additional Details:

If a shows starts within 3 minutes of the end of a timeslot it will not be included in that timeslot.

### History:
20250928:
* Initial documentation.

Copyright © 2016-2025 Silicondust USA Inc. \<www.silicondust.com\>.