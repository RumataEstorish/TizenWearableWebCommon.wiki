Add support for tap and hold feature for object.

#### Install
1. copy contextMenu-x.x.x.js into your project
1. add links to you html: 
```
<head> 
  <script type="text/javascript" src="js/contextMenu-x.x.x.js"></script> 
</head>
```

#### Create instance
```
new ContextMenu(myObject, onClick, onHold);
```
myObject - jquery object. Can be list item (li)<br>
onClick - callback when object is clicked. Receives myObject<br>
onHold - callback when object is tapped and holded. Receives myObject



