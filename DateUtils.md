### Date parsing from strings

You can parse dates from strings easily and manipulate them:

``` java
String date = "2025-08-04 05:20:11.321";
Date actualDate = DateUtils.parseDate(date);
LocalDateTime localDate = DateUtils.parseLocalDateTime(date);
OffsetDateTime offsetDate = DateUtils.parseOffsetDateTime(date);

// You can convert back to formatted string
// All these return the same date as "2025-08-04 05:20:11.321"
String actualDateFormat = DateUtils.formatDateTime(actualDate);
String localDateFormat = DateUtils.formatDateTime(localDate);
String offsetDateFormat = DateUtils.formatDateTime(offsetDate);

// You can also manipulate Date objects
Date newDateYear = DateUtils.addYears(actualDate, 20);
Date newDateMonth = DateUtils.addMonths(actualDate, 5);
Date newDateDay = DateUtils.addDays(actualDate, 2);
Date newDateHour = DateUtils.addHours(actualDate, 2);

// You can also substract by passing negative numbers
Date newDateMin = DateUtils.addMinutes(actualDate, -5);
Date newDateSec = DateUtils.addSeconds(actualDate, -10);
Date newDateMilli = DateUtils.addMillis(actualDate, -500);

// You can obtain parts of Date as well
int year = DateUtils.getYear(actualDate);
int month = DateUtils.getMonth(actualDate);
int day = DateUtils.getDay(actualDate);

// You can also create Date objects easily
Date newDate = DateUtils.createDate(2025, 8, 5);

// You can also pass time
newDate = DateUtils.createDate(2025, 8, 5, 5, 20, 11, 321);
```