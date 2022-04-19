Small Groups? Classes? List and manage any kind of involvement.

## Setup & Usage

To enable, go to Settings > TouchPoint-WP > Basic Settings and select "Enable Involvements."

Involvements are imported to WordPress based on the Program/Division they belong to, and are imported as any number of 
separate post types.  Two sample post types we'll reference throughout this guide are "Small Groups" and "Sunday School
Classes". 

You will probably have two default Involvement Post Types by default, which you can adapt to your needs.  Or, you can 
create a new one. 

Most of the settings should be fairly self-explanatory. A few highlights:

### Divisions to Import
You can import any number of divisions into a single Involvement Post type, and each Division can be imported into multiple
Involvement Post Types if you need that.  However, we recommend keeping the structure pretty boring.  We use one Division
for each Involvement Post Type, "Small Groups" for Small Groups, and "Adult Bible School" for our adult classes.

### Use Geographic Location
If geography is relevant (e.g. Small Groups that meet in homes throughout the area), check this box to import geographical
information and enable mapping. 

### Leader Member Types
Select the Member Types for people who should have their name visible on the class.  At Tenth, we have two Member Types 
we use for Small Group Leaders: "Leader" and "Leader + Host".  The "Contact Leader" button will create a task assigned 
to one of these people.

### Host Member Types
*Only visible if Use Geographic Location is enabled.*
Select the Member Types for people who should have their home address used for the map marker.  At Tenth, we have two 
Member Types we use for Small Group Hosts: "Host" and "Leader + Host".  The "Host" does not have their name on the group,
but their home address is used for the group's location.  The "Leader + Host" both has their name on the group and also
has their home address used for the group's location.

### Default Filters
On the Involvement listing pages (an Archive page, in WordPress terms), you can have a Filter bar which allows the user 
to narrow the options based on certain criteria.  Which filters are available can be changed via shortcode parameters, 
or you can set some defaults.  The demographic items on this list (Prevailing Marital Status and Age Group) are based on
the actual Marital Statuses and Age Groups of the members of the Involvements. 

### Contact Leader Keywords
When someone clicks the Contact Leader button, a task is created with the user's message and these keywords. 

### Join Task Keywords
When someone clicks the Contact Leader button, a task is created with these keywords to encourage the leader to reach out
to the prospective member.  If the Involvement has a registration (meaning, it has registration questions or a registration
type other than "Join Involvement"), no task will be created and the "Join" button is replaced with some version of a 
"Register" button.

## Filters

### tp_involvement_actions
Use this filter to change the generated HTML for an Involvement.  The parameters are:
1. The existing string after it's generated
2. The Involvement object, which can be used for fetching other details
3. An optional Context variable which is passed from the `Involvement::getActionButtons($context)`
