# Lightstreamer Web Client Changelog

## 10.0.0-alpha.1 (unreleased)
*Compatible with Lightstreamer Server since 8.0.0-alpha1.*<br/>
*Compatible with Chrome 72+*<br/>
*Compatible with Firefox 65+*<br/>
*Compatible with Edge 80+*<br/>
*Compatible with Opera 58+*<br/>
*Compatible with Safari 12.1+*<br/>
*Not compatible with code developed with the previous version.*<br/>
*Requires a Metadata Adapter based on the v9+ Java In-Process Adapter SDK. A pre-v9 Metadata Adapter requires `support_LiteralBased_subscriptions` to be enabled for that adapter (see compatibility notes below).*<br/>
*Made available on ...*

**Changed (breaking):** Removed Item Group and Field Schema support, including `setItemGroup`, `getItemGroup`, `setFieldSchema`, and `getFieldSchema` from `Subscription` and `MpnSubscription`, and `setCommandSecondLevelFieldSchema` and `getCommandSecondLevelFieldSchema` from `Subscription`. Migrate to explicit lists through the constructors or `setItems`, `setFields`, and `setCommandSecondLevelFields`. Item and field lists must be configured before subscribing or activating MPN subscriptions; constructing an initially unconfigured subscription remains supported.

**New:** Ordinary subscriptions accept any non-empty item or field name, including COMMAND second-level fields and item names derived from COMMAND keys. MPN item and field names must be non-empty and cannot contain a literal space (U+0020); other whitespace, numeric-only names, reserved characters, and Unicode remain allowed.

**New:** Added Data Adapter and Metadata Adapter health notifications through `ClientListener.onDataAdapterStateChange(state, dataAdapterName)` and `ClientListener.onMetadataAdapterStateChange(state)`.

**New:** Added support for `STALE` and `RESUME` item notifications through `SubscriptionListener.onItemStale` and `SubscriptionListener.onItemResume`.

**Changed (breaking):** Replaced the three-argument loss callback with `onItemLostUpdates(itemName, itemPos, lostUpdates, isOverflow)`. `isOverflow` is true for Server buffer overflow (`OV`) and false for Data Adapter loss (`LOST`); `lostUpdates` is -1 when the count is unavailable.

Second-level COMMAND stale, resume, and loss notifications are ignored. Second-level Server overflow continues through the unchanged `onCommandSecondLevelItemLostUpdates(lostUpdates, key)` callback.

**New:** Added support for session creation error `12`, reported through `ClientListener.onServerError` when the Metadata Adapter uses the pre-v9 Java In-Process Adapter SDK and does not support explicit-list subscriptions. The `support_LiteralBased_subscriptions` setting can restore compatibility subject to its documented conditions; this setting applies to the individual Adapter.

**New:** Documented subscription errors reported through `SubscriptionListener.onSubscriptionError` with v9+ Data Adapters:

- `6`: The subscription request cannot be evaluated because the Data Adapter is disabled.
- `63`: The Data Adapter refused the subscription.
- `64`: The Data Adapter threw an unchecked exception while managing the subscription request.

**Changed (breaking):** `LightstreamerClient.subscribeMpn` now takes only the MPN subscription. Remove the boolean argument from existing calls. All MPN subscriptions are coalescing; passing `false` has no replacement.

**New:** Added `MpnSubscriptionListener.onModification` to notify listeners when an MPN subscription is successfully modified. Added `MpnDeviceListener.onMultipleUnsubscriptions` and `MpnDeviceListener.onMultipleUnsubscriptionsError(errorCode, errorMessage)` to report the success or failure of a bulk MPN unsubscription request.


## 9.2.3
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*Compatible with Chrome 72+*<br/>
*Compatible with Firefox 65+*<br/>
*Compatible with Edge 80+*<br/>
*Compatible with Opera 58+*<br/>
*Compatible with Safari 12.1+*<br/>
*Compatible with code developed using the previous version*<br/>
*Made available on 25 Feb 2025*

**Fixed:** The `StatusWidget` displayed an incorrect label, showing a number instead of "Disconnected" when the client was disconnected.


## 9.2.2
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*Compatible with Chrome 72+*<br/>
*Compatible with Firefox 65+*<br/>
*Compatible with Edge 80+*<br/>
*Compatible with Opera 58+*<br/>
*Compatible with Safari 12.1+*<br/>
*Compatible with code developed using the previous version*<br/>
*Made available on 31 Jan 2025*

Changed HTTP `Content-Type` header to use `text/plain` instead of `application/x-www-form-urlencoded`.

**Fixed:** Resolved an issue where specific UTF-8 encoded byte sequences, particularly those containing the code point 0, led to empty or incomplete field values. This bug impacted the `ItemUpdate.getValue` method and other `ItemUpdate` methods.


