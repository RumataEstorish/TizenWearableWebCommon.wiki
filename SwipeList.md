### Install
1. Copy `swipeList-x.x.x.x.js` into your project
2. add link to main html file:
```
<head>
  <script type="text/javascript" src="js/swipeList-x.x.x.js"></script>
</head>
```

### Setup UI
1. add class `ui-listview` and `ui-swipelist-list` to ul
```
<ul class="ui-listview ui-swipelist-list">
```
2. add div for swipes under ul (inside one div probably `<div class="ui-content">)`:
```
<div class="ui-swipelist">
   <div class="ui-swipelist-left">
	<div class="ui-swipelist-icon"></div>
	<div class="ui-swipelist-text">Swipe left title<div>
   </div>
   <div class="ui-swipelist-right">
	<div class="ui-swipelist-icon"></div>
	<div class="ui-swipelist-text">Swipe right title</div>
   </div>
</div>
```
3. set styles in your `style.css`
```
// TODO style here
```

4. create images
```
// TODO images sizes and colors here
```
### Usage
```
new SwipeList(pageNameWithList, function(evt){ 
// evt.target.id - for list item id
},
function(evt){
// evt.target.id - for list item id
}
```
pageNameWithList - name of page where list is placed
<br>
first function - event when swipe left done. Evt - javascript event args
<br>
second function - event when swipe right done. Evt - javascript event args