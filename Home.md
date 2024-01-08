`node-doix-http-cookie-jwt` is a plug in for the [`doix`](https://github.com/do-/node-doix) framework providing an HTTP cookie based session mechanism using [JSON Web Tokens](https://jwt.io/).

# Installation
```
npm install doix-http-cookie-jwt
```
# Usage
In your [WebService](https://github.com/do-/node-doix-http/wiki/WebService) descendant:

```js
const {WebService} = require ('doix-http')
const {CookieJWT} = require ('doix-http-cookie-jwt')

module.exports = class extends WebService {
  constructor (app, o) {
    super (/*...*/)
    new CookieJWT ({
//      name: 'sid',
//      ttl: 60,
//      claim: {},
//      sign: {},
//      verify: {},
    }).plugInto (this)
  }
}
```

# Options
| Name | Type | Default | Description | Note
| ---- | -- | -- | -- | -- |
| `name` | String | `'sid'` | name of the cookie |
| `ttl` | int | 60 | time to live, in minutes | multiplied by 60, passed to the Redis [set](https://redis.io/commands/set/) command as the `EX` option
