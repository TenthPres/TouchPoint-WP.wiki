tp\TouchPointWP\Api
===============

This class handles communication with the TouchPoint API.




* Class name: Api
* Namespace: \tp\TouchPointWP



Constants
----------


### MAX_API_CALLS

    const MAX_API_CALLS = 20





Properties
----------


### parent

    public mixed parent = null

The main plugin object.



* Visibility: **public**


Methods
-------


### __construct

    mixed tp\TouchPointWP\Api::__construct(\tp\TouchPointWP\TouchPointWP parent)

Constructor function.



* Visibility: **public**


#### Arguments
* parent **[tp\TouchPointWP\TouchPointWP](tp-TouchPointWP-TouchPointWP)** - Parent object.

#### Returns
* **mixed**

### instance

    \tp\TouchPointWP\Api tp\TouchPointWP\Api::instance(?\tp\TouchPointWP\TouchPointWP parent)

Main Api Instance

Ensures only one instance of Api is loaded or can be loaded.

* Visibility: **public**
* This method is **static**.


#### Arguments
* parent **?\tp\TouchPointWP\TouchPointWP** - Object instance.

#### Returns
* **\tp\TouchPointWP\Api** - instance

### pyGet

    \stdClass|array tp\TouchPointWP\Api::pyGet(string command, ?array parameters, int timeout, mixed verbose)

Gets data from the API via the python script.



* Visibility: **public**


#### Arguments
* command **string** - The thing to get
* parameters **?array** - URL parameters to be added.
* timeout **int** - Amount of time in sec to wait before timing out.
* verbose **mixed**
#### Returns
* **\stdClass|array** - An array with headers, body, and other keys
Data is generally in json_decode($response[&#039;body&#039;])-&gt;data

### pyPost

    \stdClass|array tp\TouchPointWP\Api::pyPost(string command, ?mixed data, int timeout)





* Visibility: **public**


#### Arguments
* command **string** - The thing to post
* data **?mixed** - Data to post
* timeout **int** - Amount of time in sec to wait before timing out.

#### Returns
* **\stdClass|array** - An object that corresponds to the Data python object in TouchPoint.
