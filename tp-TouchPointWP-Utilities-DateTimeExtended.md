tp\TouchPointWP\Utilities\DateTimeExtended
===============

A helper class for DateTimeImmutable.




* Class name: DateTimeExtended
* Namespace: \tp\TouchPointWP\Utilities
* Parent class: DateTimeImmutable





Properties
----------


### isAllDay

    public mixed isAllDay = false





* Visibility: **public**


Methods
-------


### __construct

    mixed tp\TouchPointWP\Utilities\DateTimeExtended::__construct(mixed time, mixed timezone)





* Visibility: **public**


#### Arguments
* time **mixed*** timezone **mixed**
#### Returns
* **mixed**

### format

    string tp\TouchPointWP\Utilities\DateTimeExtended::format(string format)

Get a formatted date string according to the given format.  For user-facing text, please use
format_i18n instead, which allows the format string to be localized.



* Visibility: **public**


#### Arguments
* format **string**
#### Returns
* **string** - 

### format_i18n

    string tp\TouchPointWP\Utilities\DateTimeExtended::format_i18n(string format)

Get a human-intended formatted string according to the given format.



* Visibility: **public**


#### Arguments
* format **string**
#### Returns
* **string** - 
