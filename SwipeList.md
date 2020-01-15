Tiny wrapper around system swipe list

![SwipeList left](https://github.com/RumataEstorish/TizenWearableWebCommon/blob/master/screenshots/swipeListLeft.png)
![SwipeList right](https://github.com/RumataEstorish/TizenWearableWebCommon/blob/master/screenshots/swipeListRight.png)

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
.ui-swipelist-left .ui-swipelist-icon {
  -webkit-mask-image: url('../images/checkmark.png');
  -moz-mask-image:  url('../images/checkmark.png');
  -ms-mask-image:  url('../images/checkmark.png');
  -o-mask-image:  url('../images/checkmark.png');
}

.ui-swipelist-right .ui-swipelist-icon {
  -webkit-mask-image: url('../images/schedule.png');
  -moz-mask-image:  url('../images/schedule.png');
  -ms-mask-image:  url('../images/schedule.png');
  -o-mask-image:  url('../images/schedule.png');
}

```
in url parameter specify your own images

4. create images
<br>
I'm using 64x90 blank space with white image 33x33 inside. In other words 33x33 image and add transparent space around until total image 64x90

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