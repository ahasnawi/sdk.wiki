# `buildfire.deeplink`

This is an object within the `buildfire` singleton that is responsible for receiving deep link data and compiling deep links for use.

## What is a deep link?
a deep link is similar to a URL you use on the web. However, it has two major distinctions. 
* the protocol is different the your standard http:// or https://
* and it doesn't trigger your browser to open up a page

It relies on applications installed on your device that assumes the responsibility of handing that custom protocol/schema. In this case, it would be your app. With a deep link and the app installed you can not only open the app with the link... you can drill down to a particular plugin. That functionality is taken care of by the BuildFire framework.

There are some times where you would want to drill down even further into a plugin. This is where the custom development comes in



## Methods

### `buildfire.deeplink.getDeeplink(deeplinkId, callback)`

this function is to get a deeplink by the id, which developer provides
* _Arguments:_
1. **deeplinkId**: The ID of the deeplink record
1. **callback**: the function that will be executed after the process is done

#### example
```
buildfire.deeplink.getDeeplink(deeplinkId, function(err, result) {
  if(err) return console.log(err);
  if(result) {
    console.log('RESULT', result);
  } else {
    console.log('NO RESULTS');
  }
});
```

### `buildfire.deeplink.registerDeeplink(options, callback)`

this function is to register a deeplink into the appData
* _Arguments:_
1. **options**: This object will hold the id, name, deeplinkData, imageUrl, actionTextLabel, and hideActionText properties of the deeplink
1. **callback**: the function that will be executed when the insertion is finished


* Values that will be saved in the deeplink's object are:
1. **name**:  the name of the deeplink
1. **deeplinkId**:  The ID of the deeplink record
1. **imageUrl**: _[optional]_
1. **deeplinkData**:  the deeplinkData that will be sent when this deeplink is used
1. **actionTextLabel**: _[optional]_
1. **hideActionText**: _[optional]_
1. **pluginInstanceId** :  the current plugin instanceId
1. **pluginTypeId**: the id that describes the type of the current plugin

* The indexing data will be : 
1. **string1**: The instanceId of the current plugin is saved here
1. **text**: We might use this in the CP side searching
1. **array1**: This array will hold the ID the developer inserts in (deeplinkId), to make accessing a specific deeplink easier

* In this function, we will first look if the deeplink we want to register already exists; so if it exists, it will be updated, otherwise this function will insert a new one

#### example
```
const options = {
  name: "Deep link name", 
  deeplinkData: {val: "Deep link data"}, // it is not a must to be an object as this example
  id: "Deeplink Id", 
  actionTextLabel: "Action text label", 
  imageUrl: "imageUrl", 
  hideActionText: true //boolean
};

buildfire.deeplink.registerDeeplink(options, (err, result) => {
  if(err) return console.log(err);
  console.log('INSERTED/UPDATED DEEPLINK', result);
})
```

### `buildfire.deeplink.getAllDeeplinks(options, callback)`

this function is to get all the deeplinks from the appData according to the pluginInstanceId

* _Arguments:_
1. **options**: This object will hold the data that will be used to search
1. **callback**: The function that will be executed when the search process is done

* This function will search for deeplinks by a combination of:
1. **the "$$deeplinks" tag**
1. **filtering by the pluginInstanceId**

#### example
```
buildfire.deeplink.getAllDeeplinks({}, (err, res) => {
  if(err) return console.log(err);
  if(res) {
    console.log(res);
  }
});
```

### `buildfire.deeplink.unregisterDeeplink(deeplinkId, callback)`

this function is to delete or unregister a deeplink from the appData
* _Arguments:_
1. **deeplinkId**: The ID of the deeplink record
1. **callback**: the function that will be executed after the deletion is done

#### example
```
buildfire.deeplink.unregisterDeeplink(deeplinkId, (err, result) => {
  if(err) return console.log(err);
  console.log('DELETED DEEPLINK', result);
});
```

