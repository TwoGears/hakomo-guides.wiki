# Development

## Certificates

1. Open Keychain Access, you will need to generate a Certificate Signing Request
1. Go to Keychain Access->Certificate Assistant->Request a Certificate from Certificate Authority
1. Write your email, write name of certificate, select Save to file (keys with the same name will be created)
1. In Member center, go to Certificates, click + sign, select iOS development, choose the Certificate request you selected
1. Open Xcode, CMD+, to open preferences, then Accounts
1. Either select the right account or create new and login with the appropriate developer credentials
1. Select the newly logged or created account, click on 'AGENT' on the bottom and 'Vew Details'
1. For 'Signing Identities' you should have blank while bellow it you will have 'Create'
1. For 'Provisioning Profiles' you should have 'Download' button. Click it to download the profile. 

### Note for multiple computers on the same account
In order to build apps and put them on phone, you need to have the certificate and public/private keys. If you don't, you will have an error saying your certificate is expired or invalid. To fix this:

1. Open Keychain Access on the computer that generated the Certificate Signing Request. In the section 'Keys' you will find the public and private keys for your certificate by the name you used in 'step 3'
1. right click on public key->Export and write "public_key" and save to desktop
1. right click on private key->Export and write "private_key" and save to desktop (use or don't use pass, but will need to be remembered forever)
1. On the second computer, transfer keys to desktop
1. Because of bug, public key needs to be imported with terminal, so type `security import ~/Desktop/public_key.pem -k ~/Library/Keychains/login.keychain`
1. Double click on the private key to import it (type pass if used)


## Provisioning Profiles

Provisioning Profiles are what ties the specific devies to this specific certificate. It is basically used to install apps directly through xcode or by sending IPA. If you are distributing through TestFlight, or AppStore, no Devices or Provisioning Profiles required. Since you need to be developing on xcode you need it. 

1. First we need to add devices to allowed list
1. Open on your phone Safari
1. Type udid.io on safari, click 'Tap to find UDID', click 'Install' in top-right corner, 'Install' again. Copy UDID
1. Open Member Center, go to Devices, tap + button to add device, type name and the UDID you just got. 
1. Add all other devices that need to run the app
1. Go to Provisioning Profiles 'All'
1. Click the + and select iOS Deveopment
1. Select the bundle and the Certificate you created in previous section
1. All set. you have a provisioning profile
1. Open Xcode, open preferences CMD+, and then open 'Accounts', select 'Agent' and 'View Details'.
1. Hit 'Download' on the Provisioning Profile you just created