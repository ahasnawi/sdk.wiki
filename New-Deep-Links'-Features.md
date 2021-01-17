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
getDeeplink : function(deeplinkId, callback) {
            buildfire.getContext(function(err, context) {
                if(err) return callback(err, null);
                if(context && context.instanceId) {
                    var searchOptions = {
                        filter : {
                            "_buildfire.index.string1" : context.instanceId,
                            "_buildfire.index.array1.string1" : deeplinkId
                        }
                    };
                    buildfire.appData.search(searchOptions, '$$deeplinks', function(err, result) {
                        if(err) return callback(err, null);
                        if(result) { 
                            callback(null, result[0]);
                        } else {
                            callback(null, null);
                        }
                    })  
                } else {
                    callback('no context', null);
                }
            })
        },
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
registerDeeplink : function(options, callback) {
            if(!options) {
                return callback('Missing options parameter', null);
            };
            if(!options.id)  {
                return callback('Missing deeplink id',null);
            }
            if(!options.name) {
                return callback('Missing deeplink name', null);
            };
            if(!options.deeplinkData) {
                return callback('Missing deeplink deeplinkData', null);
            };

            buildfire.getContext((err, context) => {
                if(err) {
                    callback(err, null);
                } else {
                    if(context && context.instanceId && context.pluginId) {
                        let deeplinkItem = {
                            name: options.name,
                            deeplinkId: options.id,
                            imageUrl: options.imageUrl,
                            deeplinkData: options.deeplinkData,
                            actionTextLabel: options.actionTextLabel,
                            hideActionText: options.hideActionText,
                            pluginInstanceId: context.instanceId,
                            pluginTypeId: context.pluginId,
                            _buildfire : {
                                index : {
                                    string1: context.instanceId,
                                    text: options.name,,
                                    array1: [{string1: options.id}]
                                }
                            }
                        };

                        this.getDeeplink(options.id, function(err, result) {
                            if(err) return callback(err, null);
                            if(result) {
                                buildfire.appData.update(result.id, deeplinkItem, '$$deeplinks', callback);
                            } else {
                                buildfire.appData.insert(deeplinkItem, '$$deeplinks', false, callback);
                            }
                        });
                    } else {
                        callback('no context', null);
                    }
                }
            });
      }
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
getAllDeeplinks : function(options, callback) {
            options = options || {};
            buildfire.getContext(function(err, context) {
                if(err) {
                    callback(err, null);
                } else {
                    if(context && context.instanceId) {
                        var searchOptions = {
                            pageSize : options.pageSize,
                            filter: {
                                "_buildfire.index.string1" : context.instanceId
                            }
                        }
                        buildfire.appData.search(searchOptions, '$$deeplinks', callback);
                    } else {
                        callback('no context', null);
                    }
                }
            })
      }
```

### `buildfire.deeplink.unregisterDeeplink(deeplinkId, callback)`

this function is to delete or unregister a deeplink from the appData
* _Arguments:_
1. **deeplinkId**: The ID of the deeplink record
1. **callback**: the function that will be executed after the deletion is done

#### example
```
unregisterDeeplink : function(deeplinkId, callback) {
         this.getDeeplink(deeplinkId, function(err, result) {
                if(err) return callback(err, null);
                if(result) {
                    buildfire.appData.delete(result.id, '$$deeplinks', callback);
                } else {
                    callback('no result found for this deeplink id', null);
                }
            })
     }
```