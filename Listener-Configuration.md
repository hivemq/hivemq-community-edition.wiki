:security: xref:security.adoc
:howto: xref:howtos.adoc
:websocket-list: https://caniuse.com/#feat=websockets
:hivemq-thread: https://groups.google.com/forum/#!topic/hivemq/30MbEq3Xv9Q

= Listeners

By default HiveMQ binds to port *1883*, which is the default MQTT port.

HiveMQ can be configured to use multiple listeners for different protocols. These listeners can be bound
to specific network interfaces.

The following listener types are available:

.Available listener types
[options="header",cols=">1,<3"]
|===

|Listener                                           |Description
|<<tcp-listener,TCP Listener>>                      |A listener for MQTT which uses TCP
|<<tcp-tls-listener,Secure TCP Listener>>           |A secure listener for MQTT which uses TLS
|<<ws-listener,WebSocket Listener>>                 |A listener for MQTT over WebSockets
|<<wss-listener,Secure WebSocket Listener>>         |A secure listener for MQTT over secure WebSockets (TLS)

|===

[#multi]
== Multiple Listeners

HiveMQ can be configured to run with multiple listeners. It's e.g. possible to handle standard TCP connections on one port and
secure connections on another port. This is completely transparent and all clients can communicate among themselves
via Publish/Subscribe regardless how they are connected to the broker. Clients can decide if they want to use secure or
a "standard" TCP, non TLS connection. This is extremely useful when some clients only have a unreliable network connectivity
and/or very limited available bandwidth where every additional byte overhead matters and bandwidth efficiency is more important
than a secure connection. In this case, these clients can connect to HiveMQ via the unsecured port while other clients can use
a secure connection via the TLS enabled port.

.Multiple Listeners Example
[source,xml]
----
<?xml version="1.0"?>
<hivemq xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

    <listeners>

        <!-- Open to the outside world -->
        <tcp-listener>
            <port>1883</port>
            <bind-address>0.0.0.0</bind-address>
            <name>open-world-listener</name>
        </tcp-listener>

        <!-- Only reachable for clients on the same machine -->
        <tcp-listener>
            <port>1884</port>
            <bind-address>127.0.0.1</bind-address>
            <name>same-machine-listener</name>
        </tcp-listener>

        <!-- Secure connection -->
           <tls-tcp-listener>
               <port>8883</port>
               <bind-address>0.0.0.0</bind-address>
               <name>secure-listener</name>
               <tls>
                   <keystore>
                       <path>/path/to/the/key/store.jks</path>
                       <password>password-keystore</password>
                       <private-key-password>password-key</private-key-password>
                   </keystore>
               </tls>
           </tls-tcp-listener>

    </listeners>
   ...

</hivemq>
----

TIP: You can bind different listeners to different network interfaces. If you want for example to use a plain
MQTT listener only to network interfaces for internal networks and MQTT-TLS listeners to an internet reachable interface,
this is easy to configure.

TIP: All listener can be configured with a {overload-protection}[connection overload protection].

[#tcp-listener]
=== TCP Listener

The most standard and common way of establishing an MQTT connection is to it via TCP listeners. Broker and client establish a standard TCP/IP connection on top of which the MQTT connection is established. +
More sophisticated listeners options, such as <<websockets,Websocket Listeners>> that can be used for web application or <<tcp-tls-listener, TLS encrypted TCP Listeners>> that provide a secure connection, can be found further down this chapter.

TIP: If you do not specify a name, it defaults to 'tcp-listener-{+port+}'.

.Adding a TCP listener
[source,xml]
----
<?xml version="1.0"?>
<hivemq xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

    ...
    <listeners>
        ...
        <tcp-listener>
            <port>1883</port>
            <bind-address>0.0.0.0</bind-address>
            <name>my-tcp-listener</name>
        </tcp-listener>
    </listeners>
    ...
</hivemq>
----

.Standard port
TIP: The IANA standard port for MQTT is *1883*

[#tcp-tls-listener]
=== Secure TCP Listener

To enable TLS (over TCP), you need to add a `tls-tcp-listener` to the `listeners` in the `config.xml` file. You can add an
arbitrary number of `tls-tcp-listener`s` to your config file with different network interface bindings.

Secure TCP Listeners need to have a proper configuration for the XML `tls` element. The tls element has the following
properties:

.TLS element options
[options="header",cols="<2m,<2m,^2m,<3e"]
|===

|Name                           |Default                            |Mandatory  |Description

|protocols                      |All protocols enabled by Netty     |no         |The enabled {security}#communication-protocol[protocols]
|cipher-suites                  |All cipher suites enabled by Netty |no         |The enabled {security}#cipher-suites[cipher-suites]
|client-authentication-mode     |"NONE"                             |no         |The client authentication mode, possibilities are NONE, OPTIONAL _(client certificate is used if presented)_, REQUIRED _(client certificate is required)_
|handshake-timeout              |10000                              |no         |The SSL handshake timeout in milliseconds
|keystore.path                  |none                               |yes        |The path to the key store where your certificate and private key are included
|keystore.password              |none                               |yes        |The password to open the key store
|keystore.private-key-password  |none                               |no         |The password for the private key (if any)
|truststore.path                |none                               |no         |The path for the trust store which includes trusted client certificates
|truststore.password            |none                               |no         |The password to open the trust store
|concurrent-handshake-limit     |-1                                 |no         |The maximum number of SSL handshakes, that can be in progress at any time (set to a positive non zero integer to activate)
|native-ssl                     |false                              |no         |Activate the usage of the native SSL implementation (BoringSSL)
|===

.Adding a secure TCP listener
[source,xml]
----
<?xml version="1.0"?>
<hivemq xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

    ...
    <listeners>
        ...
        <tls-tcp-listener>
            <port>8883</port>
            <bind-address>0.0.0.0</bind-address>
            <name>my-secure-tcp-listener</name>
            <tls>
                <keystore>
                    <!-- Configuring the path to the key store -->
                    <path>/path/to/the/key/store.jks</path>
                    <!-- The password of the key store -->
                    <password>password-keystore</password>
                    <!-- The password of the private key -->
                    <private-key-password>password-key</private-key-password>
                </keystore>
            </tls>
        </tls-tcp-listener>
    </listeners>
    ...
</hivemq>
----
TIP: If you do not specify a name, it defaults to 'tls-tcp-listener-{+port+}'.

A detailed description on how to create and implement a self-signed Java Keystore for testing purposes can found in the {howto}#server[HowTos] section.

.Standard port
TIP: The IANA standard port for MQTT over TLS is *8883*

Key stores in the _JKS_ format can be used.

.Autoreload
TIP: Key and trust stores are reloaded during runtime. This means for you that adding or removing client certificates from the trust store or changing the server certificate
in the key store can be done without downtime. Even the replacing of the key and trust store file is possible if the same master password is used.


[#websockets]
== WebSockets

HiveMQ offers *native* support for all common WebSocket versions.
All major browsers are supported. {websocket-list}[Here is an exhaustive list^] of all supported browsers.

When using WebSockets with HiveMQ, there is no need to use a separate webserver for handling the HTTP requests and the WebSocket upgrade, HiveMQ handles this transparently.

There is also support for _secure WebSockets_ out of the box. Secure WebSockets allow secure communication over WebSockets and are a great way to increase security for your application.
See <<wss-listener,secure WebSockets>> for more information.

[#ws-listener]
=== Native WebSocket Listener

To enable WebSockets, you need to specify a WebSocket listener. The following properties can be configured properly to enable WebSockets:

.Properties of a WebSocket listener
[options="header",cols="<1m,<2e"]
|===

|Property Name      |Description

|bind-address       |The IP address on which WebSockets will be bound
|port               |The port used for WebSockets
|name               |The name of the listener. Defaulting to 'websocket-listener-{+port+}'
|subprotocols       |The subprotocols used for WebSockets. When using Paho.js this should be `mqttv3.1` or `mqtt`
|path               |The path for the WebSocket
|allow-extensions   |Defines if WebSocket extensions are allowed

|===

The default sub-protocols are *mqttv3.1* and *mqtt*. If you really want to use a WebSocket sub-protocol other than _mqttv3.1_ and _mqtt_, set `subprotocols` to any value you like.
Please bear in mind that HiveMQ only implements MQTT 3.1, MQTT 3.1.1 and MQTT 5.

The following example shows a WebSocket listener configuration:

TIP: If you do not specify a name, it defaults to 'websocket-listener-{+port+}'.

.WebSocket Listener
[source,xml]
----
<?xml version="1.0"?>
<hivemq xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

   <listeners>
      <websocket-listener>
          <port>8000</port>
          <bind-address>0.0.0.0</bind-address>
          <path>/mqtt</path>
          <name>my-websocket-listener</name>
          <subprotocols>
              <subprotocol>mqttv3.1</subprotocol>
              <subprotocol>mqtt</subprotocol>
          </subprotocols>
          <allow-extensions>true</allow-extensions>
      </websocket-listener>
       ...
   </listeners>
    ...
</hivemq>
----

[#wss-listener]
=== Secure WebSocket Listener

To enable secure WebSockets, use a `tls-websocket-listener`.
It consists of the <<ws-listener,native WebSockets>> properties and the same `<tls>` element as the <<tcp-tls-listener, secure TCP listener>>.

The following example shows a secure WebSocket listener configuration:

TIP: If you do not specify a name, it defaults to 'tls-websocket-listener-{+port+}'.

.Secure WebSocket Listener
[source,xml]
----
<?xml version="1.0"?>
<hivemq xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

   <listeners>
      <tls-websocket-listener>
          <port>8000</port>
          <bind-address>0.0.0.0</bind-address>
          <name>my-secure-websocket-listener</name>
          <path>/mqtt</path>
          <subprotocols>
              <subprotocol>mqttv3.1</subprotocol>
              <subprotocol>mqtt</subprotocol>
          </subprotocols>
          <allow-extensions>true</allow-extensions>
           <tls>
               <keystore>
                   <path>/path/to/the/key/store.jks</path>
                   <password>password-keystore</password>
                   <private-key-password>password-key</private-key-password>
               </keystore>
               <client-authentication-mode>NONE</client-authentication-mode>
           </tls>
      </tls-websocket-listener>
       ...
   </listeners>
    ...
</hivemq>
----

TIP: You can use standard WebSockets and secure WebSockets simultaneously when configuring different listeners.

[#gotchas]
==== Gotchas

Although a connection over WebSockets is not much different to standard TCP connections for HiveMQ, there are some gotchas.
Most of them occur due to incomplete and incorrect WebSocket implementations in browsers, which you should be aware of:

* Only binary WebSocket frames are supported as MQTT is a binary protocol. All MQTT Javascript libraries should support Binary WebSockets footnote:[It would hardly make sense to use Text WebSocket Frames for a binary protocol like MQTT.].
* If you are using secure WebSockets, make sure that you don't use a self signed certificate or that your browser accepts the certificate. In most cases you can browse directly to the Endpoint (use _https_!) and accept the certificate. Unfortunately most browsers do not support accepting untrusted certificates for WebSockets out of the box.
* Client Certificate Authentication _*should*_ work in theory but most browsers have severe bugs in this area at the time of writing. Although client certificate authentication is a great way to increase security, it is recommended to test thoroughly if your targeted browsers work for you.
* If you are using secure WebSockets, many Chrome versions have issues with establishing the connection if you did not 'visit' the resource via classic HTTP GET first. The solution for the issue can be found {hivemq-thread}[in this support forum thread^].
