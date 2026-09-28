tp\TouchPointWP\Utilities\Scheduling\ScheduleSet
===============






* Class name: ScheduleSet
* Namespace: \tp\TouchPointWP\Utilities\Scheduling
* Parent class: RRule\RSet







Methods
-------


### __construct

    mixed tp\TouchPointWP\Utilities\Scheduling\ScheduleSet::__construct(string|array|null input, \DateTime|null default_dtstart)

Constructor that extends RSet to support arrays of Schedule objects.



* Visibility: **public**


#### Arguments
* input **string|array|null** - RFC string or array of Schedule/RRule objects
* default_dtstart **DateTime|null** - Default start date

#### Returns
* **mixed**

### mergeIfPossible

    mixed tp\TouchPointWP\Utilities\Scheduling\ScheduleSet::mergeIfPossible()

Merge compatible RRules when possible.

This method attempts to combine multiple RRules into fewer rules when they share compatible properties.
It applies iteratively to reduce rules as far as possible (e.g., Yearly -> Monthly -> Weekly).

* Visibility: **public**



#### Returns
* **mixed**
