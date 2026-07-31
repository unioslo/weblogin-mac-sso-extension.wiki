This app accepts the following keys on the ExtensionData payload: 


| Key | Type  | Example | Mandatory | 
| ----- | ------ | -------------------- | --------- |
| BaseURL | String | `https://mykeycloak.com/realms/myrealm` | Yes |
| Issuer | String | `https://mykeycloak.com/realms/myrealm` | Yes |
| Audience | String | Same as the client, for example `psso` | Yes |
| ClientID | String | `psso` | Yes |
| UseRefreshToken | Boolean | `true` | No |
| UseTouchIDOrWatchCurrentSet | Boolean | `true` | No |
| UseTouchIDOrWatchAny | Boolean | `true` | No |
| PasswordFallback | Boolean | `true` | No |
| ReuseUnlock | Boolean | `true` | No |  
| ProfilePictureURLClaim | String | `picture` | No |