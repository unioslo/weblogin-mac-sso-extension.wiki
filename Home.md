Welcome to the weblogin-mac-sso-extension wiki!


# How to use this extension

Here are a few things you need to do when using this extension with our [Keycloak Platform Single Sign-On extension](https://github.com/unioslo/keycloak-psso-extension):

## Take note of your team used to build the extension

This can be found when you sign your extension:

codesign -dv /Users/franciaa/Library/Developer/Xcode/DerivedData/Weblogin_SSO-cgowdxridrzgqfdlhcvxwppxcpjf/Build/Products/Debug/Weblogin\ SSO.app
Executable=/Users/franciaa/Library/Developer/Xcode/DerivedData/Weblogin_SSO-cgowdxridrzgqfdlhcvxwppxcpjf/Build/Products/Debug/Weblogin SSO.app/Contents/MacOS/Weblogin SSO
Identifier=no.uio.WebloginSSO
...
TeamIdentifier=<YOUR TEAM IDENTIFIER>
...

## Configure your app server associated domains

Add the appropriate associated domains to your extension and remove those that come with the application: 

<img width="905" height="364" alt="Screenshot 2025-11-30 at 12 15 48" src="https://github.com/user-attachments/assets/fa870bbd-b3ca-4f0a-bdd8-b469d73e74a6" />


## Add the `/.well-known/apple-app-site-association` endpoint to the domain of your IDP:

This needs to be available from the endpoint above:

```
{
  "authsrv": {
    "apps": [
      "<YOURTEAM>.no.uio.WebloginSSO"
    ]
  },
  "webcredentials": {
    "apps": [
      "<YOURTEAM>.no.uio.WebloginSSO"
    ]
  }
}
```

You might have changed the bundle identifier. If so, update it accordingly on the json above.


## Add the appropriate MDM profile

The extension needs to be configured with a proper MDM profile.

This is our example: 

```
<plist version="1.0">
  <dict>
    <key>PayloadContent</key>
    <array>
      <dict>
        <key>PayloadDisplayName</key>
        <string>Weblogin SSOE</string>
        <key>PayloadIdentifier</key>
        <string>mdscentral.00A38C42-503B-4016-A86D-2186CDA5989C.no.uio.WebloginSSO.3E7FAF27-6179-46AA-B1A3-B55E08D3273D</string>
        <key>PayloadOrganization</key>
        <string></string>
        <key>PayloadType</key>
        <string>no.uio.WebloginSSO.ssoe</string>
        <key>PayloadUUID</key>
        <string>3F7FDF27-6179-46AA-B1A3-B55E08D3273D</string>
        <key>PayloadVersion</key>
        <integer>1</integer>
      </dict>
      <dict>
        <key>PayloadDisplayName</key>
        <string>Weblogin Platform SSO</string>
        <key>PayloadIdentifier</key>
        <string>mdscentral.00A38C42-503B-4016-A86D-2186CDA5989C</string>
        <key>PayloadOrganization</key>
        <string></string>
        <key>PayloadScope</key>
        <string>System</string>
        <key>PayloadType</key>
        <string>Configuration</string>
        <key>PayloadUUID</key>
        <string>851A1B46-6A8A-442B-91CB-BC12FF416766</string>
        <key>PayloadVersion</key>
        <integer>1</integer>
      </dict>
      <dict>
        <key>AuthenticationMethod</key>
        <string>UserSecureEnclaveKey</string>
        <key>ExtensionIdentifier</key>
        <string>no.uio.WebloginSSO.ssoe</string>
        <key>PayloadDisplayName</key>
        <string>Weblogin SSO</string>
        <key>PayloadIdentifier</key>
        <string>com.apple.extensiblesso.CA351D35-96B1-41CF-B25B-DF3273189AAD</string>
        <key>PayloadOrganization</key>
        <string></string>
        <key>PayloadType</key>
        <string>com.apple.extensiblesso</string>
        <key>PayloadUUID</key>
        <string>4B7148CD-1069-4140-95CE-78F61BCD9C2B</string>
        <key>PayloadVersion</key>
        <integer>1</integer>
        <key>URLs</key>
        <array>
          <string>https://<your-keycloak-instance>/realms/<your-realm>/protocol/</string>
          <string>https://<your-keycloak-instance>/realms/<your-realm>/psso</string>
          <string>https://<your-keycloak-instance>/realms/<your-realm>/psso/token</string>
        </array>
        <key>PlatformSSO</key>
        <dict>
          <key>AccountDisplayName</key>
          <string>Universitet i Oslo - Weblogin</string>
          <key>AuthenticationMethod</key>
          <string>UserSecureEnclaveKey</string>
          <key>EnableCreateUserAtLogin</key>
          <true />
          <key>UseSharedDeviceKeys</key>
          <true />
          <key>AllowDeviceIdentifiersInAttestation</key>
          <true />
        </dict>
        <key>ExtensionData</key>
             <dict>
		  <key>BaseURL</key>
		  <string>https://mykeycloak.com/realms/myrealm</string>
		  <key>Issuer</key>
		  <string>https://mykeycloak.com/realms/myrealm</string>
		  <key>Audience</key>
		  <string>psso</string>
		  <key>ClientID</key>
		  <string>psso</string>
             </dict>
        <key>TeamIdentifier</key>
        <string>YOURTEAM</string>
        <key>Type</key>
        <string>Redirect</string>
      </dict>
    </array>
    <key>PayloadDescription</key>
    <string></string>
    <key>PayloadDisplayName</key>
    <string>Weblogin Platform SSO test/V_41</string>
    <key>PayloadIdentifier</key>
    <string>37f5c3b4-36c6-101f-9485-90082e154a1a</string>
    <key>PayloadOrganization</key>
    <string></string>
    <key>PayloadRemovalDisallowed</key>
    <false />
    <key>PayloadType</key>
    <string>Configuration</string>
    <key>PayloadUUID</key>
    <string>dbacb344-7490-4948-b51a-b395d948fd54_41</string>
    <key>PayloadVersion</key>
    <integer>1</integer>
    <key>PayloadScope</key>
    <string>System</string>
  </dict>
</plist>
```

## Configuration with ExtensionData

This app is configured by using the `ExtensionData` dictionary as you see above in the profile example.

All the supported keys are listed here: https://github.com/unioslo/weblogin-mac-sso-extension/wiki/ExtensionData-values

It also accepts the configuration of biometric policy. An example: 

```
                <key>ExtensionData</key>
                <dict>
                     <key>UseTouchIDOrWatchCurrentSet</key>
                     <true/>
                     <key>ReuseUnlock</key>
                     <true/>
                </dict>
```

Add the `ExtensionData` block  right before `<key>PlatformSSO</key>`.

One of these two keys need to be present if you want to enforce the use of biometrics: 

```
 <key>UseTouchIDOrWatchCurrentSet</key>
 <true/>
```

or 

```
 <key>UseTouchIDOrWatchAny</key>
 <true/>
```

If one of these keys is configured, you can also use one or all of these keys:

```
 <key>PasswordFallback</key>
 <true/>
 <key>ReuseUnlock</key>
 <true/>
```

There's not much documentation about these keys, but you can read about what they add here: https://developer.apple.com/documentation/authenticationservices/asauthorizationproviderextensionloginconfiguration/usersecureenclavekeybiometricpolicy-swift.struct

## Further reading:

Twocanoes has a very good and detailed [tutorial](https://twocanoes.com/building-a-single-sign-on-extension-on-macos/) on how to build an SSO Extension. You might want to read it in order to understand some of the steps above.