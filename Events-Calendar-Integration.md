If you use [The Events Calendar plugin (free or pro)](https://theeventscalendar.com/), TouchPoint-WP provides the required API endpoint for the TouchPoint Custom Mobile app. 

For basic usage, from the WordPress Admin, go to Settings > TouchPoint-WP > Events Calendar and use the displayed URL for the Custom mobile app.

You can customize which events are displayed by adding [query parameters to the URL](https://en.wikipedia.org/wiki/Query_string) that correspond to options for [the `tribe_get_events` method](https://docs.theeventscalendar.com/reference/functions/tribe_get_event/). By default, the following parameters are used:
- `ends_after`                  = now
- `event_display`               = custom
- `total_per_page`              = 20
- `hide_subsequent_recurrences` = true

For instance, if you want to show subsequent recurrences, you would override the default by adding the `hide_subsequent_recurrences` parameter to the URL so it would end with something like: `/touchpoint-api/app-events?v=x.x.x&hide_subsequent_recurrences=false`