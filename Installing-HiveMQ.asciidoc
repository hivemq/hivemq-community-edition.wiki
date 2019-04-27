:getting-started-guide: https://www.hivemq.com/resources/getting-started/
:hivemq-downloads: https://www.hivemq.com/downloads/
:hivemq-windows-service: https://hivemq.com/additional-software/hivemq-windows-service.zip
:sales-mail: mailto:sales@hivemq.com
:config: xref:configuration.adoc


= General installation information

This guide explains the default installation, if you want to try and evaluate HiveMQ without installation you can follow the
{getting-started-guide}[Getting Started Guide^] instead.

HiveMQ comes as a zip file which contains the executables, init scripts and sample configurations.

The zip contains the following directories:

[options="header",cols="<2m,<6e"]
|===

|Folder name            |Description

|bin                    |The folder with start scripts and binary files.
|conf                   |The folder with the {config}[configurations].
|data                   |Persistent client data and cluster data are located here.
|license                |The folder where the HiveMQ License file(s) resides.
|log                    |All log files can be found here.
|extensions             |The folder where extensions reside.
|third-party-licenses   |Information about the licenses of third party libraries can be found here.

|===

.Example configurations
NOTE: HiveMQ comes with many example configuration files in the `conf/examples` directory.

[#linux]
== Installation on Unix based systems (Linux, BSD, MacOS X, Unix)

The default installation directory is `/opt/hivemq` and the default user to run HiveMQ is named `hivemq`. If you need to install HiveMQ to a custom directory or run it under a custom user please be aware of changing the `$HIVEMQ_DIRECTORY` and/or the `HIVEMQ_USER` in the `$HIVEMQ_DIRECTORY/bin/start.sh` script.

. Login as root
+
Some of the following commands need root privileges, please login as root or use sudo to execute the commands.
+

. Change directory to where you want to download and install HiveMQ. By default we prefer `/opt`.
+
[source,bash]
----
cd /opt
----

. Get your evaluation version from {hivemq-downloads}[our website^].

. Copy the provided download link and download HiveMQ
+
[source,bash]
----
wget --content-disposition <your download link>
----
+
or
+
[source,bash]
----
curl -O -L <your download link>
----

. Extract the files
+
[source,bash]
----
unzip hivemq-<version>.zip
----

. Create hivemq symlink
+
[source,bash]
----
ln -s /opt/hivemq-<version> /opt/hivemq
----

. Create HiveMQ user
+
[source,bash]
----
useradd -d /opt/hivemq hivemq
----

. Make scripts executable and change owner to `hivemq` user
+
[source,bash]
----
chown -R hivemq:hivemq /opt/hivemq-<version>
chown -R hivemq:hivemq /opt/hivemq
cd /opt/hivemq
chmod +x ./bin/run.sh
----

. Adjust the configuration properties to your needs.
+
See chapter {config}[Configuration] for detailed instructions how to configure HiveMQ.

. Install the init script (optional)
+
For Debian-based linux like Debian, Ubuntu, Raspbian using init.d scripts
+
[source,bash]
----
cp /opt/hivemq/bin/init-script/hivemq-debian /etc/init.d/hivemq
chmod +x /etc/init.d/hivemq
----
For linux systems using systemd
+
[source,bash]
----
cp /opt/hivemq/bin/init-script/hivemq.service /etc/systemd/system/hivemq.service
----
+
For all other linux systems
+
[source,bash]
----
cp /opt/hivemq/bin/init-script/hivemq /etc/init.d/hivemq
chmod +x /etc/init.d/hivemq
----

 . Modify /etc/init.d/hivemq (optional)
+
Set the +HIVEMQ_HOME+ and the +HIVEMQ_USER+ variable to the correct values for your system.
+
By default this would be:
+
+HIVEMQ_HOME=/opt/hivemq+
+
+HIVEMQ_USER=hivemq+
+
If you installed HiveMQ to a different directory than `/opt/hivemq` please point the +HIVEMQ_HOME+ in your init script to the correct directory. Otherwise the daemon will not start correctly.
+
. Start HiveMQ on boot (optional)
+
For Debian-based linux like Debian, Ubuntu, Raspbian
+
[source,bash]
----
update-rc.d hivemq defaults
----
+
For Debian-based linux like Debian, Ubuntu, Raspbian using systemd
+
[source,bash]
----
systemctl enable hivemq
----
+
Debian > 6.0
+
[source,bash]
----
insserv hivemq
----
+
CentOS or RHEL
+
[source,bash]
----
chkconfig hivemq on
----

=== Starting HiveMQ

The following instructions show how to start HiveMQ after the installation.

==== Starting manually

. Change directory to HiveMQ directory
+
[source,bash]
----
cd /opt/hivemq
----

. Execute startup script
+
[source,bash]
----
./bin/run.sh
----

==== Starting as daemon

. Start the daemon
+
[source,bash]
----
/etc/init.d/hivemq start
----

==== Verify if HiveMQ is running

Check if HiveMQ is listening to the default port for MQTT

[source,bash]
----
netstat -an | grep 1883
----

If you're running HiveMQ as daemon:

[source,bash]
----
/etc/init.d/hivemq status
----


[#windows]
== Windows systems

=== Manual installation

. Download the latest HiveMQ version from {hivemq-downloads}[our website^]

. Extract the file +hivemq.zip+ to +C:\hivemq+ using your favorite Zip unpack utility.

=== Installation as Windows Service

The steps to install HiveMQ as a Windows Service are:

. Download the +hivemq-windows-service.zip+ file from {hivemq-windows-service}[here^]

. Unzip the +hivemq-windows-service.zip+ file.

. Copy the +windows-service+ folder to your HiveMQ home folder.

. Open the +windows-service+ folder.

. Double click the +installService.bat+ file.

. Reboot

IMPORTANT: Make sure you have the permission to install a service.
Therefore it might be necessary to right click the +installService.bat+ and select +Run as administrator+.

=== Starting HiveMQ

The following instructions show how to start HiveMQ after installing:

Double click on the +run.bat+ file.

IMPORTANT: Please keep in mind that a click with the left mouse button (QuickEdit) stops the output of the command line.
When you click the command line before +"Started HiveMQT in xxx ms"+ is displayed, the HiveMQ start up is interrupted and needs to be continued via a click of the right mouse button.
A click after the HiveMQ start up has no impact on the execution of HiveMQ.


=== Verify if HiveMQ is running

Check if HiveMQ is listening to the default port for MQTT.

Open +cmd.exe+ and run:

[source,bash]
----
netstat -an | find "1883"
----


[#license]
== Installing a HiveMQ license

Installing a HiveMQ license is as simple as moving the `hivemq.lic` file provided with your purchases into the `license` folder of your HiveMQ installation.

Licenses can be added during run time and will be automatically and dynamically recognized by HiveMQ.

//TODO This must be corrected before HiveMQ 4 release

When a valid license file is found, HiveMQ logs a statement similar to the following:

----
2018-08-20 20:49:44,322 INFO  - Found valid site license (hivemq.lic) issued to XXX for max XXX connections, valid until XXX.
----


=== Multiple license files

A newly obtained license can be added during runtime. When multiple valid license files are recognized by HiveMQ, the license allowing the
higher number of concurrent connections will automatically be selected.

In case multiple valid licenses for the same amount of concurrent connections are found HiveMQ will select the license that has a longer validity.

A restart of HiveMQ is not necessary for switching or adding licenses during runtime.

.Obtaining a HiveMQ license
TIP: If you want to obtain a HiveMQ license, please contact {sales-mail}[sales@hivemq.com].
