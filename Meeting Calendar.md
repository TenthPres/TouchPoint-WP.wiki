Post a public listing of upcoming events on your website, based on Meetings in TouchPoint, with a calendar.

If you're new to TouchPoint-WP, start with [Getting Started](Getting-Started).

## Setup

To enable, go to Settings > TouchPoint-WP > Basic Settings and select "Enable Meeting Calendar".

A new settings tab will appear, "Meeting Calendars".  Here you can specify what to call these meetings ("Events" is
typical) and the slug that prefixes their page addresses, such as `/events/`.  The rest of this page uses "Events" for
these meetings.

## Which Meetings Are Imported

Meetings come from two places:

- **Events:** to show an involvement as an event, go to the involvement's page in TouchPoint > Registration >
  Mobile/Sites and check "Show in Sites".  Photos from this page are also imported.  An involvement with "Show in Sites"
  checked that isn't in the Divisions of any [Involvement Post Type](Involvements) is imported as an event, with its
  meetings.
- **Involvement Post Types:** with the Meeting Calendar enabled, each Involvement Post Type has an option, "Import All
  Meetings to Calendar".  When it's checked, every meeting of that post type's involvements is imported, under the
  involvement's page.  Even without it, involvements that have "Show in Sites" checked will have their meetings imported.

Meetings are updated overnight, along with the involvements.

Three settings on the Meeting Calendars tab control how far ahead and how far back your site goes:

| Setting | Default | What it does |
|---|---|---|
| Days of Future | 365 | Meetings further ahead than this aren't imported yet. |
| Archive After Days | 7 | Once a meeting is this many days in the past, it's **archived**: its page stops updating (see [History](#history)). |
| Days of History | 1825 | Once a meeting is this many days in the past, its page is removed. Use either very little history (under a month) or a lot (at least 15 months). The default, 1850 days, is about 5 years. |

## How Meetings Become Pages

- **One meeting:** the involvement's page *is* the event page.  You won't see a separate page for the meeting.
- **Several meetings:** each meeting gets its own page underneath the involvement's page.  Page addresses use dates, for
  example `/events/theology-night/2026-01/`.

Meeting grouping, below, add levels in between, so that related meetings are shown together.

The Events page (such as `/events/`) shows a calendar.  The calendar lists individual meetings, not groups of
meetings.

## Meeting Grouping

Meeting grouping is set on the Meeting Calendars tab, under **Meeting Grouping**.  It applies to Events and to every
Involvement Post Type that imports meetings.

If you're just getting started, the defaults are a good place to begin:

