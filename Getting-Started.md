## Reading

In order to read Transit encoded JSON you need to construct a
reader:

```js
var reader = transit.reader("json");
```

Currently `"json"` is the only type of reader available. The above
will construct a reader instance which has only one method, `read`:

```js
var anArray = reader.read("[1,2,3]");
```

In Transit the map encoding returns ES6-like Maps not JavaScript
objects. The primary difference with ES6 Maps is that lookup is based
on value not reference:

```js
var aMap = reader.read('{"foo":"bar"}');
aMap.get("foo");
```

## Writing

Like reading, writing is fairly straightforward. Constructing a
writer looks very much like constructing a reader:

```js
var writer = transit.writer("json");
```

Writers only have a single method, `write`:

```js
writer.write([1,2,3]);
```

This will return a `'[1,2,3]'` as expected.

Compare to writing map-like values:

```js
writer.write({foo:"bar"});
```

This will return `'["^ ","foo","bar"]'`. Maps get written out as arrays
as this form is more efficient for decoding. For debugging purposes
it's useful to construct a verbose writer:

```js
var vwriter = transit.writer("json-verbose");
```

And now the reuslt of writing map-like values is easier to read:

```js
vwriter.write({foo:"bar"});
```

This will return `'{"foo":"bar"}'`.