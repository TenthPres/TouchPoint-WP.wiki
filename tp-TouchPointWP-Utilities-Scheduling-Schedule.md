tp\TouchPointWP\Utilities\Scheduling\Schedule
===============






* Class name: Schedule
* Namespace: \tp\TouchPointWP\Utilities\Scheduling
* Parent class: RRule\RRule







Methods
-------


### getFreq

    string|null tp\TouchPointWP\Utilities\Scheduling\Schedule::getFreq()

Get the frequency of the rule.



* Visibility: **public**



#### Returns
* **string|null** - The frequency (e.g., &#039;WEEKLY&#039;, &#039;MONTHLY&#039;, &#039;YEARLY&#039;)

### getCount

    int|null tp\TouchPointWP\Utilities\Scheduling\Schedule::getCount()

Get the count of occurrences.



* Visibility: **public**



#### Returns
* **int|null** - The count

### getUntil

    string|\DateTime|null tp\TouchPointWP\Utilities\Scheduling\Schedule::getUntil()

Get the UNTIL date.



* Visibility: **public**



#### Returns
* **string|\DateTime|null** - The UNTIL date (can be DateTime object or string)

### getInterval

    int tp\TouchPointWP\Utilities\Scheduling\Schedule::getInterval()

Get the interval.



* Visibility: **public**



#### Returns
* **int** - The interval

### getByDay

    array|null tp\TouchPointWP\Utilities\Scheduling\Schedule::getByDay()

Get the BYDAY values as an array.



* Visibility: **public**



#### Returns
* **array|null** - The BYDAY values (e.g., [&#039;MO&#039;, &#039;WE&#039;, &#039;FR&#039;])

### getByMonth

    array|null tp\TouchPointWP\Utilities\Scheduling\Schedule::getByMonth()

Get the BYMONTH values as an array.



* Visibility: **public**



#### Returns
* **array|null** - The BYMONTH values (e.g., [1, 3, 9, 11])

### getByHour

    array|null tp\TouchPointWP\Utilities\Scheduling\Schedule::getByHour()

Get the BYHOUR values as an array.



* Visibility: **public**



#### Returns
* **array|null** - The BYHOUR values (e.g., [9, 11])

### getByMinute

    array|null tp\TouchPointWP\Utilities\Scheduling\Schedule::getByMinute()

Get the BYMINUTE values as an array.



* Visibility: **public**



#### Returns
* **array|null** - The BYMINUTE values

### getBySecond

    array|null tp\TouchPointWP\Utilities\Scheduling\Schedule::getBySecond()

Get the BYSECOND values as an array.



* Visibility: **public**



#### Returns
* **array|null** - The BYSECOND values
