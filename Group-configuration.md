Starting on Version 2.7, the SSO extension can request and use user group information. So if your MDM profile adds these keys: 

``` 
UserAuthorizationMode
NewUserAuthorizationMode
``` 

The SSO extension will then send a request asking Keycloak to send membership information whenever the user is a member of any group included on these keys: 

``` 
AdministrationGroups
AdditionalGroups
AuthorizationGroups
``` 

There is more information about how Keycloak will process these requests here: https://github.com/unioslo/keycloak-psso-extension/wiki/Groups

You can configure the extension data payload to change the name of the request claim name (and response claim name) used by this extension to request for group information. 

The proper extension data keys are:

```
GroupRequestClaimName
GroupResponseClaimName
``` 

The first one, `GroupRequestClaimName`, will configure the extension to add the groups to be queried, included on the keys above (`AdministrationGroups, AdditionalGroups, AuthorizationGroups`). So if configured with `mac_groups`, Keycloak need to be configured to look for the `mac_groups` claim name when looking for groups. Leave the default and then `groups` will be sent.

The second one, `GroupResponseClaimName`, has the value with the name of the claim with group membership included on the ID token. Keycloak also needs to be configured to set a name, otherwise `groups` will be used.