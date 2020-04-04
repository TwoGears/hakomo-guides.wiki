# Development and distribution

## Components
- Certificates
- Identifiers
- Provisioning Profiles
- App 

## Identifiers
This are the ID's for the apps. 

1. Click new
2. Fill Description and Bundle. Check Push and Maybe Apple Signin
3. Click Register

## Certificates Development & Distribution (Do not set up, should already be done for the company)
These certify that you are who you are and you are allowed to do the things you do. 
There are 3 interesting certificates: 
- Apple Development/iOS App Development - Certificate used to develop an app
- Apple Distribution/iOS Distribution - submission to Appstore for production
- Apple Push Notification service SSL (Sandbox & Production) - sending pushes

Use Xcode to generate the development and distribution certificates. 

These should not be done anymore once setup for the company. 

## Certificate for Push (Per App)
Per app, you need to do a Push Certificate:
Use CSR to generate Apple Push Certificate


## Provisioning Profiles (Per App)
*Requires App Id/Bundle*
These files explain what the intended use of the app is. 

If you want to use certain devices for testing, you need to add their identifiers to the provisioning profile for development. 

The provisioning profile contains:
- the App Id
- the certificate
- the phone identifiers

If any of those change, new provisioning profile is needed. 

Create Both Development And Production provisioning profiles. Download them. and double click them to add to XCODE.

## App IDs
To make Provisioning Profiles, you need to have App ID. To make one:  

1. Go to [Certificates, Identifiers & Profiles in Member center](https://developer.apple.com/account/ios/certificate/)
2. On the left bar go to `App IDs` under `Identifiers`. Click on the plus icon to add new one.

## Certificates
1. To generate one (for both development and distribution):
   1. From Xcode:
      - Open `Preferences -> Accounts`
      - Either select the right account or create new and login with the appropriate developer credentials
      - On the right select the team with 'Agent' role. Click on `View Details...`
      - In the `Signing Identities` section click `create` on `iOS Development` and `iOS Distribution`
  
   2. With Certificate Signing Request;
      - Open `Keychain Access`, then navigate from the top menu to: `Certificate Assistant -> Request a Certificate from Certificate Authority`
      - fill `User Email Address` with your apple developer account email
      - `Common Name` is the name of the certificate and the private and public keys that will be generated for it. Fill with something meaningful.
      - Select `Saved to disk` for `Request is`
      - Go to [Member center](https://developer.apple.com/membercenter/index.action)
      - Go to 'Certificates, Identifiers & Profiles`
      - Add a new certificate and choose either `iOS App Development` for development or `App Store and Ad Hoc` for distribution
      - There will be instructions for creating Certificate Signing Request, on the next page. Click `continue`.
      - Upload the CSR file and continue.
      - There's no need to download it manually. Xcode has taken care of that.
   
## Provisioning Profiles

Provisioning Profiles are what ties the specific devies to this specific certificate. It is basically used to install apps directly through xcode or by sending IPA. If you are distributing through TestFlight, or AppStore, no Devices or Provisioning Profiles required. Since you need to be developing on xcode you need it. 

1. First we need to add devices to allowed list
1. Open on your phone Safari
1. Type udid.io on safari, click 'Tap to find UDID', click 'Install' in top-right corner, 'Install' again. Copy UDID
1. Open [Member Center](https://developer.apple.com/account/ios/certificate/), go to Devices, tap + button to add device, type name and the UDID you just got. 
1. Add all other devices that need to run the app
1. Go to Provisioning Profiles 'All'
1. Click the + and select `iOS Development` or `iOS Distribution`
1. Select the bundle and the Certificate you created in previous section
1. All set. you have a provisioning profile
1. Open Xcode, open preferences CMD+, and then open 'Accounts', select 'Agent' and 'View Details'.
1. Hit 'Download' on the Provisioning Profile you just created  

### Note for multiple computers on the same account
In order to build apps and put them on phone, you need to have the certificate and public/private keys. If you don't, you will have an error saying your certificate is expired or invalid. To fix this:

1. Open Keychain Access on the computer that generated the Certificate Signing Request. In the section 'Keys' you will find the public and private keys for your certificate by the name you used in 'step 3'
1. right click on public key->Export and write "public_key" and save to desktop
1. right click on private key->Export and write "private_key" and save to desktop (use or don't use pass, but will need to be remembered forever)
1. On the second computer, transfer keys to desktop
1. Because of bug, public key needs to be imported with terminal, so type `security import ~/Desktop/public_key.pem -k ~/Library/Keychains/login.keychain`
1. Double click on the private key to import it (type pass if used)

### FAQ ###
* Why can't I export my certificate into p12?
A: Because you are in "Certificates" not in "My certificates" section. 

* Why can't i see the certificate in "My Certificate" section?
A: A certificate appears in this section only if you have the public/private key pair. Those were automatically created when you created the Request For Certificate that needed to be uploaded to developer.apple.com

