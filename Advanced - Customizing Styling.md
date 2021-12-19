There are a bunch of ways to change the look and feel of how this plugin generates content on your site.


### Filters

#### tp_include_actions_style
Use this filter to prevent the default Actions CSS from being imported.  These CSS rules mostly clean up the formatting
of form fields within SweetAlert dialogs. The filter will provide a string for each potential action.

If you're customizing CSS, consider importing the styles from `touchpoint-wp/assets/template/actions-style.css` and
adding something like Example 1 to your `functions.php` file.

**Example 1:** Prevents the Actions CSS from being imported in all cases.
```php
add_filter('tp_include_actions_style', '__return_false');
```

**Example 2:** Prevents the Actions CSS from being imported, if RSVP is the only action on the page.
```php
function my_exclusion_of_rsvp_action_style($value, $action) {
    if ($action === "rsvp") {
        return false;
    }
    return $value;
}
add_filter('tp_include_actions_style', 'my_exclusion_of_rsvp_action_style');
```