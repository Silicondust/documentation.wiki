### Introduction:

Any time a recording rule is added, deleted, or modified the client is required to send a message to every local device with a StorageURL to tell it to recompute upcoming record tasks.

### API URL:
POST `<StorageURL>/recording_events.post?sync`

Example: `http://10.20.20.162:4999/recording_events.post?sync`

### API Parameters:
| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| sync | n/a | No value. |

Returns: "null".

Copyright © 2016-2025 Silicondust USA Inc. \<www.silicondust.com\>.