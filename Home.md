Welcome to the algomed wiki!

Plunker that implements the test html5/js/ccs code Jason gave us converted to jquery:

http://plnkr.co/edit/wwcTnzdPulxLmkhtFN8H

To get this to run in Chrome on windows I had to disable web security in Chrome because if you do not you get this:

<pre>
Error: Request has been terminated
Possible causes: the network is offline, Origin is not allowed by Access-Control-Allow-Origin, the page is being unloaded, etc.
    at Request.crossDomainError (algosdk.min.js:1)
    at XMLHttpRequest.r.onreadystatechange (algosdk.min.js:1)
</pre>

This may not occur if you are running an algorand node locally.  This is happening because an ajax call is attempting to communicate to a server that is not the server the web page was downloaded from which is standard browser security.  Hopefully Algorand will use jsonp to avoid this issue in the future.