The RSVP module provides an absurdly simple interface for people to provide a by-name RSVP for anyone in their family, 
for any Meeting in TouchPoint. We're obviously biased, but we think this is the easiest method of collecting RSVPs,
especially if you expect multiple family members or kids.

## Usage

To use this feature, you'll need to enable the RSVP feature in Settings > TouchPoint WP > Basic Settings.

To create the RSVP button:

1. Create the Meeting in TouchPoint and get the MeetingId
2. Add the following shortcode where you want the button to appear:
   ```html
   [TP-RSVP meetingId="4021"]RSVP for January[/TP-RSVP]
   ```
   In this example, 4021 is the MeetingId.  Replace that with the MeetingId you created above.

There is not currently any connection between this module and The Events Calendar, but if that would be useful to you,
let us know.