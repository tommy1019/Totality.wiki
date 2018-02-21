Totality has a custom multicast DNS server built in. 

This is similar to Apple's Bonjour. It allows users to connect to Totality with a multicast address instead of an ip address.

Multicast is experimental, and usually does not work with Android phones. 

## Using multicast
To enable multicast, you must give the server a name for the multicast server. This can be done by calling the following method:
```
TotalityServer.instance.startMulticastServer("serverName");
```

Once you've done this, users can connect by typing "serverName.local" into their phone web browser.
Users can still connect using the ip address when multicast is enabled.