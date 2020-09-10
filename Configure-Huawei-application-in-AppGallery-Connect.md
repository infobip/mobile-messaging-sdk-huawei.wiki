## Create an App
Choose:
- Platform: Android
- Device: Mobile phone
- App category: App or Game

## Generate a Signing Certificate Fingerprint
- Run command: `keytool -list -v -keystore E:\HmsSample\android.keystore`
- Copy the SHA-256 certificate fingerprint
- Sign in to [AppGallery Connect ](https://developer.huawei.com/consumer/en/service/josp/agc/index.html) and click **My projects**.
- Choose yours app project and go to _Project Setting > General information_. In the App information area, click the  _Add_ icon next to SHA-256 certificate fingerprint, and enter the obtained SHA-256 certificate fingerprint.

## Enable Huawei PushKit
- Click the Manage APIs tab and toggle the switch for the PushKit to be enabled.
- Go to Growing > Push Kit and click Enable now. In the dialog box that is displayed, click OK.
- (Optional) If you have not selected a data storage location, set Data storage location as prompted and click OK.