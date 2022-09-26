# Useful Links
- [Kobo API Documentation Homepage](https://support.kobotoolbox.org/api.html)

# General Layout of the API
## Authorization
Kobo uses JWTs to handle auth. Specifically, with user credentials, you can request a token with:
```bash
curl -u username:password "https://kf.kobotoolbox.org/token/?format=json"
```

Then `token` returned in the json can then be subsequently used in all transactions as a header of the type:
```
Authorization: Token {token}
```
