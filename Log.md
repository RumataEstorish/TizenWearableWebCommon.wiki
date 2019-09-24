Tiny wrapper around console. Just like android log syntax.

### Install
1. copy log-x.x.x.x.js into your project
1. add link to your main html:
```
<head> 
  <script type="text/javascript" src="js/log-x.x.x.x.js"></script>
</head>
```

### Use

#### Global properties:
```
Log.DEBUG
```
When set to true, debug log will be written. If set to false, no debug log.
```
Log.ITEM
```
Set DOM element to write log into
```
Log.FORCE_ERROR_ALERT
```
When set to true, error will be always alerted

#### Methods:
Debug
```
Log.debug(d)
Log.d(d)
```
Arguments:
d - debug data

Info
```
Log.info(i, al)
Log.i(i, al)
```
Arguments:
i - log data
al - if set, alert on info

Warn
```
Log.warn(w, al)
Log.w(w, al)
```
Arguments:
w - log data
al - if set, alert on warn

Error
```
Log.error(e, silent)
Log.e(e, silent)
```
Arguments:
e - log data
silent - if not set, alert on error