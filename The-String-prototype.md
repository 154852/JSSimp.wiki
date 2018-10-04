# The String prototype
In JSimp we have added a lot of stuff and made a lot of modifications to the String class:

### Replace
The default javascript replace only does one replace, this one does as many as it can. If `a` is a `RegExp` then groups are also accessible from `SMPL.insertGroups`.

**Signature:** `String.prototype.replace = function(a, b)`
* A is what to remove and
* B is what to put in its place

**Example:**
```
'aaabaaabababaab'.replace('b', 'c') // -> aaacaaacacacaac

//Taken from SMPL.color
'console.log("Hello World!")'.replace(/"[^"]*"/g, '<span class="str">$0</span>'); // -> console.log(<span class="str">"Hello World!"</span>);
```