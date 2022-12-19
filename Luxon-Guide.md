# Luxon: A Guide
Luxon is a JavaScript library for working with dates and times. It provides a simple, modern, and immutable API for manipulating dates and times in JavaScript.

Here is a guide on using Luxon:

Installation: To use Luxon in your project, you will need to install it via npm by running the following command: npm install luxon

Creating a Date Time object: To create a new DateTime object in Luxon, you can use the DateTime.from method, which accepts a variety of input formats such as a JavaScript Date object, a ISO 8601 string, or a Unix timestamp. Here is an example:

```javascript
const date = DateTime.fromISO('2022-12-17T09:30:00Z');
```

Formatting the date: Luxon provides several methods for formatting the date and time. For example, you can use the toFormat method to specify a custom format for the date and time:
```javascript
const formattedDate = date.toFormat('MM/dd/yyyy hh:mm a'); // "12/17/2022 09:30 AM"
```

Modifying the date: Luxon provides several methods for modifying the date and time. For example, you can use the plus method to add a duration to a DateTime object:
```javascript
const newDate = date.plus({ hours: 3, minutes: 30 });
```

Comparing dates: Luxon provides several methods for comparing dates. For example, you can use the isBefore method to check if a DateTime object is before another:
```javascript
const isBefore = date.isBefore(newDate); // false
```