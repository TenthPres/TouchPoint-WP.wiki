1. Install the plugin. [Download it here](https://github.com/TenthPres/TouchPoint-WP/releases), and install it into 
WordPress by going to Plugins > Add New  > Upload Plugin. 
    1. We recommend also installing [Github Updater](https://github.com/afragen/github-updater), which will help keep
    this plugin (and others) up to date. 

1. Configure the options on the TouchPoint-WP Settings page (in the 'Settings' menu of WordPress Admin).

    1. Most tools require a Username and Password from an API User account.  If you don't have one, you may need to open 
       a support ticket with TouchPoint for one to be created. 
       
1. Install the Python Scripts into TouchPoint.  In the plugin zip, navigate to src > python and add the contents of 
`WebApi.py` to your TouchPoint environment in a script called `WebApi`.
    1. You should replace the `defaultSgTaskDelegatePid` with the PeopleId of the person you want to use as a fallback 
    for when a leader could not be found to handle small group tasks. 

<!--    
1. From the bottom of the TouchPoint-WP Settings page, click "Generate Scripts".  The scripts to be imported into 
TouchPoint will be generated, and will be downloaded in a file named "TouchPoint-WP-Scripts.zip".  **The scripts change 
depending on your settings, so it is important to get your settings right.**

1. Navigate to `https://mychurch.tpsdb.com/InstallPyScriptProject` (replace your domain as appropriate), and upload the 
zip file you just downloaded.  This will copy the scripts into TouchPoint, and add the nightly tasks to your existing 
nightly batch script if you have one, or create a new one if you don't.
