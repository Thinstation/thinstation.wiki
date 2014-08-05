The following are a set of usage scenarios for a Thinstation workstation
with examples of parameters for your thinstation.conf<whatever> file.
These settings can go in any of the thinstation.conf<whatever> files,
except where noted. (Please see
[FAQ\#Configuring\_Thinstation](FAQ#Configuring_Thinstation "wikilink")
for the order in which thinstation.conf<whatever> files are used).

Windows Connectivity
--------------------

**Thinstation** includes a number of Microsoft Windows connectivity
options. (rdesktop, Citrix ICA, NX, ThinLinc)

### Automatic - Single Session on Microsoft Server via RDP

**Scenario:** You have a workstation that should automatically connect
into your Terminal Services server.\
 RECONNECT\_PROMPT=On

`SESSION_0_TYPE=rdesktop`\
`SESSION_0_AUTOSTART=On`\
`SESSION_0_RDESKTOP_SERVER=`<ip of terminal services server>

If you want to add some default options you need to include them in the
OPTIONS parameters, eg.

`SESSION_0_RDESKTOP_OPTIONS='-u `<user>` -p " " -d `<domain>`'`

This will pre-populate the <user> and <domain>, and blank the password
at the Windows logon screen.\
For information on all the available rdesktop parameters see the
[rdesktop man page](http://linux.die.net/man/1/rdesktop).

Network Related
---------------

### NO dhcp server

**Scenario:** You have a workstation on the network and your network
does NOT have a dhcp server.\
These parameters can go in any thinstation.conf<whatever> file as the
network on the workstation is restarted after reading all
thinstation.conf<whatever> files. If you have **NET\_FILE\_ENABLED=Off**
you MUST have these in ***thinstation.conf.buildtime*** or
***thinstation.conf.user*** (as network based files won't get read....).

`NET_USE_DHCP=Off`\
`NET_HOSTNAME=`<your hostname>\
`NET_IP_ADDRESS=`<ip address>\
`NET_MASK=`<ip mask eg. 255.255.255.0>\
`NET_DNS1=`<ip address of your first DNS server>\
`NET_DNS2=`<ip address of your second DNS server>\
`NET_DNS_SEARCH=`<default domain to search in, eg. mydomain.com>\
`NET_GATEWAY=`<ip address of your gateway>

### NO tftp or http server for network based configuration files

**Scenario:** You have a workstation on the network and your network
does NOT have a tftp/http server (for supplying
thinstation.conf<whatever> files).\
Include the following in your ***thinstation.conf.buildtime*** file

`NET_FILE_ENABLED=Off`

The workstation will still be able to read a
***thinstation.conf.user***, if it exists.

### NO network card (or not connected)

If your workstation does NOT have a network card at all (or you are not
connecting to a network), you will need to have the settings for 'NO
dhcp server' and 'NO tftp or http server for network based configuration
files' set as above, and built your thinstation image with

`param haltonerror false`

in the ***build.conf*** file to ensure that the startup of Thinstation
does not stop unexpectedly.
