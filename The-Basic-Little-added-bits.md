# The Basic Little added bits

One of the biggest parts of JSSimp is the `SMPL` object. It contains multiple methods - the kind that are just useful to not have to re-write every time:

### Web Calls:
Gets the content of a webpage

**Signature:** `SMPL.webCall = function(url, callback, method, type)`
* URL is the url...
* callback is the callback to be called when it has finished - it comes from the XMLHttpRequest, so `this` is full of good stuff
* method should (but does not have to) be `GET` or `POST` : When null we revert to `GET`
* type is the reponse type, eg `json` : If null we don't set it

**Example:**
```
SMPL.webCall('my.domain.com/website/data.json', function() {
    console.log(this.reponse);
}, 'GET', 'json');
```

### Threading (kind of):
Literally just runs the callback, mostly for starting an sync thread, without having to name the function.

**Signature:** `SMPL.thread = function(callback)`
* Callback is the function to be called

**Example:**
```
SMPL.thread(async function() {
    await something();
});
```

### Insert Groups
Replaces the groups of a regular expression match of object with $_index_... It is easier to see the example

**Signature:** `SMPL.insertGroups = function(string, match)`
* string is the string to be changed
* match is the regex match object to be used

**Example:**
```
const match = /([0-9])([a-zA-Z]+)([0-9])/.exec('123abc123')
SMPL.insertGroups('$1_$2_$3 FROM $0', match) // -> 3_abc_1 FROM 3abc1
```

### Set cursor pos
Sets the position of the flashy line when you type

**Signature:** 'SMPL.setCursorPos = function(element, position)'
* Element is a node object that we start from
* Position is the number of characters from the start of the node object

Read more [here](https://developer.mozilla.org/en-US/docs/Web/API/Range)

**Example:**
```
SMPL.setCursorPos(document.body.children[0].childNodes[0], 0);
```

### Code coloring
Takes a string and gives some modified html - currently only supports javascript.

**Signature:** `SMPL.color = function(text)`
* text is the text to be sorted

**Example:**
```
SMPL.color('console.log("Hello World!")') // -> 'console.<span class="func">log</span>(<span class="str">"Hello World!"</span>)'
```

### One extra kind of useful thing, the Async class
You can now use the constructor `AsyncFunction` in javascript - it works _exactly_ the same as how `Function` does, it just runs asynchronously when called.

**Example:**
```
const myFunc = new AsyncFunction('console.log("hello world!")');
myFunc.call();
console.log('Other text')
```
