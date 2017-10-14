Glad's Date class allows you to create different instances to use for different timezone offsets. To use Glad's Date class you'll need to install moment. `npm install moment --save`

For each example below assume these variables are created.

```
let moment  = require('moment');
let utcDate = new Glad.Date(moment);
let pstDate = new Glad.Date(moment, -8);
```
When creating an inistance of Glad.Date, the first argument is moment, and the 2nd is the offset to use. All methods return a Javascript Date Object.

Also assume that the current Date is January 1st 1970 12:00am

- monthsFromNow
	```
    utcDate.monthsFromNow(1)  => 1970-02-01T00:00:00.000Z
    utcDate.monthsFromNow(12) => 1971-01-01T00:00:00.000Z
    utcDate.monthsFromNow(24) => 1972-01-01T00:00:00.000Z
	```


- weeksFromNow

  ```
    utcDate.weeksFromNow(1) => 1970-01-08T00:00:00.000Z
 	```

- daysFromNow

	```
  utcDate.daysFromNow(1) => 1970-01-02T00:00:00.000Z
  utcDate.daysFromNow(10) => 1970-01-11T00:00:00.000Z
  ```


- hoursFromNow

    ```
    utcDate.hoursFromNow(1) => 1970-01-01T01:00:00.000Z')
    ```

- minutesFromNow

	```
  utcDate.minutesFromNow(1) => 1970-01-01T00:01:00.000Z
  utcDate.minutesFromNow(14) => 1970-01-01T00:14:00.000Z
  ```

- secondsFromNow

	```
  utcDate.secondsFromNow(1)  => 1970-01-01T00:00:01.000Z
  utcDate.secondsFromNow(10) => 1970-01-01T00:00:10.000Z
  utcDate.secondsFromNow(61) => 1970-01-01T00:01:01.000Z
  ```

- startOfSecond

  Supply a Date Object and this will return a new date object with milliseconds zeroed out.


- startOfMinute

	Supply a Date Object and this will return a new date object with milliseconds and seconds zeroed out.

- startOfHour

	Supply a Date Object and this will return a new date object with milliseconds, seconds and minutes zeroed out.

- startOfDay

	Supply a Date Object and this will return a new date object with milliseconds, seconds, minutes, and hours zeroed out.



- startOfWeek

  Supply a Date Object and this will return a new date object set to the beginning of the week that the supplied date landed in.
	```
    let testDate = utcDate.daysFromNow(22);
    let startOfWeek = utcDate.startOfWeek(testDate);
    startOfWeek.toISOString() => 1970-01-18T00:00:00.000Z
  ```

- startOfMonth

  Supply a Date Object and this will return a new date object set to the beginning of the month that the supplied date landed in.
	```
    let testDate = utcDate.daysFromNow(22);
    utcDate.startOfMonth(testDate) => 1970-01-01T00:00:00.000Z
  ```

- startOfQuarter

  Supply a Date Object and this will return a new date object set to the beginning of the quarter that the supplied date landed in.

	```
    let testDate = utcDate.daysFromNow(2);
    utcDate.startOfQuarter(testDate) => 1970-01-01T00:00:00.000Z
	```

  ```
    let testDate = utcDate.daysFromNow(100);
    utcDate.startOfQuarter(testDate) => 1970-04-01T00:00:00.000Z
  ```

  ```
    let testDate = utcDate.daysFromNow(270);
    utcDate.startOfQuarter(testDate) => 1970-07-01T00:00:00.000Z
  ```

  ```
    let testDate = utcDate.daysFromNow(300);
    utcDate.startOfQuarter(testDate) => 1970-10-01T00:00:00.000Z
  ```

- startOfYear

  Supply a Date Object and this will return a new date object set to the beginning of the year that the supplied date landed in.

	```
    let testDate = utcDate.daysFromNow(300);
    utcDate.startOfYear(testDate) => 1970-01-01T00:00:00.000Z
	```

  ```
    let testDate = utcDate.daysFromNow(366);
    utcDate.startOfYear(testDate) => 1971-01-01T00:00:00.000Z
  ```