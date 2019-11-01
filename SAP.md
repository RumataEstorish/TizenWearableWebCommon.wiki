Wrapper around samsung accessory protocol. Android part codes I will add later. Utilizes connection, reconnection, sending data etc

#### Install
1. copy sap-x.x.x.x.js into your project
1. if you're using internet, copy GearHttp folder into your project
1. add links to your html:
```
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
receiveCallback - function(channelId, data). Channelid - channel number, data - custom data format<br>
<br>
then connect
```
sap.connect();
```
Returns promise. Can return following errors:
