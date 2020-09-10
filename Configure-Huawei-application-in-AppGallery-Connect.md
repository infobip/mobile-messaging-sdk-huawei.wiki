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
![hms-set-sha256](https://user-images.githubusercontent.com/5130740/92725487-e57aaf00-f374-11ea-848f-8aa2f4485495.png)

## Enable Huawei PushKit
- Click the Manage APIs tab and toggle the switch for the PushKit to be enabled.
- Go to Growing > Push Kit and click Enable now. In the dialog box that is displayed, click OK.
![hms-enable-push](https://user-images.githubusercontent.com/5130740/92725217-756c2900-f374-11ea-817b-355ee5b3651a.png)
- (Optional) If you have not selected a data storage location, set Data storage location as prompted and click OK.
![hms-locations](https://user-images.githubusercontent.com/5130740/92725360-b6643d80-f374-11ea-94f1-225483de9e7f.png)