### Introduction:

A Series recording rule will record every unique episode that matches the given criteria within a TV series. The rule does not expire. Only one Series rule can exist per TV series.

A one-time recording rule (DateTimeOnly+ChannelOnly recording rule) will record a single airing of the specified TV series at the specified date/time and on the specified channel. The rule will automatically expire once the time has passed even if it did not result in a recording. Multiple unique one-time recording rules can exist for the same series.

### Recording Rule data:

The [Episodes API](Guide-API-Episodes) data is needed for for configuring Series recording rule options such as ChannelOnly and TeamOnly. If entering the recording rule editor from the [Episodes View](UI-Episodes-View) the episode data should have already been fetched.

The [Recording Rules API](Guide-API-Recording-Rules) data is needed to obtain the full details of any existing recording rule so the existing state can be populated in the editor.

### Channel Filter:

A recording rule can be restricted to match a specific channel, or restricted to match any of a specific list of channels.

If no ChannelOnly option is provided the rule will match any channel - this is the default behavior. Setting ChannelOnly to all channels currently known to air the series is not the same as the rule will not match if the series later airs on a new channel.

The list of channels available for the user to multi-select must be the complete list of channels from the [Episodes API](Guide-API-Episodes) **plus** any channels already set in the existing recording rule (if any). This is important to allow editing of a recording rule where the user's selected channel(s) are not currently airing the series.

### Sports Team Filter:

A recording rule can be restricted to match a specific sports team, or restricted to match any of a specific list of sports teams.

If no TeamOnly option is provided the rule will match any airing - this is the default behavior. Setting TeamOnly to all teams currently known to be playing in upcoming games is not the same as the rule will not match teams that are not playing in next 2 weeks.

The list of teams available for the user to multi-select must be the complete list of teams from the [Episodes API](Guide-API-Episodes) **plus** any teams already set in the existing recording rule (if any). This is important to allow editing of a recording rule where the user's selected team(s) are not playing in the next 2 weeks.

### History:
20250929:
* Initial documentation.

Copyright © 2016-2025 Silicondust USA Inc. \<www.silicondust.com\>.