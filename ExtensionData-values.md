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
| SilentUserRegistrationDuringSetupAssistant | Boolean | `false` | No | 
| ForceIDPReauthentication** | Boolean | `false` | No |
| ForceLocalReauthentication** | Boolean | `false` | No | 
| GroupRequestClaimName | String | `groups` | No, see https://github.com/unioslo/weblogin-mac-sso-extension/wiki/Group-configuration |
| GroupResponseClaimName | String | `groups` | No, see https://github.com/unioslo/weblogin-mac-sso-extension/wiki/Group-configuration |
| includePlatformSSOAuthorizationScopes | Boolean | `false` | No |
| FetchKerberosTGT | Boolean | `true` | No |
| ServerNonceExpirationTime | Integer | 120 | No |
| AllowUserSkipSSO | Boolean | `true` | No |
| AlternativePictureBaseURL | String | https://mypicturerepo.com/ | No |

Non-exhaustive explanation of these keys:

- `ForceIDPReauthentication` - works only when the AuthenticationMethod is Password. When this key is set to `true` (`<true/>`), whenever Keycloak requests a reauthentication from the user, the new authentication will be performed on the IdP,. When it is `false`, it will simply requires the user to type his password, which will be checked against Keycloak. The main purpose here is basically to force MFA when reauthentication is required.

- `ForceLocalReauthentication` - it will require the user to reauthenticate locally (either with TouchID or Password) when Keycloak requires reauthentication. This is useful when using `UserSecureEnclaveKey` as the Authentication Method, so that, whenever Keycloak asks for reauthentication, the user needs to authenticate. This prevents a silent reauthentication and adds the user presence requirement to an authentication. 

- `AlternativePictureBaseURL` - allows fetching user pictures from some other URL than that one configured on the `picture` claim of the id token when the latter is present.

- `AllowUserSkipSSO` - Prevents the user from turning off this extension on the app window.

