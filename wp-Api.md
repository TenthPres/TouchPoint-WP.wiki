# Hooks

- [Actions](#actions)
- [Filters](#filters)

## Actions

### `tp_init`

*Fires after the plugin has been initialized.*


Source: [src/TouchPoint-WP/TouchPointWP.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php), [line 828](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php#L828-L831)



## Filters

### `tp_auto_redirect_login`

*Controls whether to redirect to the TouchPoint login automatically.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$redirect` | `bool` | Value preset from setting TouchPoint login as default.

Source: [src/TouchPoint-WP/Auth.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php), [line 267](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php#L267-L272)



### `tp_prevent_admin_bar`

*Allows for hiding the WordPress-provided Admin bar.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$removeBar` | `bool` | True if bar should be removed.

Source: [src/TouchPoint-WP/Auth.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php), [line 293](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Auth.php#L293-L298)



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

Source: [src/TouchPoint-WP/EventsCalendar.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/EventsCalendar.php), [line 131](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/EventsCalendar.php#L131-L140)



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

Source: [src/TouchPoint-WP/EventsCalendar.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/EventsCalendar.php), [line 180](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/EventsCalendar.php#L180-L189)



### `tp_use_default_templates`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 
`self::class` |  | 

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 450](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L450-L450)



### `tp_use_css`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 
`self::class` |  | 

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 1598](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L1598-L1598)



### `tp_involvement_attributes`

*Allows for manipulation of the notable attributes strings for an Involvement.  An array of strings.*

Typically, these are the standardized strings that appear on the Involvement to give information about it,
such as the schedule, leaders, and location.

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$attrs` | `string[]` | The list of notable attributes.
`$this` | `\tp\TouchPointWP\Involvement` | The Involvement object.

**Changelog**

Version | Description
------- | -----------
`0.0.11` | Added

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 3589](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L3589-L3602)



### `tp_involvement_actions`

*Allows for manipulation of the action buttons for an Involvement.  This is the list of buttons that appear
on the Involvement to allow the user to interact with it.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$ret` | `\tp\TouchPointWP\Utilities\StringableArray` | The list of action buttons.
`$this` | `\tp\TouchPointWP\Involvement` | The Involvement object.
`$context` | `?string` | A reference to where the action buttons are meant to be used.
`$btnClass` | `string` | A string for classes to add to the buttons.  Note that buttons can be 'a' or 'button'<br>elements.<br>elements.

**Changelog**

Version | Description
------- | -----------
`0.0.7` | Added

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 3670](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L3670-L3685)



### `tp_allow_contact`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 3902](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L3902-L3902)



### `tp_inv_allow_contact`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$allowed` |  | 
`$invType` |  | 

Source: [src/TouchPoint-WP/Involvement.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php), [line 3915](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement.php#L3915-L3915)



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

Source: [src/TouchPoint-WP/Involvement_PostTypeSettings.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement_PostTypeSettings.php), [line 81](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Involvement_PostTypeSettings.php#L81-L94)



### `tp_meeting_attributes`

*Allows for manipulation of the notable attributes strings for a Meeting.  An array of strings.*

Typically, these are the standardized strings that appear on the Involvement to give information about it,
such as the schedule, leaders, and location.

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$attrs` | `string[]` | The list of notable attributes.
`$this` | `\tp\TouchPointWP\Meeting` | The Meeting object.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Meeting.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting.php), [line 435](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting.php#L435-L448)



### `tp_meeting_actions`

*Allows for manipulation of the action buttons for a Meeting.  This is the list of buttons that appear
on the Meeting to allow the user to interact with it.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$ret` | `\tp\TouchPointWP\Utilities\StringableArray` | The list of action buttons.
`$this` | `\tp\TouchPointWP\Meeting` | The Meeting object.
`$context` | `?string` | A reference to where the action buttons are meant to be used.
`$btnClass` | `string` | A string for classes to add to the buttons.  Note that buttons can be 'a' or 'button'<br>elements.<br>elements.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Meeting.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting.php), [line 499](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Meeting.php#L499-L514)



### `tp_use_default_templates`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 
`self::class` |  | 

Source: [src/TouchPoint-WP/Partner.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php), [line 577](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php#L577-L577)



### `tp_use_css`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 
`self::class` |  | 

Source: [src/TouchPoint-WP/Partner.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php), [line 703](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php#L703-L703)



### `tp_partner_attributes`

*Allows for manipulation of the notable attributes strings for an Partner.  An array of strings.*

Typically, these are the standardized strings that appear on the Partner to give information about it,
such as the type and location.

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$r` |  | 
`$this` | `\tp\TouchPointWP\Partner` | The Partner object.

**Changelog**

Version | Description
------- | -----------
`0.0.6` | Added

Source: [src/TouchPoint-WP/Partner.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php), [line 1265](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php#L1265-L1278)



### `tp_partner_actions`

*Allows for manipulation of the action buttons for a Partner.  This is the list of buttons that appear
on the Partner to allow the user to interact with it.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$ret` | `\tp\TouchPointWP\Utilities\StringableArray` | The list of action buttons.
`$this` | `\tp\TouchPointWP\Partner` | The Partner object.
`$context` | `?string` | A reference to where the action buttons are meant to be used.
`$btnClass` | `string` | A string for classes to add to the buttons.  Note that buttons can be 'a' or 'button'<br>elements.<br>elements.
`$absoluteLinks` | `bool` | Set true to make the links absolute, so they work from apps or emails.

**Changelog**

Version | Description
------- | -----------
`0.0.7` | Added

Source: [src/TouchPoint-WP/Partner.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php), [line 1324](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Partner.php#L1324-L1340)



### `tp_person_actions`

*Allows for manipulation of the action buttons for a Person.  This is the list of buttons that appear
on the Person to allow the user to interact with them.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$ret` | `\tp\TouchPointWP\Utilities\StringableArray` | The list of action buttons.
`$this` | `\tp\TouchPointWP\Person` | The Person object.
`$context` | `?string` | A reference to where the action buttons are meant to be used.
`$btnClass` | `string` | A string for classes to add to the buttons.  Note that buttons can be 'a' or 'button'<br>elements.<br>elements.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Person.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php), [line 1205](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php#L1205-L1219)



### `tp_allow_contact`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 

Source: [src/TouchPoint-WP/Person.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php), [line 1804](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php#L1804-L1804)



### `tp_person_allow_contact`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$allowed` |  | 

Source: [src/TouchPoint-WP/Person.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php), [line 1816](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Person.php#L1816-L1816)



### `tp_rpt_figure_class`

*Filter the class name to be used for the displaying the report.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`self::$classDefault` |  | 
`$report` | `\tp\TouchPointWP\Report` | The report being displayed.

Source: [src/TouchPoint-WP/Report.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Report.php), [line 397](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Report.php#L397-L403)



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

Source: [src/TouchPoint-WP/Stats.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Stats.php), [line 285](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Stats.php#L285-L297)



### `tp_include_script_{$filename}`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 

Source: [src/TouchPoint-WP/TouchPointWP.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php), [line 952](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php#L952-L952)



### `tp_include_style_{$filename}`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 

Source: [src/TouchPoint-WP/TouchPointWP.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php), [line 986](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php#L986-L986)



### `tp_include_actions_style`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`true` |  | 
`$action` |  | 

Source: [src/TouchPoint-WP/TouchPointWP.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php), [line 2549](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP.php#L2549-L2549)



### `tp_settings_fields`

*Adjust the settings array before it's returned.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$this->settings` |  | 

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/TouchPointWP_Settings.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP_Settings.php), [line 1259](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP_Settings.php#L1259-L1264)



### `tp_menu_settings`

*Allows for manipulation of menu settings for the plugin.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`$settings` | `array` | The settings array.  Default values below.<br><br>'location'    => 'options', // Possible settings: options, menu, submenu.<br>'parent_slug' => 'options-general.php',<br>'page_title'  => __('TouchPoint-WP', 'TouchPoint-WP'),<br>'menu_title'  => __('TouchPoint-WP', 'TouchPoint-WP'),<br>'capability'  => 'manage_options',<br>'menu_slug'   => $this->parent::TOKEN . '_Settings',<br>'function'    => [$this, 'settingsPage'],<br>'icon_url'    => '',<br>'position'    => null,<br>'position'    => null,

Source: [src/TouchPoint-WP/TouchPointWP_Settings.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP_Settings.php), [line 1347](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/TouchPointWP_Settings.php#L1347-L1363)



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

Source: [src/TouchPoint-WP/Utilities/DateFormats.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php), [line 27](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php#L27-L35)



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
`$endDt` | `\DateTimeInterface` | The DateTimeInterface object for the $end.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Utilities/DateFormats.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php), [line 91](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php#L91-L103)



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

Source: [src/TouchPoint-WP/Utilities/DateFormats.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php), [line 169](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php#L169-L177)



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

Source: [src/TouchPoint-WP/Utilities/DateFormats.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php), [line 243](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities/DateFormats.php#L243-L251)



### `tp_custom_color_function`

*Allows for a custom color function to assign a color for a given value.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`null` |  | 
`$itemName` | `string` | The name of the current item.
`$setName` | `string` | The name of the set to which the item belongs.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 360](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L360-L371)



### `tp_custom_color_set`

*Allows for a custom color set to be used for color assignment to match branding. This filter should return an
array of colors in hex format, starting with '#'.  The colors will be assigned in order, but it is not
deterministic which color will be assigned to which item.  If it needs to be, use the `tp_custom_color_function`
filter instead.*

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`[]` |  | 
`$setName` | `string` | The name of the set for which the colors are needed.

**Changelog**

Version | Description
------- | -----------
`0.0.90` | Added

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 389](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L389-L400)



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

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 654](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L654-L665)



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

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 670](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L670-L680)



### `tp_standardize_h_tags_max_h`

**Arguments**

Argument | Type | Description
-------- | ---- | -----------
`2` |  | 
`$context` |  | 

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 693](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L693-L693)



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

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 701](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L701-L711)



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

Source: [src/TouchPoint-WP/Utilities.php](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php), [line 717](https://github.com/TenthPres/TouchPoint-WP/blob/master/src/TouchPoint-WP/Utilities.php#L717-L727)




<p align="center"><a href="https://github.com/pronamic/wp-documentor"><img src="https://cdn.jsdelivr.net/gh/pronamic/wp-documentor@main/logos/pronamic-wp-documentor.svgo-min.svg" alt="Pronamic WordPress Documentor" width="32" height="32"></a><br><em>Generated by <a href="https://github.com/pronamic/wp-documentor">Pronamic WordPress Documentor</a> <code>1.2.0</code></em><p>

