Tiny wrapper around system toast

![](https://github.com/RumataEstorish/TizenWearableWebCommon/blob/master/screenshots/toastMessage.png)

#### Install
1. copy `toastMessage-x.x.x.js` into your project
1. add link to main html file:
```
<head>
  <script type="text/javascript" src="js/toastMessage-x.x.x.js"></script>
</head>
```

#### Create instance
```
var toastMessage = new ToastMessage('popupToast', 'popupToastContent');
```
popupToast - unique name of toast element<br>
popupToastContent - unique name of toast content element<br>
<br>
Elements are added to document automatically.

#### Use
- Show:
```
toastMessage.show('MESSAGE TEXT', 100)
```
Arguments:<br>
text which will be displayed<br>
delay before toast shows. Optional<br>

- Close:
```
toastMessage.close()
```
Also toastMessage will be closed after 2000ms automatically