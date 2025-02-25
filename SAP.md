Wrapper around samsung accessory protocol. Android part codes can be seen in [GearHub](https://github.com/RumataEstorish/GearHub) [SAP module](https://github.com/RumataEstorish/GearHub/tree/main/sap). Utilizes connection, reconnection, sending data etc

#### Install
1. copy sap-x.x.x.x.js into your project
1. if you're using internet, copy GearHttp folder into your project
1. copy log-x.x.x.x.js into your project
1. add links to your html:
```
<script type="text/javascript" src="js/log-x.x.x.x.js"></script>
<script type="text/javascript" src="js/GearHttp/androidHttpRequest.js"></script>
<script type="text/javascript" src="js/GearHttp/requestHeader.js"></script>
<script type="text/javascript" src="js/GearHttp/androidRequestData.js"></script>
<script type="text/javascript" src="js/GearHttp/gearHttp-x.x.x.x.js"></script>
<script type="text/javascript" src="js/sap-x.x.x.x.js"></script>

```

#### Initialize

``` 
var sap = new SAP('providerName', receiveCallback);
```
providerName - name of agent. Currently not used<br>
receiveCallback - function(channelId, data). ChannelId - channel number, data sent from phone<br>
<br>
#### Connect to watch
```
// Set this flag to true, if you want to continue reconnect attempts until watch are connected to phone
sap.connectOnDeviceNotConnected = true;
sap.connect().then(function(){
   // Handle connected here
}, function(err){
  // Handle error here
});
```
Returns promise. Can return following errors:
```
// You should suggest user reboot device
SAP.ERRORS.INVALID_PEER_AGENT
// You should suggest user to connect watch to phone
SAP.ERRORS.DEVICE_NOT_CONNECTED
// You should suggest user to install host app
SAP.ERRORS.PEER_NOT_FOUND
```
Check connection:
```
if (sap.isConnected === true){
  // Your watch are connected
}
```
You can also check if device physically connected, but I won't recommend you relay on this (Tizen don't update it correctly):
```
if (sap.isDeviceAttached === true){
  // We have physically connected watch here
}
```
#### Send and receive data
Receive:
```
var sap = new SAP('providerName', function(channelId, data){
  // Receive data here
});
```
or
```
var sap = new SAP('providerName');
sap.onReceive = function(channelId, data){
  // Receive data here
};
```
or
```
// For multiple receivers
sap.receiveListeners.push(function(channelId, data){
// Receive data here
});
```
channelId - channel, where data comes from.<br>
data - data in your format, send from phone<br>
Close:
```
// If you don't need it anymore
sap.close();
```
Send:
```
sap.sendData(98, JSON.stringify('{yourData:value}')).then(function(){
  // Handle successful data transfer
}, function(err){
  // Handle error
});
```
98 - is channel number, which you want to use<br>
Note! If watch are not connected, then SAP will connect itself.<br>

#### Channels
You should describe channels like official guide recommends (f.e. [here](https://developer.samsung.com/galaxy-watch/develop/creating-your-first-app/web-companion/use-sap))<br>
But I have some reserved channels:
```
<serviceChannel id="97" dataRate="low" priority="high" reliability= "enable"/>
<serviceChannel id="98" dataRate="high" priority="high" reliability= "enable"/>
<serviceChannel id="99" dataRate="high" priority="high" reliability= "enable"/>
```
Channel 97 is optional. Using for location<br>
Channel 98 required for some system calls<br>
Channel 99 required for network calls<br>
Constants:
```
SAP.SERVICE_CHANNEL_ID
SAP.NETWORK_CHANNEL_ID
SAP.LOCATION_CHANNEL_ID
```
#### Special methods

Send open link on phone. You should handle it in your Android app.
```
sap.openLinkOnPhone(url);
```

#### Location
When you require location, we have two cases:
1. Watch support GPS
2. Watch not support GPS
Both cases are utilized with SAP:
```
sap.getLocation(forceAcuireFromPhone).then(function(position){
  // Handle position here
},
function(err){
  // Handle error here
  switch(err.code){
    case SAP.LOCATION_ERROR_CODES.POSITION_UNAVAILABLE:
       // suggest user turn GPS on
       break;
    case SAP.LOCATION_ERROR_CODES.PERMISSION_DENIED:
       // suggest user grant permission
       break;
    case SAP.LOCATION_ERROR_CODES.TIMEOUT:
       // suggest user get out of building and try again
       break;
    default:
       // nothing can be done here, I suppose
       alert(err.message);
       break;
  }
});
```
Position is following:
```
{
  	coords.latitude 	// The latitude as a decimal number (always returned)
	coords.longitude 	// The longitude as a decimal number (always returned)
	coords.accuracy 	// The accuracy of position (always returned)
	coords.altitude 	// The altitude in meters above the mean sea level (returned if available)
	coords.altitudeAccuracy 	// The altitude accuracy of position (returned if available)
	coords.heading 	// The heading as degrees clockwise from North (returned if available)
	coords.speed 	// The speed in meters per second (returned if available)
	timestamp // The date/time of the response (returned if available)
}
```
Don't forget to add privilege as described below and channel as described above.
<br>

#### Priveleges
You should add this:
```
// Mush have
<tizen:privilege name="http://developer.samsung.com/privilege/accessoryprotocol"/>
// For internet    
<tizen:privilege name="http://tizen.org/privilege/internet"/>
// For file transfer (including images from internet)
<tizen:privilege name="http://tizen.org/privilege/filesystem.read"/>
<tizen:privilege name="http://tizen.org/privilege/filesystem.write"/>
<tizen:privilege name="http://tizen.org/privilege/unlimitedstorage"/>
// For location
<tizen:privilege name="http://tizen.org/privilege/location"/>
```

#### File transfer
// TODO describe file transfer

#### Internet handle with GearHttp
In order to support older watch models, you shouldn't use XMLHttpRequest directly. Use instead:
```
var r = new GearHttp(sap, watchModel, forceSendTrafficThroughAndroid);
```
where:
1. sap - instance of SAP
2. watchModel - model of watch received from Tizen
```
 tizen.systeminfo.getPropertyValue("BUILD", function(res) {
		res.model;
 });
```
3. forceSendTrafficThroughAndroid - true when you should always pass traffic through android phone SAP codes<br>

then you can use in like normal XMLHttpRequest:
```
r.open('POST', 'https://google.com');
r.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
r.onreadystatechange = function(){

// handle here
// if no internet available you'll receive following:
  if (r.request.status === 0 && r.request.readyState === 4 && r.request.responseText === ''){
    alert('No internet');
  }
}

r.send('data=mydata');
```
#### Migration GearHttp v1.2 -> v1.3
Instead of 
```
new GearHttp(sap, forcePhone);
```
use
```
new GearHttp(sap, watchModel, forcePhone);
```