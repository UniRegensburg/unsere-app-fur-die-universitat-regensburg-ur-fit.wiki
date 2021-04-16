# Guidelines

To access the app via the google play app store, the app was built as a TWA via the cli tool bubblewrap:
https://github.com/GoogleChromeLabs/bubblewrap

The used android bundle is signed via the "android.keystore" in the root directory. To get access and build new versions from it, you can retrive the necessary information regarding signing from "Alexander.Bazo@ur.de" or "Manuel.Mayer@stud.uni-regensburg.de" . This is only necessary if the content providing URL changes. As for now, the content from the TWA is the delivered from the URL: https://urfit.software-engineering.education/

## Current State
In the current state the app is availble in the google play app store as an intern test. To test it, you can assign your google play mail to the testers mail list called "urfit developers". Once done you can access the app via the link provided by the app store.

## Changing the URL
**Prerequisites:**
Have the right signing credentials (Key and Password) from "Alexander.Bazo@ur.de" or "Manuel.Mayer@stud.uni-regensburg.de".

If you wanna change the URL, you can do this pretty easily:
1. You install https://github.com/GoogleChromeLabs/bubblewrap in your npm environment (recommended globally) and rebuild the TWA in the root directory of this repo with the steps described in the bubblewrap repo with the new URL to the manifest. The manifest is normally adressable under DOMAIN.COM/manifest.json (e.g. https://urfit.software-engineering.education/manifest.json or in your case your new URL/manifest.json). Make sure the manfiest is accesible!
2. While building (in the init step) you get asked from which site your content is delivered. As far as you used the correct url in the step above there should be your URL now. If not, make sure that you deliver the content from your URL.
3. At the end of the building (in the init step) process, bubblewrap asks you for the keystore and signing. **DON'T** generate a new one. Instead use the android.keystore with the credentials you recieved.
4. Bubblewrap generates four different files. Use the generated AAB file to upload it to the playstore.
5. Make sure your new URL has an open path to DOMAIN.COM/.well-known/assetlinks.json. This is necessary to activate the SSB on your smartphone when the app is downloaded from the app store. If the SSB is not activated, the app will launch in a custom tab.

HINT: Everyone who has an old version of the app still retrieves the content from the old URL. Make sure, that those know, that a new version is avaible.