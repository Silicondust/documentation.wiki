### Episodes View:

When the user goes into a series the UI displays episode information - both recorded episodes and future airings.

When entering the episodes view pull the following:
1. Invoke the episodes API specifying the SeriesID - [Guide API - Episodes](Guide-API-‐-Episodes).
2. Request the list of recorded episodes for the SeriesID from every local device that publishes a StorageURL. Append ?SeriesID=<series id> to the URL specified by StorageURL.

Combining the data into one list:
1. Append together all recorded_files.json data from all record engines into one big list.
> * Do not de-dupe – every entry from every record engine is a unique recording that will be displayed as a separate episode row to the user.
2. Merge in the episodes API data into the list:
> * If First=true in the episodes API data then match by ProgramID + StartTime, otherwise match by ProgramID (only).
> * Apply the episodes API data to every list entry where the above noted key field matches. There can be more than one matching list entry that episodes API data needs to be applied to. If there are no matching recordings insert the episode API entry as a new entry in the list.

### Episode view record dot:
Display a dot if selected_entry.RecordingRule=true. The color of the dot is determined as follows:
* If selected_entry.RecordingRuleExt=RecordDuplicate:
> * The dot is red [done].
* If selected_entry.RecordingRuleExt=RecordIfNotRecorded:
> * If the selected entry does not match an existing recording the dot is red [done].
> * If the selected entry matches an existing recording AND the recording is still in progress the dot is red [done].
* Otherwise the dot is gray.

There is no dot if ManagedDVR=false as RecordingRule will be false

### Right menu Auto Record dot:
Display a dot if a Series recording rule is present in the episodes API data (A Series recording rule is a rule without DateTimeOnly set). The color of the dot is determined as follows:
* If selected_entry.RecordingRuleExt=RecordDuplicate:
> * If there is an exact match Date+Time+Channel recording rule present the dot is gray [done].
> * If there is no exact match Date+Time+Channel recording rule present the dot is red [done].
* If selected_entry.RecordingRuleExt=RecordIfNotRecorded:
> * If the selected entry does not match an existing recording the dot is red [done].
> * If the selected entry matches an existing recording AND the recording is still in progress the dot is red [done].
* Otherwise the dot is gray.

There is no Auto record menu item if ManagedDVR=false

### Right menu Date+Time+Channel dot:
Display a dot if there is an exact match Date+Time+Channel recording rule present in the episodes API data. The dot is always red.