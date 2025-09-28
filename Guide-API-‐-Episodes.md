### Introduction:

### API URL:
 `https://api.hdhomerun.com/api/episodes`

### API Parameters:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| V=2 || Request API Version 2 (latest) |
| DeviceAuth | string | Concatenation of the DeviceAuth strings from all HDHomeRun tuners |
| SeriesID | string | SeriesID identifying the series or movie |

### Result format:
    {
        "Series": {
            "SeriesID": "C3563232ENQ6DF",
            "Title": "In the Kitchen With David",
            "Synopsis": "Innovative appliances, kitchenware and cookbooks; food, fun and everything a home cook needs to create meals and memories.",
            "Category": "shop",
            "ImageURL": "https://img.hdhomerun.com/titles/C3563232ENQ6DF.jpg",
            "BannerURL": "https://img.hdhomerun.com/banners/C3563232ENQ6DF.jpg",
            "EpisodeImageURLTemplate": "https://img.hdhomerun.com/episodes/{ProgramID}.jpg"
        },
        "RecordingRules": [],
        "Channels": {
            "51.8": {
                "ChannelName": "KPPXDT8",
                "ChannelImageURL": "https://img.hdhomerun.com/channels/US124730.png"
            }
        },
        "Episodes": [
            {
                "ProgramID": "SH011588160000",
                "EpisodeImageURL": "https://img.hdhomerun.com/episodes/SH011588160000.jpg",
                "OriginalAirdate": 1243123200,
                "Airings": [
                    {
                        "StartTime": 1759680000,
                        "EndTime": 1759694400,
                        "Channels": [
                            "51.8"
                        ]
                    },
                    {
                        "StartTime": 1760284800,
                        "EndTime": 1760299200,
                        "Channels": [
                            "51.8"
                        ]
                    }
                ]
            }
        ]
    }

### Additional Details:

ProgramID is not unique for each episode - separate episodes may have the same ProgramID when First is set. This is most commonly seen with news programming and sporting events.

Use EpisodeImageURLTemplate to compute the EpisodeURL for recordings. Replace {ProgramID} with the ProgramID from the recording.

### History:
20250928:
* Document API.

Copyright © 2016-2025 Silicondust USA Inc. \<www.silicondust.com\>.