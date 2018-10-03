# The Basic Little added bits

One of the biggest parts of JSSimp is the `SMPL` object. It contains multiple methods - the kind that are just useful to not have to re-write every time:

### Web Calls:
**Usage:** `SMPL.webCall = function(url, callback, method, type)`
* URL is the url...
* callback is the callback to be called when it has finished - it comes from the XMLHttpRequest, so `this` is full of good stuff
* method should (but does not have to) be `GET` or `POST`
* type is the reponse type, eg `json`