## 9.2.1
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*Compatible with code developed using the previous version.*<br/>
*Made available on 29 Oct 2024*

Fixed the methods `LightstreamerClient.getMpnSubscriptions` and `LightstreamerClient.findMpnSubscription` which, under certain situations,
could fail to return the so-called Server MpnSubscriptions, i.e. those subscriptions that are created during a different session from the one in which the two methods are called.


## 9.2.0
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*May not be compatible with code developed using the previous version.*<br/>
*Made available on 16 Feb 2024*

Fixed the responsiveness issues caused by the [throttling of timers](https://developer.chrome.com/blog/timer-throttling-in-chrome-88) in background tabs by creating a web worker and setting the timers only there.

Added event listeners for freeze and resume events to perform necessary cleanup according to the Page Lifecycle API [guidelines](https://developer.chrome.com/docs/web-platform/page-lifecycle-api).

Changed the behavior of the listener `ClientListener.onPropertyChange` to be called whenever the value of a property is changed by the server or by the user through a property setter.


## 9.1.1
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*Compatible with code developed using the previous version.*<br/>
*Made available on 31 Jan 2024*

Fixed a bug that could prevent the `onSubscriptionsUpdated` event of `MpnDeviceListener` from firing when the `unsubscribeMpnSubscriptions` method of `LightstreamerClient` was invoked while registering an `MpnDevice`.


## 9.1.0
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*Compatible with code developed using the previous version.*<br/>
*Made available on 19 Dec 2023*

Improved the client's performance to handle more server updates per second.

Fixed the issue with the `MpnSubscription` constructor that caused incorrect handling of `MpnSubscription` or `Subscription` arguments.


## 9.0.0
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*Not compatible with code developed using the previous version.*<br/>
*Made available on 10 Jul 2023* 

Added a second argument to the listener `ClientMessageListener.onProcessed` carrying the response, from the Metadata Adapter of a Lightstreamer Server, to a message sent by the Client through the method `LightstreamerClient.sendMessage`.

Added this check: when a `Subscription` is configured by means of an ItemList or a FieldList, the client checks that the number of items and fields returned by the server coincides with the number of elements in the ItemList and the FieldList, and if the numbers are different, the client deletes the subscription and fires the listener `SubscriptionListener.onSubscriptionError` with the error code 61.

Changed the behavior of the method `ItemUpdate.forEachChangedField` when `ItemUpdate` refers to the first server update (possibly the snapshot): the iterator function passed to the method is invoked on every field, while previously it was invoked only on non-null fields. 


## 9.0.0-beta.6
*Compatible with Lightstreamer Server since 7.3.2*<br/>
*Not compatible with code developed using the previous version.*<br/>
*Made available on 22 Jun 2023* 

Fixed the validation check of the setter `setItems` of the classes `Subscription` and `MpnSubscription` in order to accept item names that start with a digit but contain non-digit characters too.


## 9.0.0-beta.5
*Compatible with Lightstreamer Server since 7.3.2*<br/>
*Not compatible with code developed using the previous version.*<br/>
*Made available on 19 Jun 2023* 

Fixed a bug which caused the "core" variant of the library to crash when executed in a Web Worker.


## 9.0.0-beta.4
*Compatible with Lightstreamer Server since 7.3.2*<br/>
*Not compatible with code developed using the previous version.*<br/>
*Made available on 24 May 2023* 

Patched the method `haxe.Timer.delay` so that it uses the function `setTimeout` instead of the function `setInterval`, which has an unexpected behavior when executed in a React Native application (see the issue https://github.com/facebook/react-native/issues/37464).

Fixed the value of the default server address, that must be null when the library is used in a React Native application.

Updated the library haxe-concurrent to version 5.1.3.


## 9.0.0-beta.3
*Compatible with Lightstreamer Server since 7.3.2*<br/>
*Not compatible with code developed using the previous version.*<br/>
*Made available on 21 Apr 2023* 

Fixed Typescript declarations.


## 9.0.0-beta.2
*Compatible with Lightstreamer Server since 7.3.2*<br/>
*Not compatible with code developed using the previous version.*<br/>
*Made available on 5 Apr 2023* 

Rewritten the function to decode the percent encoded messages sent by the Server so that it has the same behavior on all the targets.

Suppressed the unsolicited console outputs produced by the library.

Removed from the StatusWidget the led showing the status of the connection sharing.


## 9.0.0-beta.1
*Compatible with Lightstreamer Server since 7.3.2*<br/>
*Not compatible with code developed using the previous version.*<br/>
*Made available on 14 Mar 2023* 

Rewritten the whole Client SDK in the cross-platform programming language Haxe, which allows to share the core features with the other Client SDKs and at the same time to add functionalities specific to this platform.<br>
The old library is still available [here](https://github.com/Lightstreamer/Lightstreamer-lib-client-javascript).

Improved the "delta delivery" mechanism, by adding the support for value differences, as per the extension introduced in Server version 7.3.0.
Currently two "diff" formats are supported: JSON Patch and TLCP-diff.

Added the getValueAsJSONPatchIfAvailable function in the ItemUpdate class, to take advantage of the new support for JSON Patch differences, which may prove useful in some use cases.
See the Docs for details.

Added the new error code 70 to the interface method `ClientListener.onServerError`, to report that an unusable port was configured on the server address.
Previously a similar case was treated as a request syntax error.

Changed the default library exposed by the npm package *lightstreamer-client-web*. Now the default is the smaller "core" variant (previously it was the "full" variant, containing the Widgets and Mobile Push Notifications in addition to the core modules). Further a third variant has been added to the npm package, the "MPN" variant, which contains the Mobile Push Notifications support in addition to the core modules. 
See the [npm page](https://www.npmjs.com/package/lightstreamer-client-web) of the package for the details.

The class ConnectionSharing and the method `LightstreamerClient.enableSharing` have been removed and in general the whole sharing mechanism has been discontinued due to the increasing security restrictions enforced by the browsers.

The logging facilities have been revised in order to expose the same API on all supported platforms.<br/>
They consist of:

- the Logger and LoggerProvider interfaces
- the off-the-shelf ConsoleLoggerProvider class, which prints messages to the console when passed to the method `LightstreamerClient.setLoggerProvider(LoggerProvider)`.

The logging methods `fatal(String)`, `error(String)`, `warn(String)`, `info(String)` and `debug(String)` have been removed from the Logger interface.

The following properties have been changed:

- `Subscription.getItems`
- `Subscription.getItemGroup`
- `Subscription.getFields`
- `Subscription.getFieldSchema`
- `Subscription.getCommandSecondLevelFields`
- `Subscription.getCommandSecondLevelFieldSchema`

Now they return null when the values are not available. 
Previously they threw an IllegalStateException.

The following obsolete methods have been removed:

- `ConnectionOptions.getConnectTimeout`
- `ConnectionOptions.setConnectTimeout`
- `ConnectionOptions.getCurrentConnectTimeout`
- `ConnectionOptions.setCurrentConnectTimeout`
- `ConnectionOptions.isEarlyWSOpenEnabled`
- `ConnectionOptions.setEarlyWSOpenEnabled`

The signatures of the following methods have been changed:

- `ClientListener.onListenStart` and `ClientListener.onListendEnd`: removed the parameter of type LightstreamerClient
- `SubscriptionListener.onListenStart` and `SubscriptionListener.onListendEnd`: removed the parameter of type Subscription

### Mobile Push Notifications (MPN) changes

The behavior of the property setters `MpnSubscription.setTriggerExpression()` and `MpnSubscription.getNotificationFormat()` has been partially changed. When they are called while an MpnSubscription is "active", a request is sent to the Server in order to change the corresponding parameter. If the request has success, the method `MpnSubscriptionListener.onPropertyChanged()` will eventually be called. In case of error, the new method `MpnSubscriptionListener.onModificationError()` will be called instead.

The behavior of the property getters `MpnSubscription.getTriggerExpression()` and `MpnSubscription.getNotificationFormat()` has been partially changed as well. 
Now they return the last value requested by the user.

Two new property getters have been added: `MpnSubscription.getActualTriggerExpression()` and `MpnSubscription.getActualNotificationFormat()`, that return the actual values of the trigger expression and of the notification format as seen by the Server.  

The behavior of the copy constructor `MpnSubscription(MpnSubscription)` has been partially changed. It still creates an MpnSubscription object copying all the properties from the specified MPN subscription, but it doesn't copy the property *subscriptionId* anymore. As a consequence, when the object is supplied to `LightstreamerClient.subscribeMpn()` in order to bring it to "active" state, the client creates a new MPN subscription on the Server. Previously any property changed would have replaced the corresponding value of the MPN subscription with the same subscription ID on the server.

The signatures of the following methods have been changed:

- `MpnDeviceListener.onListenStart` and `MpnDeviceListener.onListendEnd`: removed the parameter of type MpnDevice
- `MpnSubscriptionListener.onListenStart` and `MpnSubscriptionListener.onListendEnd`: removed the parameter of type MpnSubscription


# Previous Versions

See the full [changelog](https://github.com/Lightstreamer/Lightstreamer-lib-client-javascript/blob/master/CHANGELOG_Web.md).