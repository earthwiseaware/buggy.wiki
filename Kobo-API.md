# Useful Links
- [Kobo API Documentation Homepage](https://support.kobotoolbox.org/api.html)

# General Layout of the API
## Tools
[Postman](https://www.postman.com/) is a great tool for exploring APIs.
## Authorization
Kobo uses JWTs to handle auth. Specifically, with user credentials, you can request a token with:
```bash
curl -u username:password "https://kf.kobotoolbox.org/token/?format=json"
```

Then `token` returned in the json can then be subsequently used in all transactions as a header of the type:
```
Authorization: Token {token}
```

Within `postman` you can create a collection of requests and set the authorization as seen in the following image:
<img width="767" alt="Screen Shot 2022-09-26 at 8 30 49 AM" src="https://user-images.githubusercontent.com/16074833/192276629-227170a0-ee55-4648-b030-16d69cd6be2b.png">

From there you can setup a `login` request that uses the authorization:
<img width="1009" alt="Screen Shot 2022-09-26 at 8 32 25 AM" src="https://user-images.githubusercontent.com/16074833/192276896-122bfb15-253b-4926-b79e-cd0f40f010ea.png">

and setup a "test" that sets the `jwt_token` environment variable:
```js
var jsonData = JSON.parse(responseBody);
tests['Nonempty access token'] = jsonData.token !== undefined;
postman.setEnvironmentVariable("jwt_token", jsonData.token);
```

## Assets
The `assets` endpoint is where you start your API adventure. 
```bash
https://kf.kobotoolbox.org/api/v2/assets
```
will get you a full description (in HTML) of all of the endpoints available.
```bash
https://kf.kobotoolbox.org/api/v2/assets.json
```
will return a json object with all of the objects you can access. This is especially important because to access specific objects (like specific projects) you need their `uid`. 

## Data
Once you have a `uid` for a specific project you can see what the endpoints for controlling the data are with
```bash
https://kf.kobotoolbox.org/api/v2/assets/{uid}/data
```