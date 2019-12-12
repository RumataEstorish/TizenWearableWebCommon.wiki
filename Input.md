Draws input window and handles input from all watch generation. For Gear 2.0 it requires TypeGear app, for Gear S it draws rectangular window, for circle devices other shape :)

![](https://github.com/RumataEstorish/TizenWearableWebCommon/blob/master/screenshots/input.png)

### Install
* copy `input-x.x.x.x.js`, `inputStyleCircle.css`, `inputStyleSquare.css`, `tick.png`, `typeGear-x.x.x.js` into your project `/js/input` folder. It's important! And `utils-x.x.x.x.js` anywhere.
* add links to your main html
```
<script type="text/javascript" src="js/input/typeGear-x.x.x.js"></script>
<script type="text/javascript" src="js/input/input-x.x.x.x.js"></script>
<script type="text/javascript" src="js/utils-x.x.x.x.js"></script>
<link rel="stylesheet" type="text/css" href="js/input/inputStyleCircle.css">
<link rel="stylesheet" type="text/css" href="js/input/inputStyleSquare.css">
```
### Use
1. Get gear model like this:
```
var model = null;
tizen.systeminfo.getPropertyValue("BUILD", function(res) {
	model = res.model;
});
```
2. Create instance:
```
var input = new Input(model);
```
3. Open and handle input:
```
input.open('', 'Please, input text', KeyboardModes.NORMAL, function(txt) {
		alert('Input text: ' + txt);
		tau.changePage('#main');
	}, function() {
		alert('Input cancelled');
		tau.changePage('#main');
	}, function(e) {
		if (e === "Please, install TypeGear from store. It's free.") {
			alert('No typeGear installed');
		} else {
			alert(e);
		}
		
	});
```
Arguments:<br>
1. Preset text
2. Hint
3. Input mode. Can be KeyboardModes.NORMAL, KeyboardModes.SINGLE_LINE, KeyboardModes.PASSWORD not working. Normal mode is multi line input where enter on keyboard adds new line (Gear S always SINGLE_LINE due to some bugs), SINGLE_LINE is single line input text where enter closes input.
4. Callback for input text. Receives one argument - text
5. Callback when user cancelled input. No arguments
6. Callback on error. If user uses Gear 2 and have no TypeGear, error will be `Please, install TypeGear from store. It's free.`
<br>

You can also check if active page is input page like this:
```
if (Input.isInputPage === true){
// input page open
}
```

##### Priveleges
You should add this:
```
<tizen:privilege name="http://tizen.org/privilege/application.launch"/>
```

##### Other methods usage on your own risk!