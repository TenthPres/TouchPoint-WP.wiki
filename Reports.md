TouchPoint-WP can embed a SQL Report run in TouchPoint into your website,
automatically updating periodically.

## Usage
This feature is enabled by default. To use it, just add a shortcode where you want
the report's output to appear. 

Note that the report runs in the context of the API user, not the user viewing the
page. 

```html
[TP-Report type="sql" name="BudgetSummary"]
```

```html
[TP-Report type="python" name="BudgetSummary"]
```

Replace `BudgetSummary` with the name of a SQL report saved in your TouchPoint Special
Content.  This shortcode can take the following parameters: 

- **type** - 'sql' or 'python', depending on which type of report you're embedding.  Defaults to 'sql'.
- **name** - This should be the name of the file, as saved in TouchPoint.
- **interval** - The number of hours between updates.  Defaults to 24 for daily updates. 
  Must be 0.25 (15 minutes) or greater.
- **p1** - If your SQL script expects a value for `@p1`, you can put it in this space.  Python scripts can also access 
  this value through `Data.p1`.
- **showUpdated** - True or false. If true, a caption will be added below the table indicating
  when the last update took place.  Default true. 
- **inline** - True or false.  If true, the content of the report will be printed inline wherever the shortcode is,
  (potentially mid-sentence).  If false, the report will be printed in a figure block.  Default false.
