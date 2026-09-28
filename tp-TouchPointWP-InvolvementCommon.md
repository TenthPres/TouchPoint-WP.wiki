tp\TouchPointWP\InvolvementCommon
===============

Functionality common to both Meeting and Involvement classes.




* Class name: InvolvementCommon
* Namespace: \tp\TouchPointWP
* This is an **abstract** class
* This class implements: tp\TouchPointWP\api, [tp\TouchPointWP\updatesViaCron](tp-TouchPointWP-updatesViaCron), [tp\TouchPointWP\module](tp-TouchPointWP-module)


Constants
----------


### MEETING_META_KEY

    const MEETING_META_KEY = \tp\TouchPointWP\TouchPointWP::SETTINGS_PREFIX . "mtgId"





### MEETING_START_META_KEY

    const MEETING_START_META_KEY = \tp\TouchPointWP\TouchPointWP::SETTINGS_PREFIX . "mtgStartDt"





### MEETING_END_META_KEY

    const MEETING_END_META_KEY = \tp\TouchPointWP\TouchPointWP::SETTINGS_PREFIX . "mtgEndDt"





### MEETING_FEAT_META_KEY

    const MEETING_FEAT_META_KEY = \tp\TouchPointWP\TouchPointWP::SETTINGS_PREFIX . "mtgFeatured"







Methods
-------


### checkUpdates

    void tp\TouchPointWP\updatesViaCron::checkUpdates()

Check to see if a cron run is needed, and run it if so.  Connected to an init function.



* Visibility: **public**
* This method is **static**.
* This method is defined by [tp\TouchPointWP\updatesViaCron](tp-TouchPointWP-updatesViaCron)





### updateCron

    void tp\TouchPointWP\updatesViaCron::updateCron()

Run the updating cron task.  Fail quietly to not disturb the visitor experience if using WP default cron
handling.



* Visibility: **public**
* This method is **static**.
* This method is defined by [tp\TouchPointWP\updatesViaCron](tp-TouchPointWP-updatesViaCron)





### load

    bool tp\TouchPointWP\module::load()

Loads the module and initializes the other actions.



* Visibility: **public**
* This method is **static**.
* This method is defined by [tp\TouchPointWP\module](tp-TouchPointWP-module)



#### Returns
* **bool** - 