### `buildfire.deeplink.setData(obj, options, callback)` 
this takes in an object and compiles a deep link with your needed data so that the user may use the link to send others directly into the widget and pass your needed data to your widget so you can use `buildfire.deeplink.getData(callback)` to retrieve your data and do whatever you need with it. This is ONLY used in the Controller. 
`Note: options are not used for the time being you can send it as null`
#### example
```
buildfire.deeplink.setData({myWidgetData : 'data'} , null , function(err,result) {
alert(result);//The result will be like the following : appdc3app://plugin/ba4139dd-09c6-4121-aa4a-c72570af07fc-9997799406344?dld=%7B%22myWidgetData%22%3A%22data%22%7D
});
```
### `buildfire.deeplink.getData(callback)` 
this takes in a callback function that you can call to retrieve your deeplink data if the app gets triggered from deeplink Url. This is ONLY used in the widget. Use the `data` to help you navigate deeply into your widget. `data` will be of type `object`
#### example
```
buildfire.deeplink.getData(function(data){
    if(data) alert('deep link data: ' + data);// in case we used the above example to set the deep link data , the object will be : {myWidgetData : 'data'}
});
```
### `buildfire.deeplink.template.get(callback)` 
this will return the deep link URL for your plugin with the attached Deep Link Data from your side which you've already attach with `buildfire.deeplink.setData(obj,callback)`  
#### example
```
buildfire.deeplink.template.get(function(err,result) {
alert(JSON.stringify(result)); 
// in case we used the above example to set the data 
// the result will be : appdc3app://plugin/ba4139dd-09c6-4121-aa4a-c72570af07fc-9997799406344?dld=%7B%22myWidgetData%22%3A%22data%22%7D 
// if there is no deep link data it will be : appdc3app://plugin/ba4139dd-09c6-4121-aa4a-c72570af07fc-9997799406344
});
```
### `buildfire.deeplink.createLink(obj)` **obsolete**
this takes in an object or string and compiles a deep link so that the user may use the link to send others directly into the widget subsection
**(obsolete) use buildfire.template.get instead** 
#### example
```
alert ( buildfire.deeplink.createLink('section:7') );
```
## To Learn about sharing a deep link outside of your app
see https://github.com/BuildFire/sdk/wiki/Share-Links-and-Deep-Linking


















## Overview
In the SDK, we need to provide functions to **register**, **retrieve**, and **unregister** deeplinks to support actions between plugins.



## Description
In the plugin, the developer can register many deeplinks in the **appData** to make it **exposed** to other plugins, and when one of the plugins is clicked in the deeplinks section in the **CP**, all the deeplinks related to this specific plugin will be retrieved by this plugin's id.

* We will use **appData** as a storage to make the data shareable between all plugins

* These values will be saved in the appData using the tag **$$deeplinks**




## Methods
### `buildfire.deeplink.getDeeplink(deeplinkId, callback)`

this function is to get a deeplink by the id, which developer provides
* _Arguments:_
1. **deeplinkId**: The ID of the deeplink record
1. **callback**: the function that will be executed after the process is done

#### example
```
buildfire.deeplink.getDeeplink(deeplinkId, function(err, result) {
  if(err) return console.log(err);
  if(result) {
    console.log('RESULT', result);
  } else {
    console.log('NO RESULTS');
  }
});
```

### `buildfire.deeplink.registerDeeplink(options, callback)`

this function is to register a deeplink into the appData
* _Arguments:_
1. **options**: This object will hold the id, name, deeplinkData, imageUrl, actionTextLabel, and hideActionText properties of the deeplink
1. **callback**: the function that will be executed when the insertion is finished


* Values that will be saved in the deeplink's object are:
1. **name**:  the name of the deeplink
1. **deeplinkId**:  The ID of the deeplink record
1. **imageUrl**: _[optional]_
1. **deeplinkData**:  the deeplinkData that will be sent when this deeplink is used
1. **actionTextLabel**: _[optional]_
1. **hideActionText**: _[optional]_
1. **pluginInstanceId** :  the current plugin instanceId
1. **pluginTypeId**: the id that describes the type of the current plugin

* The indexing data will be : 
1. **string1**: The instanceId of the current plugin is saved here
1. **text**: We might use this in the CP side searching
1. **array1**: This array will hold the ID the developer inserts in (deeplinkId), to make accessing a specific deeplink easier

* In this function, we will first look if the deeplink we want to register already exists; so if it exists, it will be updated, otherwise this function will insert a new one

#### example
```
const options = {
  name: "Deep link name", 
  deeplinkData: {val: "Deep link data"}, // it is not a must to be an object as this example
  id: "Deeplink Id", 
  actionTextLabel: "Action text label", 
  imageUrl: "imageUrl", 
  hideActionText: true //boolean
};

buildfire.deeplink.registerDeeplink(options, (err, result) => {
  if(err) return console.log(err);
  console.log('INSERTED/UPDATED DEEPLINK', result);
})
```

### `buildfire.deeplink.getAllDeeplinks(options, callback)`

this function is to get all the deeplinks from the appData according to the pluginInstanceId

* _Arguments:_
1. **options**: This object will hold the data that will be used to search
1. **callback**: The function that will be executed when the search process is done

* This function will search for deeplinks by a combination of:
1. **the "$$deeplinks" tag**
1. **filtering by the pluginInstanceId**

#### example
```
buildfire.deeplink.getAllDeeplinks({}, (err, res) => {
  if(err) return console.log(err);
  if(res) {
    console.log(res);
  }
});
```

### `buildfire.deeplink.unregisterDeeplink(deeplinkId, callback)`

this function is to delete or unregister a deeplink from the appData
* _Arguments:_
1. **deeplinkId**: The ID of the deeplink record
1. **callback**: the function that will be executed after the deletion is done

#### example
```
buildfire.deeplink.unregisterDeeplink(deeplinkId, (err, result) => {
  if(err) return console.log(err);
  console.log('DELETED DEEPLINK', result);
});
```