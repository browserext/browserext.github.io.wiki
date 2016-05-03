# Scribing & taking minutes

We don't always have meetings, but when we do, we need to publish minutes of what was discussed.

Here's how to do so easily with help from a few w3c tools:

* connect to the #browserext channel at irc.w3.org
* set up the irc bot
 * invite RRSAgent to the channel `/invite RRSAgent #browserext`
 * Announce what the meeting is about: `Meeting: Browser Extension CG teleconf`
 * Announce who is going to scribe `Scribenick: <nick>`
 * Announce who is charing the meeting `Chair: <name>`
 * Point to the agenda `Agenda: <URI>`
* the scribe can scribe...
  * `<someone's nick>: what they said`
  * `ACTION: Frank to order lunch`
  * `RESOLUTION: what we decided`
* Wrap it up and generate the minutes
  * `Present: someone, someone_else, even_more_people`
  * `RRSAgent, make log public`
  * `RRSAgent, draft minutes`
  * `RRSAgent, bye`
  * Make gitup issues for every resolution in the log (because of the [decision policy](https://browserext.github.io/charter/#decision-policy))
  * Optional: cleanup / manually do a better job of formatting the minutes than RRSAgent did
  * Commit the minutes to https://github.com/browserext/browserext.github.io/ under minutes/YYYY-MM-DD.html
  * Send a link (https://browserext.github.io/minutes/YYYY-MM-DD.html) to the minutes to public-browserext@w3.org with "Minutes for the YYYY-MM-DD Browserext meeting" as the title

[More info on RRSAgent](https://www.w3.org/2002/03/RRSAgent)

[Even more info on RRSAgent](https://dev.w3.org/2002/scribe/scribedoc.htm)