tp\TouchPointWP\Interfaces\hasGeo
===============

For classes that have geographic attributes, or potential geographic attributes




* Interface name: hasGeo
* Namespace: \tp\TouchPointWP\Interfaces
* This is an **interface**






Methods
-------


### hasGeo

    bool tp\TouchPointWP\Interfaces\hasGeo::hasGeo()

Indicates whether a map of a *single* item can be displayed.



* Visibility: **public**



#### Returns
* **bool** - 

### asGeoIFace

    object|null tp\TouchPointWP\Interfaces\hasGeo::asGeoIFace(string type)

Returns a standardized stdObject, or null if not viable.

Return object properties are lat, lng, human, and type.

* Visibility: **public**


#### Arguments
* type **string** - &#039;loc&#039; for navigator location, or &#039;ip&#039; for ip address location

#### Returns
* **object|null** - 

### locationName

    ?string tp\TouchPointWP\Interfaces\hasGeo::locationName()

Get the name of the location.



* Visibility: **public**



#### Returns
* **?string** - 