- On a new site, back-to-back meetings of the same involvement are grouped into Clusters, and nothing else is grouped.
- On a site that used TouchPoint-WP before meeting grouping existed, meetings are grouped exactly as they were (see
  [Previous behavior](#previous-behavior)).

Grouping is set by **Involvement Type**.  This is the Involvement Type in TouchPoint, on the involvement's Settings tab.
It is distinct from the Involvement *Post* Type in TouchPoint-WP.  Add a row for each Involvement Type that needs its 
own settings. Every other Involvement Type, and involvements without one, use the row "All other Involvement Types".

Each row has three options, which can be combined.

### Clusters

Meetings of the same involvement are grouped into a **Cluster**:

- **Back-to-back meetings:** meetings no more than 2 hours apart, with no other meeting between them, form a Cluster.
  For example, a memorial service and its reception.  Meetings on different days are never grouped this way.
- **A child involvement's meetings, within an Edition:** all of them form one Cluster, even if they're on different
  days.  For example, two performances of the same concert.

### Editions

Each occurrence of an event that happens again and again in the same involvement becomes an **Edition**, such as this
year's conference and last year's.

You don't need to set up Editions.  A new Edition starts whenever there are more than 25 days between the end of one
meeting and the start of the next.  Edition pages use the year and month of their first meeting, for example
`/events/global-outreach-conference/2026-03/`.

If one of the involvement's own meetings covers a whole Edition, such as a week-long conference meeting, it's the
Edition's **spanning meeting**.  The Edition uses its name (if it has one in TouchPoint), and it isn't listed separately
within the Edition, though it still appears on the calendar.

When two or more Editions have the same title, each one's title shows its year, for example "Christmas 2027"
and "Christmas 2026".

### Include Child Involvements

Meetings of child and grandchild involvements are shown within this involvement, instead of within their own
involvements.  For example, a conference or VBS that has several involvements for different tracks or activities.

Only child involvements that have "Show in Sites" checked are included.  They don't get their own listing on your site,
but the Register and RSVP buttons on their meetings still use the child involvement.  So if the Saturday lunch has its
own registration, the button on the lunch meeting opens that registration.

When a child involvement is included, its parent's settings apply to its meetings, not the settings for its own
Involvement Type.  If an involvement's parent and grandparent both include child involvements, the grandparent's settings
apply.

Without this option, child involvements are listed on their own, as usual.

### Child Involvements No Longer Shown

When "Show in Sites" is turned off for an included child involvement, its meetings are normally removed from your site.
Check **Keep archived meetings of child involvements that are no longer shown** to keep its archived meetings, so past
Editions stay complete.  Its upcoming meetings are still removed.

If your workflow allows for it, we recommend keeping "Show in Sites" checked permanently once involvement information 
is copied to WordPress. 

### Simpler Levels

To keep things tidy, a level that would contain only one item is skipped.  An Edition with only one meeting is just that
meeting's page, and an Edition that is only one Cluster is just that Cluster's page.

### Choosing Settings

You'll probably want a dedicated Involvement Type in TouchPoint for events that need special grouping, such as
"Conference", so that choosing it doesn't affect other involvements.

| Kind of involvement | Suggested options |
|---|---|
| Conferences and other events that happen every year, with several parts | Include Child Involvements, Editions and Clusters |
| One-time events, services and receptions | Clusters |
| Classes and small groups that meet every week | None |

Editions work best when each occurrence is well separated from the next.  Separate events that are less than 25 days
apart in the same involvement, such as a series of lunches every few weeks, are combined into one Edition.

### An example

```
Global Outreach Conference                (the involvement)
├─ 2025 Edition
│  ├─ Midweek Service                     (a meeting from a child involvement)
│  └─ The Church and the Nations          (a meeting from a child involvement)
└─ 2026 Edition
   ├─ Friday Evening                      (a Cluster: dinner and session, back to back)
   │  ├─ Dinner
   │  └─ Session 1
   ├─ Saturday Breakfast                  (a meeting from a child involvement)
   └─ Q&A Luncheon                        (a meeting from a child involvement)
```

### Reusing an Involvements Year to Year

TouchPoint [recommends re-using involvements that have the same purpose](https://docs.touchpointsoftware.com/Organizations/AddOrganization_Index.html).
While you don't have to, we've done a lot of design work to make sure that things will appear in a way that makes sense
regardless of whether you reuse involvements or not. Keep the same involvement (and, if you like, the same child
involvements), and add the new year's meetings.  With Editions, a new Edition appears automatically.

Update the involvement's description for the new year whenever you're ready.  Past Editions keep the description they had
when they were archived (see [History](#history)).

Nothing beyond what you already do in TouchPoint needs to be maintained:

- Set the involvement's Involvement Type once.
- Make the event's parts children of the involvement, if they are separate involvements.
- Check "Show in Sites" on the involvements that should appear.
- Update the involvements' descriptions as needed. 
- Create the meetings with the correct dates and times.

### Previous Behavior

Sites that already had collections of meetings from earlier versions when they upgraded have one more option: **Use the
previous behavior for all other Involvement Types**.  Meetings of the same involvement that start less than 23 hours
apart are collected together, as in earlier versions, using each post type's earlier "Collect Meetings for Larger
Events" setting.

These sites start with this option on, so those collections aren't rearranged until you choose, though we strongly
recommend switching to the new system.  Sites that were set to collect meetings but didn't have any collections start
with Clusters, like new sites, and sites that weren't collecting meetings keep not collecting them.  Neither has this
option.

### Changing Settings on an Existing Site

When you change the grouping settings, existing pages are moved into the new layout at the next sync.  Their
descriptions aren't changed.  Some page addresses change, for example when a meeting moves into an Edition.
TouchPoint-WP doesn't redirect old addresses.  If you need old addresses to keep working, use a redirect plugin, such as
[Redirection](https://wordpress.org/plugins/redirection/).

Moving an involvement from one post type to another, for example by changing which Divisions an Involvement Post Type
imports, removes its archived pages from the old post type. 

To put this another way, changing settings can result in the removal of history.

## History

TouchPoint doesn't keep a record of what an involvement's description said last year.  So TouchPoint-WP keeps it:

- Once a meeting is archived (more than "Archive After Days" in the past--7 days, by default), its page's description, 
  title and image are no longer updated.  This is how past events keep their original descriptions, even after the 
  involvement is reused.
- Archived pages stay on your site for as long as their meetings are within the "Days of History" window.
- A page is removed if its meeting is deleted in TouchPoint, or if its involvement is no longer imported.  (However, if
  a meeting is marked as "cancelled" or "did not meet" in TouchPoint, it will appear as cancelled in WordPress.)

## For Developers

The gaps used for Editions and Clusters can be adjusted with the `tp_meeting_edition_gap` and `tp_meeting_cluster_gap`
filters.  See [WordPress Hooks](wp-Api).

## For Mobile App Version 2

If your church is still on mobile app version 2, you can still have your app events list be automatically synced from
TouchPoint Meetings to your app.  To do this, enable the Meeting Calendar as described above, and then go to the "App 2.0
Calendar" tab in the TouchPoint-WP settings.  From there, you'll get a link that you can put into the TouchPoint App
management interface. This will allow the app to pull in the events from the calendar matching your website.
