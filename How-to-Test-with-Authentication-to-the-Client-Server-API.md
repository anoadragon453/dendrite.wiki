# How to Test with Authentication to the Client-Server API

Use a REST API Client such as [RESTClient](https://addons.mozilla.org/en-US/firefox/addon/restclient/) or [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop).

## Register a new user

Registration is described in the Client-Server spec [here](https://matrix.org/docs/spec/client_server/r0.3.0.html#post-matrix-client-r0-register). Make sure to read about the User-Interactive Authentication API if you don't already understand how it works.

Request:

```
POST /_matrix/client/r0/register
Headers: 
Body:
{
    "username": "coolguy",
    "password": "coolguy1234"
}
```

Response:
```
{
  "flows": [{
    "stages": ["m.login.dummy"]
  }],
  "completed": [],
  "params": {},
  "session": "26OQEABny5zje1rBzIqKyI8m"
}
```

Here we received `m.login.dummy` as a required stage to log in. This simply means that we do not need to do anything special to complete registration outside of simply resending our username and password with the provided session key. If there was another required stage, such as `m.login.recaptcha` then we would be required to complete an additional recaptcha step to register our user.

We'll complete the `m.login.dummy` registration stage by sending the following:

Request:

```
POST /_matrix/client/r0/register
Headers: 
Body:
{
    "username": "coolguy",
    "password": "coolguy1234",
    "auth": {
        "type": "m.login.dummy",
        "session": "26OQEABny5zje1rBzIqKyI8m"
    }
}
```

Response:

```
{
  "user_id": "@coolguy:localhost",
  "access_token": "jlw3E4MrP7G3mrLy0T0hmojfaODDFwaLMEXmfBPaZ3c",
  "home_server": "localhost",
  "device_id": "l3cT51Fv"
}
```

We now have an `access_token` and a `device_id`. Save all this information, we'll need it for testing.

## Testing an API Endpoint with Authentication

This is required for any API Endpoints in the [Client-Server API Spec](https://matrix.org/docs/spec/client_server/r0.3.0.html) that has **Requires auth:** Yes within it.

All we need to provide authentication is our `access_token` that we received from the server in the above section. This will be sent as part of the Header in our request. Your REST Client should allow you to add a custom header (top left in RESTClient). Name should be "Authorization", and Value should be "Bearer my_super_cool_access_token_here". The Bearer part is important.

Now, we'll try running a `GET` request on the [Sync API Endpoint](https://matrix.org/docs/spec/client_server/r0.3.0.html#get-matrix-client-r0-sync). Notice that this endpoint requires authorization.

Request:

```
POST /_matrix/client/r0/sync
Headers: Authorization: Bearer jlw3E4MrP7G3mrLy0T0hmojfaODDFwaLMEXmfBPaZ3c
Body: {}
```

*No Body is required for this endpoint.*

Response:

```
{
  "next_batch": "1",
  "account_data": {
    "events": []
  },
  "presence": {
    "events": []
  },
  "rooms": {
    "join": {},
    "invite": {},
    "leave": {}
  }
}
```

Hooray, we have data! If the Header was not set to the correct access token, we would have gotten the following response instead:

```
{
  "errcode": "M_UNKNOWN_TOKEN",
  "error": "Unknown token"
}
```

Now you know how to interact and test any endpoint that requires authentication! Feel free to continue to use the access token you generated in the first section to test subsequent endpoints. Note that a request to [Logout](https://matrix.org/docs/spec/client_server/r0.3.0.html#post-matrix-client-r0-logout) with the correct access token will invalidate it (as it is supposed to), in which case you'll need to either [Login](https://matrix.org/docs/spec/client_server/r0.3.0.html#post-matrix-client-r0-logout) to get a new access token, or create an entirely new user.