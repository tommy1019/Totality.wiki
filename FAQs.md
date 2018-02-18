### Why can't I connect to my Totality server?
First, make sure Totality started properly. When the server starts, it should print this to the console:
```
[Totality server] Started web socket server.
[Totality server] Started web server.
[Totality server] Starting
[Totality server] Local ip: 192.168.1.199
```
If it didn't print this, it probably didn't start properly.

Next, make sure you're connecting to the same ip address that was printed to the console. Also, **make sure you specify port 8080. It will not work if you leave the port blank.** So the ip you type into your phone browser should look something like this:
```
192.168.1.199:8080
```

If it's still not working, make sure your phone is connected to the same wifi network as the computer running Totality. Also, make sure that this network supports peer-to-peer connections.

Finally, you can check for a Javascript error on your client (you must open developer tools on your web browser to see this). An error could be caused by an invalid controller element.

### How many people can connect to a Totality server at once?
We honestly don't know. In theory, Totality should support hundreds, thousands, even tens of thousands of users. But we have never tested this, so we can't say for sure. If you perform any stress tests, please let us know.


### How do I layout my controller?
See the wiki page for [controller formatting.](https://github.com/tommy1019/Totality/wiki/Controller-Formatting-Guide)