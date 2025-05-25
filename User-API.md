## Getting Started

The Holster.user API is accessed by calling for example, `const user = holster.user()` in either Node.js or the browser. With Node.js you can create a file containing the following:

```
import Holster from "./src/holster.js"
const holster = Holster()
const user = holster.user()
```

In the browser, create an html file that loads the following JavaScript:

```
<script type="module">
  import Holster from "./src/holster.js"
  const holster = Holster()
  globalThis.holster = holster

  const user = holster.user()
</script>
```

## Holster.user API Functions

### Create

`create()` is passed a username, password and an optional callback function. When a user is created they are given a public key that is associated with their username. This public key is then used to store all their data, which is signed and verified when written to disk. Note that usernames aren't guaranteed to be unique, so public keys are used for identity in Holster.

`create()` returns `null` to your callback on success, and an error message on failure. Example request using `console.log` as the callback function:

```
user.create("username", "password", console.log)
```

### Auth

`auth()` has the same signature as `create()`, it's passed a username, password and an optional callback function. When a user successfully authenticates, their credentials are made available in the `user.is` object. This object includes their `username`, `pub` and `priv`, which are used for signing and verifying, and also `epub` and `epriv` which are used for encryption. This object also meets the requirements of a "pair object" which is mentioned in the [SEA API](https://github.com/mblaney/holster/wiki/SEA-API) documentation, so an authenticated user can be passed to many of those functions via `user.is`.

`auth()` returns `null` to your callback on success, and an error message on failure. Example request using `console.log` as the callback function:

```
user.auth("username", "password", console.log)
```

### Change

`change()` is used to change a password. It's passed a username, current password, new password and an optional callback function. Internally `change()` first calls `auth()` which verifies the current credentials before updating the password to the new value.

`change()` returns `null` to your callback on success, and an error message on failure. Example request using `console.log` as the callback function:

```
user.change("username", "password", "new password", console.log)
```

### Store

`store()` is used to store credentials in the browser. It is passed an optional boolean value, which if set to true will use local storage. Otherwise it will default to session storage if not provided or the parameter is set to false. Note that session storage is removed when the browser is closed whereas local storage credentials are not removed until the user logs out.

`store()` will log an error if the user is not authenticated when called. It will store the item under the name `user.is` in either local storage or session storage.

### Recall

`recall()` is used to automatically log in a user from stored credentials. It is also passed an optional boolean value and will log an error if user credentials are not found in the specified storage. `recall()` also defaults to session storage if a parameter is not provided.

### Leave

`leave()` is used to log out a user and remove their credentials from storage. It does not take any parameters, it will try and remove credentials from both local storage and session storage.

### Delete

`delete()` is used to remove account data under a public key. It's passed a username, password and an optional callback function. Internally `delete()` first calls `auth()` which verifies the credentials before deleting them.

`delete()` returns `null` to your callback on success, and an error message on failure. Example request using `console.log` as the callback function:

```
user.delete("username", "password", console.log)
```

## Access user data on other accounts

The Holster.user API can also be used to read data on other accounts. All you need is another user's public key, which you can track and store in your own application. You can then use `const user = holster.user(public-key)` to create a user context. This is great for accessing system accounts for example, since you can structure the data for other users to access with known keys.