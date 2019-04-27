:hivemq-essentials-wrap-up: https://www.hivemq.com/mqtt-essentials-wrap-up/
:wikipedia-tls: https://en.wikipedia.org/wiki/Transport_Layer_Security
:wikipedia-pub-key-cryto: https://en.wikipedia.org/wiki/Public-key_cryptography
:oracle-cipher-suites: https://docs.oracle.com/javase/8/docs/technotes/guides/security/SunProviders.html#SupportedCipherSuites
:linux-die-urandom: https://linux.die.net/man/4/urandom
:media-ccc-urandom: https://media.ccc.de/v/32c3-7441-the_plain_simple_reality_of_entropy#video&t=1262
:listener: xref:listeners.adoc
:howto: xref:howtos.adoc

= Security

From the ground up, HiveMQ was designed with maximum security in mind. It is mission critical for many IoT & M2M scenarios to enable secure,
encrypted end-to-end communication and advanced authentication and authorization features.
HiveMQ gives you the flexibility to enable specific security features for your concrete use.
The following shows how to enable and configure these security features.

TIP: If you're new to MQTT security concepts, we recommend reading our {hivemq-essentials-wrap-up}[MQTT Security Fundamentals^] Series on our blog.


[#tls]
== What is TLS?

{wikipedia-tls}[Transport Layer Security (TLS)^] is a cryptographic protocol which allows a secure and encrypted communication at
transport layer between a client application and a server. If a TLS listener is enabled in HiveMQ, each client connection for that listener is
encrypted and secured by TLS.

.Multiple listeners
TIP: You can configure HiveMQ with multiple listeners so HiveMQ can handle secure and insecure connections simultaneously.
See the {listener}[Listeners chapter] for more details.

For usage scenarios where sensitive information is published via MQTT it is _strongly_ recommended to enable TLS.
When configured correctly it is *very very hard* footnote:[at the time of writing, most attacks on TLS are of theoretical nature] for an attacker
to break the encryption and read the packets on the wire. Since TLS is a proven technology and the whole transport is encrypted, TLS could be
a better choice than a hand-rolled payload encryption when security is more important for your scenario than package overhead.
See the <<encryption-tls-vs-application, infobox>> below for more details.

As in most cases, added security comes with some disadvantages. The most important disadvantage is, that SSL/TLS comes with a significant increase in used bandwidth.
While we are talking of tens of bytes here, it can make a huge difference in scenarios where small bandwidth usage is key.
Please note that the SSL handshake (which takes place when a connection is established) comes with an additional overhead in terms of bandwidth and CPU.
This is very important to consider when you have to deal with many unreliable connections which could easily drop.

[#encryption-tls-vs-application]
.Encryption at Transport Layer vs Encryption at Application Layer
****
_Encryption at transport layer_ footnote:[Technically TLS works at OSI Layer 5 and 6. For the sake of simplicity we call it transport
layer through the document] has the advantage that the whole connection is encrypted, including all MQTT messages sent
from the client to the server and from the server to the client. This ensures that nobody but the client which is
connected to HiveMQ can read any message of the communication. Since the payload of the MQTT message remain unencrypted raw
bytes in this case, fully interoperability with other MQTT clients (even if they do not use TLS) is ensured. *All MQTT messages
(not only PUBLISHes) are secured with this technique.*

_Encryption at application layer_ means that the payload of a MQTT PUBLISH message is encrypted with an application
specific encryption and only clients who know how to encrypt the payload can read the original message. When not used
together with TLS the transport is unencrypted and attackers could read the raw message on the wire. If the attacker
does not know how to decrypt the payload, the payload of the MQTT PUBLISH message is secure. It is important to
understand that only the payload of a MQTT PUBLISH can be encrypted, all other information like the _topic_
of the message is unencrypted. *Only PUBLISH payloads can be encrypted, all other MQTT messages like CONNECT
cannot be secured with this technique*.

Of course both encryption techniques can be used together. If it is important for your scenario that only few
trusted clients can decrypt the contents of specific MQTT publishes and you want to secure your complete communication,
this could be a great fit.
****

[#jks]
== Java Key- and Trust Store

****
_Java key stores_ and _Java trust stores_ are containers which contain information needed for SSL like X.509 certificates and keys.
Typically each trust store and each key store is persisted in one single file and they are protected by a master password.

Key stores and trust stores are conceptually similar but there is a difference in duty. In a SSL context, key stores *provide credentials* and trust stores *verify credentials*.
That means, a key store contains a public key certificate and the corresponding *private key*.
footnote:[We strongly recommend to refresh your knowledge about private and public key cryptography if you are not sure what this means.
{wikipedia-pub-key-cryto}[This link provides useful information^].] Servers (like HiveMQ) typically use key stores to protect the private key for their SSL connections.

Trust stores contain trusted certificates or certificates signed by a CA in order to identify the partner of the SSL connection.
Typically clients which want to connect to a server have to store the certificate of the server (or the trusted CA when the server certificate was signed by a CA) to identify the server
as a trusted server.

It is possible to use the same file as key store and trust store. We strongly recommend separating them to ensure the security of the private key.
****

If you are not sure how to create a key store, you can find some useful information in the {howto}[HowTos] chapter.

.Autoreload
TIP: Key and trust stores are reloaded during runtime. This means for you that adding or removing client certificates from the trust store
or changing the server certificate in the key store can be done without downtime. Even the replacing of the key and trust store file is possible if the same master password is used.


[#communication-protocol]
== Communication Protocol

If no explicit SSL/TLS version is set, *TLS* (which is the same as TLSv1) is used to
secure the communication between HiveMQ and the clients. If possible, it is recommended to use *TLSv1.1* or *TLSv1.2*,
as these protocols tend to be more secure.

By default the following protocols are enabled:

.Default protocols
 TLSv1.2
 TLSv1.1
 TLSv1

To enable only specific protocols (e.g. if you know all your clients can use TLS 1.2) you can configure this with an
configuration like this:

.Configuring TLS versions
[source,xml]
----
<?xml version="1.0"?>
<hivemq xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

    ...
    <listeners>
        ...
        <tls-tcp-listener>
            <tls>
                ...
                <!-- Enable specific TLS versions manually -->
                <protocols>
                    <protocol>TLSv1.2</protocol>
                </protocols>
                ...
            </tls>
        </tls-tcp-listener>
    </listeners>
    ...
</hivemq>
----


[#cipher-suites]
== Cipher Suites

TLS can only be as secure as the used cipher suites. While your JVM vendor probably makes sure that only secure
ciphers are activated by default, you may want to limit HiveMQ to use specific cipher suites you are comfortable with.

By default the following cipher suites are enabled:

.Default cipher suites
 TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
 TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
 TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
 TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA
 TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA
 TLS_RSA_WITH_AES_128_GCM_SHA256
 TLS_RSA_WITH_AES_128_CBC_SHA
 TLS_RSA_WITH_AES_256_CBC_SHA

NOTE: AES256 requires JCE unlimited strength jurisdiction policy files.

If no cipher suite of the above is supported, the cipher suites which are enabled by your JVM are used.

.List of cipher suites
TIP: You can see a list of available cipher suites for the Oracle JVM here: {oracle-cipher-suites}[Oracle JCA documentation^].

The list of cipher suites that are enabled by default may change with any release. If you depend on specific cipher suites, please specify them explicitly.

To configure cipher suites explicitly, you can use a configuration similar to the following:

.Configuring cipher suites for listeners explicitly
[source,xml]
----
<?xml version="1.0"?>
<hivemq xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

    ...
    <tls>
        ...
        <!-- Only allow specific cipher suites -->
        <cipher-suites>
            <cipher-suite>TLS_RSA_WITH_AES_128_CBC_SHA</cipher-suite>
            <cipher-suite>TLS_RSA_WITH_AES_256_CBC_SHA256</cipher-suite>
            <cipher-suite>SSL_RSA_WITH_3DES_EDE_CBC_SHA</cipher-suite>
        </cipher-suites>
        ...
    </tls>
    ...
</hivemq>
----

Each TLS listener can be configured to have its own list of enabled cipher suites.

[#random]
== Randomness

HiveMQ uses `/dev/urandom` as default source of cryptographically secure randomness, if it is available.
It is generally considered secure enough for almost all purposes footnote:[{linux-die-urandom}[man urandom(4)^] and
{media-ccc-urandom}["The plain simple reality of entropy"^]] and has a significantly better performance than `/dev/random`.

If you want to revert to `/dev/random` for your random number generation you need to delete the line starting with

[source,bash]
----
 	    JAVA_OPTS="$JAVA_OPTS -Djava.security.egd=file:/dev/./urandom"
----

From your `$HIVEMQ_HOME/bin/run.sh` file if you start HiveMQ manually or the `-Djava.security.egd=file:/dev/./urandom` option from the configuration file of the init service of your choice.
