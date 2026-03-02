## The current Options-Twitch tab: app v2.0.1.6

_Some of these options rely on "Options-Streamer Bot", such as those saving data in the database._

<img width="632" height="773" alt="image" src="https://github.com/user-attachments/assets/973a58d0-3398-4f46-9ab1-4b48b0dbdd09" />

### Twitch - Format Bot messages
When the chat bot sends a message, the "/me" option makes it italic.

### Twitch - Follow Options
- The "Options-Streamer Bot" datamanage option must be enabled to save follower data, or this setting has no effect (and can slow the app some, performing additionally operations but aren't saved).
The options in this section will cause the bot to add all followers when the EventSub bot connects to Twitch. During the process, the current follower list in the app compares the existing Twitch follower list and synchronizes the changes. The app saves the changes to the "Data-User Data-Old Follows" tab, to document the changes, including a follower with a username change. _The userId won't change, so it's possible to locate the current username in the Users data._

The option "Enable to not save follower changes" will stop saving follower updates to the "Old Follows" table. You can at any time, manually delete any records from the "Old Follows" table.

Although no longer as common, it's possible to limit the "New Follower" notice messages to chat, and abbreviate the output for more clarity. It's possible if there's a significant raid with lots of users who decide to follow in a very short timeframe.

It's also possible to specify the app to refresh the follower list every user-selected hours, to account for follower updates while the bot is activated and other follower updates aren't invoked. This would be generally unnecessary if you start & stop the "EventSub Bot Notification" bot for each stream with the "Enable adding all followers" option enabled.

### Twitch - Manage Ad Notifications
Provides chat messages to indicate upcoming ads. Be sure to enable or disable the "Data-System Event" tab messages "AdSoon", "AdStart", and "AdEnd" to choose which message(s) are provided to chat. You can also specify the number of seconds, in positive whole numbers (integer), for the "AdSoon" message to appear before the ads start. Additionally, select the "Ad messages use total time" to only use a "total time" time output for the ad messages, different than the other time format settings. The "total time" specifies, for example, '1 minute, 30 seconds'; while the overall time format option could be, for example, "0.02 hours or 1 minute, 30 seconds". This "total time" setting overrides the 'Streamer Bot' time format option.

### Twitch - Shout Out Viewers
Use these options to specify when the bot should shoutout any users as they appear in chat. The shoutouts include for incoming raid streamers, and using Twitch's "ShoutOut" api to popup a message within the channel chat window. The last option enables a random clip to play through the Media Overlay Server, with the proper setup. The random clip may be subject to Twitch's "mature channel" message overlaying the clip and would require clicking the "accept" to enable the clip to play.

### Twitch - Stream Clips
These settings permit the bot to post any new clips to chat. This is useful for channels that restrict users posting links to chat, the bot does it for the user! Also, can post the clip link(s) to a Discord channel with a proper webhook URL, in "Data-Webhooks" tab, the 'Kind' is specified as "Clips".

### Twitch - MultiLive Options
This option allows opening a browser window each time another channel is detected to be online. Browser windows are not reused, so they clutter the desktop quickly.