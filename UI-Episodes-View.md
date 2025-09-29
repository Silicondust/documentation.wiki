### Introduction:

When the user selects a series the UI displays episode information - both recorded episodes and future airings.

### Episodes View data:

When entering the episodes view pull the following:
1. Invoke the episodes API specifying the SeriesID - [Guide API - Episodes](Guide-API-Episodes).
2. Request the list of recorded episodes for the SeriesID from every local device that publishes a StorageURL. Append ?SeriesID=<series id> to the URL specified by StorageURL.

Combining the data into one list:
1. Append together all recorded_files.json data from all record engines into one big list.
> * Do not de-dupe – every entry from every record engine is a unique recording that will be displayed as a separate episode row to the user.
2. Merge in the episodes API data into the list:
> * If First=true in the episodes API data then match by ProgramID + StartTime, otherwise match by ProgramID (only).
> * Apply the episodes API data to every list entry where the above specified key field matches. There can be more than one matching list entry that episodes API data needs to be applied to. If there are no matching recordings insert the episode API entry as a new entry in the list.

### Suggested Episode:
* Suggest the most recent recording if the most recent recording isn’t fully watched (see Resume Playback for the equation).
* Otherwise it is the next airing (if any).
* Otherwise it is the most recent recording (if any).
* Otherwise there is no suggested episode (there are no recordings and no airings).

### Resume Playback:
Watched = ResumePosition >= EndTime - RecordStartTime - 180s

If watched start playback from the beginning rather than resume.

RecordStartTime is used as the ResumePosition includes any start padding. EndTime is used so as to ignore any end padding.

### Original Airdate:
* If First=true (episodes API) OR FirstAiring=true (StorageURL) use the StartTime converted from UTC to local time.
* Otherwise if OriginalAirdate is present use the OriginalAirdate **without** conversion to local time.
* Otherwise use StartTime converted from UTC to local time.

### Episode view record dot:
Display a dot if selected_entry.RecordingRule=true. The color of the dot is determined as follows:
* If selected_entry.RecordingRuleExt=RecordDuplicate the dot is red.
* If selected_entry.RecordingRuleExt=RecordIfNotRecorded:
> * If the selected entry does not match an existing recording the dot is red.
> * If the selected entry matches an existing recording AND the recording is still in progress the dot is red.
* Otherwise the dot is gray.

### Right menu Auto Record dot:
Display a dot if a Series recording rule is present in the episodes API data (A Series recording rule is a rule without DateTimeOnly set). The color of the dot is determined as follows:
* If selected_entry.RecordingRuleExt=RecordDuplicate:
> * If there is an exact match Date+Time+Channel recording rule present the dot is gray.
> * If there is no exact match Date+Time+Channel recording rule present the dot is red.
* If selected_entry.RecordingRuleExt=RecordIfNotRecorded:
> * If the selected entry does not match an existing recording the dot is red.
> * If the selected entry matches an existing recording AND the recording is still in progress the dot is red.
* Otherwise the dot is gray.

### Right menu Date+Time+Channel dot:
Display a dot if there is an exact match Date+Time+Channel recording rule present in the episodes API data.
The dot is always red.

### History:
20250928:
* Initial documentation.

Copyright © 2016-2025 Silicondust USA Inc. \<www.silicondust.com\>.