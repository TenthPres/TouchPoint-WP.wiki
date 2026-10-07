# Hooks

- [Actions](#actions)
- [Filters](#filters)

## Actions

### `tp_init`

*Fires after the plugin has been initialized.*


Source: [src/TouchPoint-WP/TouchPointWP.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php), [line 996](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php#L996-L999)



## Filters

### `tp_auto_redirect_login`

*Controls whether to redirect to the TouchPoint login automatically.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$redirect` | `bool` | Value preset from setting TouchPoint login as default.

Source: [src/TouchPoint-WP/Auth.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php), [line 173](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php#L173-L178)



### `tp_redirect_after_login`

*Controls whether to redirect to the TouchPoint login automatically.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$redirect` | `bool` | Value preset from setting TouchPoint login as default.

Source: [src/TouchPoint-WP/Auth.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php), [line 204](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php#L204-L209)



### `tp_prevent_admin_bar`

*Allows for hiding the WordPress-provided Admin bar.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$removeBar` | `bool` | True if bar should be removed.

Source: [src/TouchPoint-WP/Auth.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php), [line 229](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php#L229-L234)



### `tp_admin_area_redirect`

*Allows for preventing access to the WordPress admin area.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$destination` | `?string` | The url to which the user should be redirected, or null to allow default behavior.

Source: [src/TouchPoint-WP/Auth.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php), [line 266](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php#L266-L271)



### `tp_app_events_content`

*Allows for manipulation of the html returned to the calendar feature of 2.0 Mobile apps.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$content` | `string` | The html thus far.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Deprecated
`0.0.2` | Added

Source: [src/TouchPoint-WP/EventsCalendar.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/EventsCalendar.php), [line 147](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/EventsCalendar.php#L147-L156)



### `tp_app_events_css_url`

*Insert a CSS file into all event content for mobile 2.0 app.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$cssUrl` | `string` | The url for a CSS file.  By default, one provided with the plugin is used.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Deprecated
`0.0.3` | Added

Source: [src/TouchPoint-WP/EventsCalendar.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/EventsCalendar.php), [line 188](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/EventsCalendar.php#L188-L197)



### `tp_use_default_templates`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$useTemplates` |  | 
`$className` |  | 

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 515](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L515-L515)



### `tp_use_css`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 
`self::class` |  | 

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 1725](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L1725-L1725)



### `tp_inherit_thumbnail`

*Allows a post to be prevented from inheriting its ancestor's featured image.  By default, an
Involvement or Meeting that has no image of its own uses the image of its nearest ancestor that has
one.  Return false to leave the post without an image.  This runs whenever the image is requested, so
it should be fast.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 
`$post` | `\WP_Post` | The post that doesn't have an image of its own.
`$ancestorId` | `int` | The ID of the post the image would come from.
`$ancestorThumbnailId` | `int` | The attachment ID of the image that would be used.

**Changelog**

Version | Description
------- | -----------
`0.0.98` | Added

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 4204](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L4204-L4219)



### `tp_involvement_attributes`

*Allows for manipulation of the notable attributes strings for an Involvement.  An array of strings.*

Typically, these are the standardized strings that appear on the Involvement to give information about it,
such as the schedule, leaders, and location.

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$attrs` | `\tp\TouchPointWP\Utilities\NotableAttributes` | The list of notable attributes.
`$inv` | `\tp\TouchPointWP\Involvement` | The Involvement object.

**Changelog**

Version | Description
------- | -----------
`0.0.11` | Added

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 4516](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L4516-L4529)



### `tp_involvement_actions`

*Allows for manipulation of the action buttons for an Involvement.  This is the list of buttons that appear
on the Involvement to allow the user to interact with it.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$ret` | `\tp\TouchPointWP\Utilities\StringableArray` | The list of action buttons.
`$this` | `\tp\TouchPointWP\Involvement` | The Involvement object.
`$context` | `?string` | A reference to where the action buttons are meant to be used.
`$btnClass` | `string` | A string for classes to add to the buttons.  Note that buttons can be 'a' or 'button'<br>elements.

**Changelog**

Version | Description
------- | -----------
`0.0.7` | Added

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 4598](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L4598-L4613)



### `tp_allow_contact`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$allowed` |  | 

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 4861](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L4861-L4861)



### `tp_inv_allow_contact`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$allowed` |  | 
`$invType` |  | 

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 4874](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L4874-L4874)



### `tp_get_involvement_type_settings`

*Adjust Involvement Post Type Settings.  These settings define virtually all attributes of how a set of
Involvements is synced to WordPress.*

