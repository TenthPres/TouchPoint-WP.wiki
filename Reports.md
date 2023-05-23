TouchPoint-WP can embed a SQL Report run in TouchPoint into your website,
automatically updating periodically.

## Usage
This feature is enabled by default. To use it, just add a shortcode where you want
the SQL report's output to appear. 

Note that the report runs in the context of the API user, not the user viewing the
page. 

```html
[TP-Report type="sql" name="BudgetSummary"]
```

Replace `BudgetSummary` with the name of a SQL report saved in your TouchPoint Special
Content.  This shortcode can take the following parameters: 

- **type** - Currently, 'sql' is the only accepted value.  We may add support for Python
reports in the future. 
- **name** - This should be the name of the file, as saved in TouchPoint.
- **interval** - The number of hours between updates.  Defaults to 24 for daily updates. 
Must be 0.25 (15 minutes) or greater.
- **p1** - If your script expects a value for `@p1`, you can put it in this space.
- **showUpdated** - True or false. If true, a caption will be added below the table indicating
when the last update took place.  Default false. 
