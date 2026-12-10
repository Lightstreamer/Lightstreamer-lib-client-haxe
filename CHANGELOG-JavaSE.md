# Lightstreamer Java SE Client Changelog

## 5.3.4
*Compatible with Lightstreamer Server since 7.4.0.*<br/>
*Compatible with Java 8+.*<br/>
*Compatible with code developed with the previous version.*<br/>
*Made available on 19 Nov 2026.*

Bumped the version of `com.fasterxml.jackson.core:jackson-databind` to 2.22.4, in order to fix security vulnerabilities affecting the previous versions of the library.


## 5.3.3
*Compatible with Lightstreamer Server since 7.4.0.*<br/>
*Compatible with Java 8+.*<br/>
*Compatible with code developed with the previous version.*<br/>
*Made available on 13 Aug 2026.*

Bumped the version of `com.fasterxml.jackson.core:jackson-databind` to 2.22.1, in order to fix security vulnerabilities affecting the previous versions of the library.


## 5.3.2
*Compatible with Lightstreamer Server since 7.4.0.*<br/>
*Compatible with Java 8+.*<br/>
*Compatible with code developed with the previous version.*<br/>
*Made available on 6 Jul 2026.*

Updated the `zjsonpatch` library to version 0.4.16. 

Updated the `jackson-databind` library to version 2.18.8.


## 5.3.1
*Compatible with Lightstreamer Server since 7.4.0.*<br/>
*Compatible with Java 8+.*<br/>
*Compatible with code developed with the previous version.*<br/>
*Made available on 26 Mar 2026.*

Bumped the version of the `com.fasterxml.jackson.core` library to 2.21.2, in order to fix the security vulnerability [GHSA-72hv-8253-57qq](https://github.com/advisories/GHSA-72hv-8253-57qq) affecting the previous versions of the library.


## 5.3.0
*Compatible with Lightstreamer Server since 7.4.0.*<br/>
*Compatible with Java 8+.*<br/>
*Compatible with code developed with the previous version.*<br/>
*Made available on 10 Mar 2026.*

**New:** Added support for certificate pinning through the `ConnectionDetails.setCertificatePins` method, allowing clients to restrict TLS connections to servers presenting specific certificates.


## 5.2.1
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*Compatible with code developed with the previous version.*<br/>
*Made available on 25 Feb 2025*

Changed HTTP `Content-Type` header to use `text/plain` instead of `application/x-www-form-urlencoded`.


## 5.2.0
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*May not be compatible with code developed with the previous version.*<br/>
*Made available on 27 Aug 2024*

Changed the behavior of the listener `ClientListener.onPropertyChange` to be called whenever the value of a property is changed by the server or by the user through a property setter.

Fixed a bug that could lead to memory leaks in connections managed by the OkHttp library.


## 5.1.0
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*Compatible with code developed with the previous version.*<br/>
*Made available on 19 Dec 2023*

Improved the client's performance to handle more server updates per second.


## 5.0.0
*Compatible with Lightstreamer Server since 7.4.0*<br/>
*Not compatible with code developed with the previous version.*<br/>
*Made available on 10 Jul 2023* 

Added a second argument to the listener `ClientMessageListener.onProcessed` carrying the response, from the Metadata Adapter of a Lightstreamer Server, to a message sent by the Client through the method `LightstreamerClient.sendMessage`.

Added this check: when a `Subscription` is configured by means of an ItemList or a FieldList, the client checks that the number of items and fields returned by the server coincides with the number of elements in the ItemList and the FieldList, and if the numbers are different, the client deletes the subscription and fires the listener `SubscriptionListener.onSubscriptionError` with the error code 61.


## 5.0.0-beta.3
*Compatible with Lightstreamer Server since 7.3.2*<br/>
*Not compatible with code developed with the previous version.*<br/>
*Made available on 22 Jun 2023* 

Fixed the validation check of the setter `setItems` of the class `Subscription` in order to accept item names that start with a digit but contain non-digit characters too.

Updated the library haxe-concurrent to version 5.1.3.


## 5.0.0-beta.2
*Compatible with Lightstreamer Server since 7.3.2*<br/>
*Not compatible with code developed with the previous version.*<br/>
*Made available on 5 Apr 2023* 

Rewritten the function to decode the percent encoded messages sent by the Server so that it has the same behavior on all the targets.

Suppressed the unsolicited console outputs produced by the library.


## 5.0.0-beta.1
*Compatible with Lightstreamer Server since 7.3.2*<br/>
*Not compatible with code developed with the previous version.*<br/>
*Made available on 16 Mar 2023* 

Rewritten the whole Client SDK in the cross-platform programming language Haxe, which allows to share the core features with the other Client SDKs and at the same time to add functionalities specific to this platform.<br>
The old library is still available [here](https://github.com/Lightstreamer/Lightstreamer-lib-client-java).

**Websocket-first:** Replaced the two-step HTTP-to-WebSocket connection setup with direct WebSocket session creation while preserving automatic HTTP fallback.
Most clients now establish a streaming channel in a single connection, reducing session initiation latency and overhead.
A noticeable consequence of the change is that, when a Load Balancer is in place and a "control link address" is configured on the Server, most of the streaming activity will now be expected on sockets opened towards the balancer endpoint, whereas, before, the whole streaming activity flowed on sockets opened towards the control link address.

Changed the policy for destroy requests: the client sends them over WebSocket only, not over HTTP.

Improved bandwidth usage by sending the parameter `LS_send_sync=false` when the property `ConnectionOptions.slowingEnabled` is set to false.

Improved the "delta delivery" mechanism, by adding the support for value differences, as per the extension introduced in Server version 7.3.0.
Currently two "diff" formats are supported: JSON Patch and TLCP-diff.

Added the getValueAsJSONPatchIfAvailable function in the ItemUpdate class, to take advantage of the new support for JSON Patch differences, which may prove useful in some use cases.
See the Docs for details.

Added the new error code 70 to the interface method `ClientListener.onServerError`, to report that an unusable port was configured on the server address.
Previously a similar case was treated as a request syntax error.

The logging facilities have been revised in order to expose the same API on all supported platforms.<br/>
They consist of:

- the Logger and LoggerProvider interfaces
- the off-the-shelf ConsoleLoggerProvider class, which prints messages to the standard output when passed to the method `LightstreamerClient.setLoggerProvider(LoggerProvider)`.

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

The system property `com.lightstreamer.client.session.thread`, which instructed the library to use a dedicated thread for each LightstreamerClient instance, is not supported anymore.


# Previous Versions

See the full [changelog](https://github.com/Lightstreamer/Lightstreamer-lib-client-java/blob/master/CHANGELOG_Java.md).