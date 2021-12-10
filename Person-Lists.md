TouchPoint-WP can embed a list of People in your public website, such as 
Staff or Elders. 

## Usage
To use this feature, check the "Enable Public People Lists" setting in 
the Settings > TouchPoint-WP > Basic Settings.  Then, put a shortcode 
where you want the People List to appear:

```html
[TP-People invId=123]
```

Replace `123` with the InvolvementId (OrgId) of the Involvement you want
to show.  

Currently, you can only list all members of an involvement.  That is, you 
cannot list the people on a status flag, nor can you only show the leaders.

By default, each person has a "Contact" button.  This button creates a new
Task for the Involvement member.

## Privacy
Please be careful with the privacy of your people. 

This will completely ignore the privacy preferences people have set for 
themselves in the app or mobile interface. 

However, you can customize which information is synced to WordPress [by 
customizing the `WebPublicPerson.py` script](Advanced/Customizing-WebPublicPerson.md).
