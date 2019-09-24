Patch for Tizen circle-helper allows to force bezel rotation for element. Anyway not working with virtual-list

##### Install
1. copy `circle-helper-x.x.x.x.js` into your project
1. add link to main html file
```
<head>
<script type="text/javascript" src="js/circle-helper-x.x.x.x.js"></script>
</head>
```

#### Use
Two global methods:

- Force create scroller
`createScroller(e)`<br>
e - object with field target contains dom element<br>
Example:
```
createScroller({target : document.getElementById('mainPage')})
```

- Add page to ignore list avoid create scroller
```
addScrollerIgnorePage(id)
```
id - page name without #<br>
Example:<br>
```
addScrollerIgnorePage('mainPage')
```