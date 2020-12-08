Different methods, which can be helpful

### Install
1. copy utils-x.x.x.x.js into your project
1. add link to main html file:
```
<head>
  <script type="text/javascript" src="js/utils-x.x.x.x.js"></script>
</head>
```

### Use
#### Date time methods:
Date extensions:
```
isHour12()
```
Return true if 12 hour format, false if 24

```
getHoursConsiderAp()
```
Return 12 when AM/PM format and 24 when not AM/PM format

```
parseWithTimeZone(dateString)
```
Returns date in current timezone without convertion

```
toDisplayDateYear
```
Returns date in format dd.mm.yyyy and month with leading zero

```
toDisplayDateTimeYear
```
Returns date in format dd.mm.yyyy hh:MM, mm and MM with leading zero (AM/PM if set in system)

```
toDateInputValue
```
Date for filling date input box

```
toDisplayDateTime
```
Date and time for display without year. Returns dd.mm hh:MM with leading zero  (AM/PM if set in system)

```
toDisplayTime
```
Time for display without seconds. Returns hh:mm with leading zero  (AM/PM if set in system)

```
toDisplayDate
```
Date for display without year. Returns dd.mm with leading zero

```
toYYYYMMDD
```
Returns date in YYYY-MM-DD format

```
toYYYYMMDDTHHMM
```
Returns date in YYYY-MM-DDThh:mm format

```
toYYYYMMDDTHHMMSS
```
Returns date in YYYY-MM-DDThh:mm:ss format

TZDate extensions:
```
isHour12()
```
Return true if 12 hour format, false if 24

```
getHoursConsiderAp()
```
Return 12 when AM/PM format and 24 when not AM/PM format

```
parseWithTimeZone(dateString)
```
Returns date in current timezone without convertion

```
toDisplayDateYear
```
Returns date in format dd.mm.yyyy and month with leading zero

```
toDisplayDateTimeYear
```
Returns date in format dd.mm.yyyy hh:MM, mm and MM with leading zero  (AM/PM if set in system)

```
toDisplayTime
```
Returns date in hh:mm with leading zero  (AM/PM if set in system)

```
toDisplayDate
```
Returns date in dd.mm with leading zero

```
toYYYYMMDD
```
Returns date in YYYY-MM-DD format

```
toYYYYMMDDTHHMM
```
Returns date in YYYY-MM-DDThh:mm format

```
toYYYYMMDDTHHMMSS
```
Returns date in YYYY-MM-DDThh:mm:ss format

```
toDisplayDateTime
```
Returns date in format DD.MM hh:mm with leading zero.

#### Other methods:
Try parse int from string
```
Utils.tryParseInt(str, defaultValue)
```
str - string to parse
defaultValue - returns defaultValue, when string cannot be parsed

Get file name without extension from path
```
Utils.getFileNameWithoutExtension(fileName)
```

Get file name with extension from path
```
Utils.getFileName(fileName)
```

Get file extension from path
```
Utils.getFileExtension(fname)
```

Generate random UUID
```
Utils.generateUUID
```

Append html to div where cursor is
```
Utils.appendHtmlAtCaret(html, selectPastedContent)
```
html - html should be appended
selectPastedContent - if set to true, new content will be selected

Get random integer between min and max
```
Utils.getRandomInt(min, max)
```

Get gear version from model. Method not updated since GearS3 because no need and hard to find models codenames list
```
Utils.getGearVersion(model)
```
Returns enum GearModel.

Check if GearS+. Method is absolete, better check tau.support.shape.circle
```
Utils.isNewGear(model)
```

Get active page name
```
Utils.getActivePage
```
Returns currently active page name without #

Convert bytes to size (kb,mb etc) in English locale
```
Utils.bytesToSize(bytes)
```

Check if object is string
```
Utils.isString(object)
```

Dynamic sort array with property set
```
Utils.dynamicSort(property)
```
Example:
```
var People = [ {Name: "Name", Surname: "Surname"}, {Name:"AAA", Surname:"ZZZ"}, {Name: "Name", Surname: "AAA"} ]; People.sort(dynamicSort("Name")); 
People.sort(dynamicSort("Surname"));
People.sort(dynamicSort("-Surname"));
```

Dynamic sort multiple properties
```
Utils.dynamcSortMultiple
```
Example:
```
var array = [{name: 'A', date: 11}, {name: 'B', date: 12}];
array.sort(Utils.dynamicSortMultiple('date', '-name'))
```

String extension - starts with string:
```
startsWith(str)
```
Returns true or false

String to boolean
```
Utils.stringToBoolean(val, defaultVal)
```
Converts string to boolean or returns defaultValue

Get mime of file name
```
Utils.getMime(fileName)
```

Get hash code
```
Utils.hashCode(string)
```

Compare path regarding / or \. Returns true of false
```
Utils.comparePath(path1, path2)
```