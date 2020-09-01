ActionMenu shows circular menu for circle devices and popup for rectangular.
![](https://github.com/RumataEstorish/TizenWearableWebCommon/blob/master/screenshots/actionMenu.png)
#### Install
1. copy actionMenu-x.x.x.x.js into your project
1. copy utils-x.x.x.x.js into your project
1. add links to you html: 
```
<head> 
  <script type="text/javascript" src="js/utils-x.x.x.x.js"></script>
  <script type="text/javascript" src="js/actionMenu-x.x.x.x.js"></script> 
</head>
```
#### Create instance
```
var actionMenu = new ActionMenu('actionMenuPageName', 'actionMenuName', itemsList);
```
actionMenuPageName - page name, which menu will create to draw itsels<br>
actionMenuName - name of menu component<br>
itemsList - array of items in following format:

#### Create menu items
```
[{name : 'unique name of menu item', title : 'display name', image : 'path to icon', onclick : function(){ alert('this will be fired on click')}]
```
#### Work with items
Get menu items:
- `actionMenu.menuItems` Array of menu items
- `actionMenu.getMenuItemByName`. Find menu item by name or undefined

Change items visibility:
- `actionMenu.showMenuItem('itemName');`
- `actionMenu.hideMenuItem('menuName');`
- `actionMenu.setMenuItemVisibility('menuName', true/false);`

#### Work with menu
- Check menu is opened:<br>
`actionMenu.isOpened`.<br> Returns true or false

- Open menu:<br>
`actionMenu.show();`

- Close menu:<br>
`actionMenu.close(function(){ alert('Fires when menu is closed');});`<br>
Argument: function which fires when action menu is closed. Optional.

#### Icons guide
The best option to create icon is to create 32x32 icon and make empty space around to make it 48x48. System will crop icon, but it would be visible good.

### NOTE!
- Always add check if menu isOpened to `tizenhwkey.back` processing event like this:
```
document.addEventListener('tizenhwkey', function(e){
  if (e.keyName === 'back'){
    if (actionMenu.isOpened === true){
      actionMenu.close();
      return;
    }
    //YOUR CODE
  }
}
```
- Use `lib\tau'wearable\theme\default\tau.circle-patch-0.0.0.1.min.css` from this project instead of system `tau.circle.min.css` to avoid display bug.

- Init menu on window.load event because it adds markup in code.

#### Known bugs:
When you open menu from page 'A', and menu item opens input (from this project), page 'A' would receive 'pagehide' and then 'pageshow' event when input opens.