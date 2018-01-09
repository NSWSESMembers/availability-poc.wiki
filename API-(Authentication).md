#### URL
https://apitestbeacon.ses.nsw.gov.au/api/v2/authentication/login

#### Method
POST

#### Request Body
```
{ 
    "Username": "400xxxxx",
    "Password": "SamplePassword" 
}
```

#### Sample Response
```
{ "Raw": "{" access_token ":"<access token>"," expires_in ":3600," token_type ":" Bearer "}", "Json": { "access_token": "<access token>", "expires_in": 3600, "token_type": "Bearer" }, "IsHttpError": false, "HttpErrorStatusCode": 0, "HttpErrorReason": null, "AccessToken": "<access token>", "IdentityToken": null, "Error": null, "IsError": false, "ExpiresIn": 3600, "TokenType": "Bearer", "RefreshToken": null }
```