## Getting Started

The Holster API is made available by calling for example, `const holster = Holster()` in either Node.js or the browser. With Node.js you can create a file containing the following, which will run a WebSocket server that browsers can connect to:

```
import Holster from "./src/holster.js"
const holster = Holster()
```

In the browser, creating an html file that loads the following JavaScript will start a WebSocket client to interact with the server:

```
<script type="module">
  import Holster from "./src/holster.js"
  const holster = Holster()
  globalThis.holster = holster
</script>
```

## Holster options

You can pass an options object into Holster when creating an instance. There are currently only two options available while Holster is still under development. The first is `secure`, which will prevent updates being written to disk if they're not signed by a user. The other option is `indexedDB` and applies to the browser only. If this option is provided then indexedDB will be used for storage in the browser, otherwise no browser storage is used and clients rely on the server for storage.

Example of passing an options object to Holster:

```
const holster = Holster({indexedDB: true, secure: true})
```

## Holster API Functions

### Get

`get()` is passed a key, an optional query object, and an optional callback function. The query object is referred to as _lex_, and currently only supports querying properties by exact match. Omitting the lex parameter will return the full node. The callback parameter is optional to support chained requests. It must be called before any other function available in the API.

`get()` will return data to your callback on success, and `null` on failure. It logs errors rather than returning them. Example requests using `console.log` as the callback function:

```
holster.get("key", console.log)

// With lex.
holster.get("item", {".": "property"}, console.log)
```

### Put

`put()` is passed a value to store and a callback function. The value can be a string, number, object, `true`, `false` or `null`. It will return an error to your callback if one occurs, or `null` on success. It must be called after `get()` and optionally `next()`. Example requests using `console.log` as the callback function:

```
// Put a string.
holster.get("key").put("value", console.log)

// Put an object.
holster.get("item").put({"property": true}, console.log)
```

### Next

`next()` is used to chain queries to return nested data. It has the same signature as `get()`, taking a key, an optional lex query and an optional callback function. Providing a callback ends the query chain. It must be called after `get()` and can be called multiple times. Example request using `console.log` as the callback function:

```
holster.get("item").next("property", console.log)
```

### On

`on()` is passed only a callback function, which is called whenever the data associated with the request changes. To associate the callback with a particular key, use a combination of `get()` and `next()` before calling `on()`. Example requests using `console.log` as the callback function:

```
holster.get("key").on(console.log)

holster.get("item").next("property").on(console.log)
```

### Off

`off()` is passed an optional callback function, which when provided removes the specific callback from the list of event listeners created using `on()`. If no callback function is provided then all event listeners will be removed for the request. It can use the same combination of `get()` and `next()` functions that were used with `on()`. It does not call the provided callback and does not return a value. Example requests using `console.log` as the callback function:

```
// Create a reference to the callback function.
const cb = data => console.log(data)
holster.get("key").on(cb)

// Later...
holster.get("key").off(cb)

// Remove all event listeners for a property.
holster.get("item").next("property").off()
```