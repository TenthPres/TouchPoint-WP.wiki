tp\TouchPointWP\Interfaces\storedAsPost
===============

This is a base interface for classes that store TouchPoint items as posts in WordPress.




* Interface name: storedAsPost
* Namespace: \tp\TouchPointWP\Interfaces
* This is an **interface**






Methods
-------


### getPost

    \WP_Post|null tp\TouchPointWP\Interfaces\storedAsPost::getPost(bool create)

Get the WP_Post object corresponding to the object.



* Visibility: **public**


#### Arguments
* create **bool** - Set true if the post should be created if it doesn&#039;t exist.  This would need to be
implemented in each module, and is not implemented in most.

#### Returns
* **\WP_Post|null** - 
