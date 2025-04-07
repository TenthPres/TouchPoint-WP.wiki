tp\TouchPointWP\Utilities\Session
===============

This class wraps handlers for $_SESSION to make it more easily workable.




* Class name: Session
* Namespace: \tp\TouchPointWP\Utilities
* **Warning:** this class is **deprecated**. This means that this class will likely be removed in a future version.







Methods
-------


### startSession

    bool tp\TouchPointWP\Utilities\Session::startSession(array options)

Start a session if one doesn't already exist.



* Visibility: **public**
* This method is **static**.
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* options **array** - Options passed directly to session_start, but only if the session isn&#039;t yet active.

#### Returns
* **bool** - True if a session has been started (with this call or previously)

### sessionDestroy

    mixed tp\TouchPointWP\Utilities\Session::sessionDestroy()





* Visibility: **public**
* This method is **static**.
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.



#### Returns
* **mixed**

### instance

    \tp\TouchPointWP\Utilities\Session|null tp\TouchPointWP\Utilities\Session::instance()





* Visibility: **public**
* This method is **static**.
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.



#### Returns
* **\tp\TouchPointWP\Utilities\Session|null** - 

### __get

    mixed|null tp\TouchPointWP\Utilities\Session::__get(string what)

Standard getter, though returns null if unset or session isn't established.



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* what **string**
#### Returns
* **mixed|null** - 

### __set

    void tp\TouchPointWP\Utilities\Session::__set(string what, mixed value)

Standard setter



* Visibility: **public**
* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.


#### Arguments
* what **string*** value **mixed**

