* [## Migration from `2.x` to `3.x`](#migration-from-2x-to-3x)
* [Migration to Maven Central Repository - 2.1.0 version](#migration-to-maven-central-repository---210-version)
* [Migration from `1.x` to `2.x`](#migration-from-1x-to-2x)

## Migration from `2.x` to `3.x`

Starting from `3.0.0-rc` version we've migrated library to [AndroidX](https://developer.android.com/jetpack/androidx/migrate), changed `com.huawei.agconnect:agcp` to `1.6.0.300` version which has some breaking changes. Location sdk `com.huawei.hms:location` wasn't updated, so `3.0.0-rc` version doesn't contain geo module, it'll be updated in next releases.

### Changes in Android SDK versions:
 * minSdkVersion was changed from 17 to 19
 * compileSdkVersion was changed from 28 to 31
 * targetSdkVersion was changed from 28 to 31

### Security improvements

* We have removed deprecated ECB cryptor from our SDK, so if you have installations of the application with MobileMessaging SDK version < [5.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/5.0.0), follow [this article](https://github.com/infobip/mobile-messaging-sdk-android/wiki/ECB-Cryptor-migration) for to migrate encrypted data using the new cryptor.

* Private shared preferences are now used by default (instead of public ones) for all MM SDK's fields, no changes in code required.

## Migration to Maven Central Repository - 2.1.0 version

Due to [jCenter deprecation](https://jfrog.com/blog/into-the-sunset-bintray-jcenter-gocenter-and-chartcenter/) we moved our library to [Maven Central Repository](https://mvnrepository.com/artifact/com.infobip).
For using MobileMessaging libraries you will need make change in your `build.gradle` files:

Before it was looking similar to this: 
```
repositories {
    jcenter()
    ...
}
...
dependencies {
    def mm_sdk_version = '2.0.0'
    implementation ('org.infobip.mobile.messaging.api:infobip-mobile-messaging-huawei-sdk:$mm_sdk_version@aar') {
        transitive = true
    }
    implementation "org.infobip.mobile.messaging.api:infobip-mobile-messaging-huawei-chat-sdk:$mm_sdk_version@aar"
    implementation "org.infobip.mobile.messaging.api:infobip-mobile-messaging-huawei-geo-sdk:$mm_sdk_version@aar"
}
```
And now should be changed to this:
```
repositories {
    mavenCentral()
    ...
}
...
dependencies {
    def mm_sdk_version = '2.1.0'
    implementation ('com.infobip:infobip-mobile-messaging-huawei-sdk:$mm_sdk_version@aar') {
        transitive = true
    }
    implementation "com.infobip:infobip-mobile-messaging-huawei-chat-sdk:$mm_sdk_version@aar"
    implementation "com.infobip:infobip-mobile-messaging-huawei-geo-sdk:$mm_sdk_version@aar"
}
```

> **Notice:** For the case if the updating of the Mobile Messaging SDK version doesn't suits you, we've released the most popular old versions of Mobile Messaging SDK to [Maven Central Repository](https://mvnrepository.com/artifact/com.infobip). If you are using some other version and doesn't want to update - contact our support. 
Anyway, after February 1st 2022, versions from jCenter will not be available, so you need to use Maven Central Repository.


## Migration from `1.x` to `2.x`

Encryption algorithm changed to CBC, because ECB encryption mode should not be used per Google's recommendation. Nothing needs to be changed in code, just do not downgrade from this version, or registration will be recreated.