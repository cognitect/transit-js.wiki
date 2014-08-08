## Reading

In order to read Transit encoded JSON you need to construct a
reader:

```js
var reader = transit.reader("json");
```

Currently `"json"` is the only type of reader available. The above
will construct a reader instance which has only one method of
interested `read`:

```js
var anArray = reader.read("[1,2,3]");
```

In Transit the map encoding returns ES6-like Maps. The primary
difference with ES6 Maps is that lookup is based on value not
reference:

```js
var aMap = reader.read('{"foo":"bar"}');
aMap.get("foo");
```

## Writing

Like reading, writing is fairly straightforward. Construct a
writer looks very much like constructing a reader:

```js
var writer = transit.writer("json");
```

Writers only have a single method, `write`:

```js
writer.write([1,2,3]);
```

This will return a `"[1,2,3]"` as expected.