If you're using this filter, you will need to add your function VERY early (init with a low sequence
number or earlier) because post types are registered early.

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$settingsArr` | `\tp\TouchPointWP\Involvement_PostTypeSettings[]` | An array of the Post Type Settings objects.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Involvement_PostTypeSettings.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement_PostTypeSettings.php), [line 84](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement_PostTypeSettings.php#L84-L97)



### `tp_meeting_attributes`

*Allows for manipulation of the notable attributes strings for a Meeting.  An array of strings.*

Typically, these are the standardized strings that appear on the Involvement to give information about it,
such as the schedule, leaders, and location.

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$attrs` | `\tp\TouchPointWP\Utilities\NotableAttributes` | The list of notable attributes.
`$mtg` | `\tp\TouchPointWP\Meeting` | The Meeting object.

**Changelog**

Version | Description
------- | -----------
`0.0.96` | Changed to use NotableAttributes instead of array.
`0.0.90` | Added

Source: [src/TouchPoint-WP/Meeting.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting.php), [line 566](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting.php#L566-L580)



### `tp_meeting_actions`

*Allows for manipulation of the action buttons for a Meeting.  This is the list of buttons that appear
on the Meeting to allow the user to interact with it.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$ret` | `\tp\TouchPointWP\Utilities\StringableArray` | The list of action buttons.
`$this` | `\tp\TouchPointWP\Meeting` | The Meeting object.
`$context` | `?string` | A reference to where the action buttons are meant to be used.
`$btnClass` | `string` | A string for classes to add to the buttons.  Note that buttons can be 'a' or 'button'<br>elements.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Meeting.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting.php), [line 636](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting.php#L636-L651)



### `tp_meeting_edition_gap`

*Adjust the gap after which a new Edition starts.  When Editions are used, meetings are split into a new
Edition wherever the time from the end of one meeting to the start of the next is more than this.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`self::DEFAULT_EDITION_GAP` |  | 

**Changelog**

Version | Description
------- | -----------
`0.0.98` | Added

Source: [src/TouchPoint-WP/Meeting_GroupingSettings.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting_GroupingSettings.php), [line 349](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting_GroupingSettings.php#L349-L357)



### `tp_meeting_cluster_gap`

*Adjust the maximum gap between back-to-back meetings in a Cluster.  Meetings of the same involvement are
grouped into a Cluster when the time from the end of one to the start of the next is no more than this, and
no other meeting is between them.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`self::DEFAULT_CLUSTER_GAP` |  | 

**Changelog**

Version | Description
------- | -----------
`0.0.98` | Added

Source: [src/TouchPoint-WP/Meeting_GroupingSettings.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting_GroupingSettings.php), [line 370](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting_GroupingSettings.php#L370-L379)



### `tp_use_default_templates`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$useTemplates` |  | 
`$className` |  | 

Source: [src/TouchPoint-WP/Partner.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php), [line 598](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php#L598-L598)



### `tp_use_css`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$useCss` |  | 
`$className` |  | 

Source: [src/TouchPoint-WP/Partner.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php), [line 729](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php#L729-L729)



### `tp_partner_attributes`

*Allows for manipulation of the notable attributes strings for an Partner.  An array of strings.*

Typically, these are the standardized strings that appear on the Partner to give information about it,
such as the type and location.

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$attrs` | `\tp\TouchPointWP\Utilities\NotableAttributes` | The list of notable attributes.
`$partner` | `\tp\TouchPointWP\Partner` | The Partner object.

**Changelog**

Version | Description
------- | -----------
`0.0.96` | Changed to use NotableAttributes instead of array.
`0.0.6` | Added

Source: [src/TouchPoint-WP/Partner.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php), [line 1307](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php#L1307-L1321)



### `tp_partner_actions`

*Allows for manipulation of the action buttons for a Partner.  This is the list of buttons that appear
on the Partner to allow the user to interact with it.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$ret` | `\tp\TouchPointWP\Utilities\StringableArray` | The list of action buttons.
`$this` | `\tp\TouchPointWP\Partner` | The Partner object.
`$context` | `?string` | A reference to where the action buttons are meant to be used.
`$btnClass` | `string` | A string for classes to add to the buttons.  Note that buttons can be 'a' or 'button'<br>elements.
`$absoluteLinks` | `bool` | Set true to make the links absolute, so they work from apps or emails.

**Changelog**

Version | Description
------- | -----------
`0.0.7` | Added

Source: [src/TouchPoint-WP/Partner.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php), [line 1367](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php#L1367-L1383)



### `tp_person_actions`

*Allows for manipulation of the action buttons for a Person.  This is the list of buttons that appear
on the Person to allow the user to interact with them.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$ret` | `\tp\TouchPointWP\Utilities\StringableArray` | The list of action buttons.
`$this` | `\tp\TouchPointWP\Person` | The Person object.
`$context` | `?string` | A reference to where the action buttons are meant to be used.
`$btnClass` | `string` | A string for classes to add to the buttons.  Note that buttons can be 'a' or 'button'<br>elements.

**Changelog**

Version | Description
------- | -----------
`0.0.96` | Adjusted parameters and return value to have type StringableArray rather than string.  If the
return value is not a StringableArray, it will be forced into one.
`0.0.90` | Added

Source: [src/TouchPoint-WP/Person.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php), [line 1287](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php#L1287-L1303)



### `tp_allow_contact`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 

Source: [src/TouchPoint-WP/Person.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php), [line 1927](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php#L1927-L1927)



### `tp_person_allow_contact`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$allowed` |  | 

Source: [src/TouchPoint-WP/Person.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php), [line 1939](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php#L1939-L1939)



### `tp_title_within_parent`

*Allows the title that's displayed for a post within its parent to be adjusted.  By default, the parent's title
is removed from the start of the post's title when the two are separated by a colon, dash, or similar.  This
can be used to handle other patterns, such as abbreviations, or to turn the behavior off by returning the full
title.*

This isn't used where a post is displayed on its own page, or outside of its parent, such as in the calendar.

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$title` | `string` | The title to display, filtered like any other title.
`$post` | `\WP_Post` | The post whose title is displayed.
`$parent` | `?\WP_Post` | The parent it's displayed within, if any.
`$fullTitle` | `string` | The post's full title, filtered like any other title.

**Changelog**

Version | Description
------- | -----------
`0.0.98` | Added

Source: [src/TouchPoint-WP/PostTypeCapable.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/PostTypeCapable.php), [line 109](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/PostTypeCapable.php#L109-L126)



### `tp_rpt_figure_class`

*Filter the class name to be used for the displaying the report.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$class` | `string` | The class name to be used.
`$report` | `\tp\TouchPointWP\Report` | The report being displayed.

Source: [src/TouchPoint-WP/Report.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Report.php), [line 432](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Report.php#L432-L438)



### `tp_settings_fields`

*Adjust the settings array before it's returned.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$settings` |  | 

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Settings.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Settings.php), [line 1325](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Settings.php#L1325-L1332)



### `tp_menu_settings`

*Allows for manipulation of menu settings for the plugin.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$settings` | `array` | The settings array.  Default values below.<br><br>'location'    => 'options', // Possible settings: options, menu, submenu.<br>'parent_slug' => 'options-general.php',<br>'page_title'  => __('TouchPoint-WP', 'TouchPoint-WP'),<br>'menu_title'  => __('TouchPoint-WP', 'TouchPoint-WP'),<br>'capability'  => 'manage_options',<br>'menu_slug'   => $this->parent::TOKEN . '_Settings',<br>'function'    => [$this, 'settingsPage'],<br>'icon_url'    => '',<br>'position'    => null,

Source: [src/TouchPoint-WP/Settings.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Settings.php), [line 1413](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Settings.php#L1413-L1429)



### `tp_stats_endpoint`

*This plugin is designed to be used by other churches, but to help troubleshoot and understand usage, some
basic statistics are sent back to Tenth.  This filter allows you to change the endpoint to which the data is
sent, which may be necessary if you have a proxy system setup.  It also allows you to disable the sending of
all information back to Tenth by setting the value to an empty string.*

The URL must use https.

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$endpoint` | `string` | The endpoint value to use.

**Changelog**

Version | Description
------- | -----------
`0.0.96` | Added

Source: [src/TouchPoint-WP/Stats.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Stats.php), [line 308](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Stats.php#L308-L320)



### `tp_include_script_{$filename}`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 

Source: [src/TouchPoint-WP/TouchPointWP.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php), [line 1115](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php#L1115-L1115)



### `tp_include_style_{$filename}`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$includeStyle` |  | 

Source: [src/TouchPoint-WP/TouchPointWP.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php), [line 1152](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php#L1152-L1152)



### `tp_include_partials_style`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$includePartialsStyle` |  | 
`$context` |  | 

Source: [src/TouchPoint-WP/TouchPointWP.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php), [line 2676](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php#L2676-L2676)



### `tp_include_actions_style`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$includeActionsStyle` |  | 
`$action` |  | 

Source: [src/TouchPoint-WP/TouchPointWP.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php), [line 2720](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php#L2720-L2720)



### `tp_adjust_time_string`

*Allows for manipulation of the string returned as a formatted time.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$ts` | `string` | The string, as formatted so far.
`$dt` | `\DateTimeInterface` | The DateTimeInterface object for the time being formatted.

**Changelog**

Version | Description
------- | -----------
`0.0.34` | Added

Source: [src/TouchPoint-WP/Utilities/DateFormats.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php), [line 44](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php#L44-L52)



### `tp_adjust_time_range_string`

*Allows for manipulation of a time range string.  For example, combined with `tp_adjust_time_string`, you
can change a range of 1:00pm - 2:00pm to 1-2pm.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$ts` | `string` | The string, as formatted so far.
`$startStr` | `string` | The start string, with default formatting.
`$endStr` | `string` | The end string, with default formatting
`$startDt` | `\DateTimeInterface` | The DateTimeInterface object for the start.
`$endDt` | `\DateTimeInterface` | The DateTimeInterface object for the end.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Utilities/DateFormats.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php), [line 108](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php#L108-L120)



### `tp_adjust_date_string`

*Allows for manipulation of the string returned as a formatted date.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$r` | `string` | The string, as formatted so far.
`$dt` | `\DateTimeInterface` | The DateTimeInterface object for the date being formatted.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Utilities/DateFormats.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php), [line 186](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php#L186-L194)



### `tp_adjust_date_string_short`

*Allows for manipulation of the string returned as a (short) formatted date.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$r` | `string` | The string, as formatted so far.
`$dt` | `\DateTimeInterface` | The DateTimeInterface object for the date being formatted.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Utilities/DateFormats.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php), [line 260](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php#L260-L268)



### `tp_custom_color_function`

*Allows for a custom color function to assign a color for a given value.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$current` | `?string` | The current value.  Null is provided to the function because the color hasn't otherwise been determined yet.
`$itemName` | `string` | The name of the current item.
`$setName` | `string` | The name of the set to which the item belongs.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 375](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L375-L386)



### `tp_custom_color_set`

*Allows for a custom color set to be used for color assignment to match branding. This filter should return an
array of colors in hex format, starting with '#'.  The colors will be assigned in order, but it is not
deterministic which color will be assigned to which item.  If it needs to be, use the `tp_custom_color_function`
filter instead.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$array` | `string[]` | The array of colors in hex format strings, starting with '#'.
`$setName` | `string` | The name of the set for which the colors are needed.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 405](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L405-L416)



### `tp_standardize_html`

*Allows for the standardization of HTML content, typically during the import from TouchPoint.  If this
filter is used, the default filtering will be bypassed. Use other filters for more precise control.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$html` | `string` | The HTML to be standardized.
`$context` | `string` | A context string to pass to hooks.

**Changelog**

Version | Description
------- | -----------
`0.0.34` | Added

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 736](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L736-L747)



### `tp_pre_standardize_html`

*Make any adjustments to HTML content before the rest of the standardization process happens.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$html` | `string` | The HTML to be standardized.
`$context` | `string` | A context string to pass to hooks.

**Changelog**

Version | Description
------- | -----------
`0.0.25` | Added

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 752](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L752-L762)



### `tp_standardize_h_tags_max_h`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$maxHeader` |  | 
`$context` |  | 

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 775](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L775-L775)



### `tp_standardize_allowed_tags`

*The allowed tags in the HTML standardization process.  Default is a set of common tags, but tags such as script, style, img, and others are stripped.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$allowedTags` | `string[]` | The allowed tags in the HTML.
`$context` | `string` | A context string to pass to hooks.

**Changelog**

Version | Description
------- | -----------
`0.0.25` | Added

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 783](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L783-L793)



### `tp_post_standardize_html`

*Make any adjustments to HTML content after the rest of the standardization process happens.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$html` | `string` | The HTML to be standardized.
`$context` | `string` | A context string to pass to hooks.

**Changelog**

Version | Description
------- | -----------
`0.0.25` | Added

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 799](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L799-L809)




<p align="center"><a href="https://github.com/pronamic/wp-documentor"><img src="https://cdn.jsdelivr.net/gh/pronamic/wp-documentor@main/logos/pronamic-wp-documentor.svgo-min.svg" alt="Pronamic WordPress Documentor" width="32" height="32"></a><br><em>Generated by <a href="https://github.com/pronamic/wp-documentor">Pronamic WordPress Documentor</a> <code>1.2.0</code></em><p>

