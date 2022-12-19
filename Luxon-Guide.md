# Luxon: A Guide
Luxon is a JavaScript library for working with dates and times. It provides a simple, immutable interface for creating, parsing, manipulating, and formatting dates and times. Here is a guide on how to use Luxon:

## Installation
To use Luxon in your project, you can install it via npm by running the following command:

```javascript
npm install luxon
```
You can also include Luxon in your project by adding the following script tag to your HTML file:

```javascript
<script src="https://unpkg.com/luxon@latest/build/global/luxon.js"></script>
```
## Working with Date Time Objects

### Creating Dates and Times
There are several ways to create dates and times using Luxon. You can create a new date or time by calling the DateTime constructor and passing in a date string or an object with the date and time information.

For example, to create a date and time for January 1, 2022 at 12:00 PM, you can use the following code:

```javascript
const date = DateTime.fromISO("2022-01-01T12:00:00");
You can also create a date and time by passing an object with the year, month, and day information:
```

```javascript
const date = DateTime.fromObject({ year: 2022, month: 1, day: 1 });
```
### Parsing Dates and Times
Luxon provides several methods for parsing date and time strings. You can use the fromFormat method to parse a date and time string using a custom format string.

For example, to parse a date and time string in the format "01/01/2022 12:00 PM", you can use the following code:

```javascript
const date = DateTime.fromFormat("01/01/2022 12:00 PM", "MM/dd/yyyy hh:mm a");
```
Luxon also provides several methods for parsing common date and time formats, such as ISO 8601 and RFC 2822. For example, to parse an ISO 8601 date and time string, you can use the fromISO method:

```javascript
const date = DateTime.fromISO("2022-01-01T12:00:00");
```
### Manipulating Dates and Times
Luxon provides several methods for manipulating dates and times. You can use the plus method to add a duration to a date and time, and the minus method to subtract a duration.

For example, to add one month to a date and time, you can use the following code:

```javascript
const date = DateTime.fromISO("2022-01-01T12:00:00");
const newDate = date.plus({ months: 1 });
```
You can also use the set method to set specific parts of a date and time, such as the year, month, or day.

For example, to set the year of a date and time to 2023, you can use the following code:

```javascript
const date = DateTime.fromISO("2022-01-01T12:00:00");
const newDate = date.set({ year: 2023 });
```
### Formatting Dates and Times
Luxon provides several methods for formatting dates and times as strings. You can use the toFormat method to format a
date and time using a custom format string. The format string uses special characters to represent different parts of the date and time, such as the year, month, and day.

For example, to format a date and time as "January 1, 2022", you can use the following code:

```javascript
const date = DateTime.fromISO("2022-01-01T12:00:00");
const formattedDate = date.toFormat("LLLL d, yyyy"); // "January 1, 2022"
```
Luxon also provides several methods for formatting dates and times in common formats, such as ISO 8601 and RFC 2822. For example, to format a date and time in the ISO 8601 format, you can use the toISO method:

```javascript
const date = DateTime.fromISO("2022-01-01T12:00:00");
const isoDate = date.toISO(); // "2022-01-01T12:00:00.000Z"
```
## Working with Durations
Luxon also provides a Duration class for working with durations, such as days, hours, minutes, and seconds. You can create a duration by calling the Duration constructor and passing in an object with the duration information.

For example, to create a duration of one hour and 30 minutes, you can use the following code:

```javascript
const duration = Duration.fromObject({ hours: 1, minutes: 30 });
```
You can also use the plus and minus methods to add or subtract durations. For example, to add one hour to a duration, you can use the following code:

```javascript
const duration = Duration.fromObject({ hours: 1 });
const newDuration = duration.plus({ hours: 1 });
```
You can use the toFormat method to format a duration as a string, similar to how you can format dates and times. For example, to format a duration as "1 hour and 30 minutes", you can use the following code:

```javascript
const duration = Duration.fromObject({ hours: 1, minutes: 30 });
const formattedDuration = duration.toFormat("h [hours] m [minutes]"); // "1 hours 30 minutes"
```
I hope this guide has been helpful in getting started with Luxon. For more information, you can refer to the Luxon documentation at https://moment.github.io/luxon/.