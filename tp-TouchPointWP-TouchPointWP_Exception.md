tp\TouchPointWP\TouchPointWP_Exception
===============

An Exception class.




* Class name: TouchPointWP_Exception
* Namespace: \tp\TouchPointWP
* Parent class: Exception





Properties
----------


### _debugMode

    public mixed _debugMode = null





* Visibility: **public**


Methods
-------


### __construct

    mixed tp\TouchPointWP\TouchPointWP_Exception::__construct(string message, int code, ?\Throwable previous, mixed devDetail)

Create an exception, and log it where it can be reported to the TouchPoint-WP Developers.



* Visibility: **public**


#### Arguments
* message **string*** code **int*** previous **?\Throwable*** devDetail **mixed**
#### Returns
* **mixed**

### debugLog

    void tp\TouchPointWP\TouchPointWP_Exception::debugLog(mixed code, mixed file, mixed line, mixed message)





* Visibility: **public**
* This method is **static**.


#### Arguments
* code **mixed*** file **mixed*** line **mixed*** message **mixed**


### toJson

    string tp\TouchPointWP\TouchPointWP_Exception::toJson()

Get this in a JSON-compatible format



* Visibility: **public**



#### Returns
* **string** - 

### toWpError

    \WP_Error tp\TouchPointWP\TouchPointWP_Exception::toWpError()

Convert this exception to a WP_Error object that can be passed through the WordPress API.



* Visibility: **public**



#### Returns
* **\WP_Error** - 
