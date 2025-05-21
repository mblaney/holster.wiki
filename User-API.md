## Getting Started

The Holster.user API is accessed by calling for example, `const user = holster.user()` in either Node.js or the browser. With Node.js you can create a file containing the following:

```
import Holster from "./src/holster.js"
const holster = Holster()
const user = holster.user()
```

In the browser, create an html file that loads the following JavaScript. Note that this also stores data in the browser using indexedDB:

```
<script type="module">
  import Holster from "./src/holster.js"
  const holster = Holster({indexedDB: true})
  globalThis.holster = holster

  const user = holster.user()
</script>
```

## Holster.user API Functions

### Create

`create()` is passed a username, password and an optional callback function. When a user is created they are given a public key that is associated with their username. This public key is then used to store all their data, which is signed and verified when written.

`create()` returns `null` to your callback on success, and an error message on failure. Example request using `console.log` as the callback function:

```
user.create("username", "password", console.log)
```

## Access user data on other accounts

The Holster.user API can also be used to read data on other accounts. All you need is another user's public key, which you can track and store in your own application. You can then use `const user = holster.user(publicKey)` to create a context. This is great for accessing system accounts for example, since you can structure the data for other users to access with known keys.