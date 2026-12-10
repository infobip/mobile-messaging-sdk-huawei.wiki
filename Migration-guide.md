* [Changes in documentation](#changes-in-documentation)
* [Migration from `9.6.x` to `9.7.x`](#migration-from-96x-to-97x)
* [Migration from `8.7.x` to `8.8.x`](#migration-from-87x-to-88x)
* [Migration from `8.5.x` to `8.6.x`](#migration-from-85x-to-86x)
* [Migration from `8.3.x` to `8.4.x`](#migration-from-83x-to-84x)
* [Migration from `7.11.x` to `8.x.x`](#migration-from-711x-to-8xx)
* [Migration from `7.10.x` to `7.11.x`](#migration-from-710x-to-711x)
* [Migration from `7.1.x` to `7.2.x`](#migration-from-71x-to-72x)
* [Migration from `6.7.x` to `7.x.x`](#migration-from-67x-to-7xx)
* [Migration from `6.2.x` to `6.3.x`](#migration-from-62x-to-63x)
* [Migration from `5.x` to `6.x`](#migration-from-5x-to-6x)
* [Migration from `4.x` to `5.x`](#migration-from-4x-to-5x)
* [Migration from `3.x` to `4.x`](#migration-from-3x-to-4x)
* [Migration from `2.x` to `3.x`](#migration-from-2x-to-3x)
* [Migration to Maven Central Repository - 2.1.0 version](#migration-to-maven-central-repository---210-version)
* [Migration from `1.x` to `2.x`](#migration-from-1x-to-2x)

## Changes in documentation

`Basic In-App notifications` renamed to [Mirror Push notifications](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Mirror-push-notifications), `Full featured in-app notifications` renamed to [In-App messages](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In-app-messages).

## Migration from '9.6.x' to '9.7.x'

Since this version, you can pause the display of [In-App messages](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In-app-messages) and allow it again while the app is running, for example to show them only after the user has logged in. Use `.withFullFeaturedInAppDisplayEnabled(boolean)` on the builder for the initial value, and `MobileMessaging.getInstance(context).setFullFeaturedInAppDisplayEnabled(boolean)` / `isFullFeaturedInAppDisplayEnabled()` at runtime. While paused, only the most recent In-App message (by send time) is kept, in memory, and it is shown once the display is allowed again. No changes are needed if you don't use it: the display is allowed by default.

Other changes to In-App messages:
- An In-App message that arrives while the app is in the background is kept in memory only, so it is no longer shown after the app process was killed.
- A pop-up or fullscreen In-App message closed by tapping outside it no longer blocks In-App messages and Mirror push notifications that are waiting to be shown.

## Migration from '8.7.x' to '8.8.x'

See [migration-8.7.x-to-8.8.x](migration-8.7.x-to-8.8.x)

## Migration from '8.5.x' to '8.6.x'

See [migration-8.5.x-to-8.6.x](migration-8.5.x-to-8.6.x)

## Migration from '8.3.x' to '8.4.x'

### Changes for the in-app chat

Version [8.4.0](https://github.com/infobip/mobile-messaging-sdk-huawei/releases/tag/8.4.0) onwards introduces following changes:

#### Removed:

| Removed API                                                                                                                                                                                                              | Replacement                                                                                                                                                       |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| function `LivechatWidgetApi.sendMessage(message: String?, attachment: InAppChatMobileAttachment? = null)`                                                                                                                | function `LivechatWidgetApi.send(payload: MessagePayload)`                                                                                                        |
| function `LivechatWidgetApi.sendMessage(message: String) = sendMessage(message = message, attachment = null)`                                                                                                            | function `LivechatWidgetApi.send(payload: MessagePayload)`                                                                                                        |
| function `LivechatWidgetApi.sendDraft(draft: String)`                                                                                                                                                                    | function `LivechatWidgetApi.send(payload: MessagePayload)`                                                                                                        |
| function `LivechatWidgetEventsListener.onMessageSent(result: LivechatWidgetResult<String?>)`                                                                                                                             | function `LivechatWidgetEventsListener.onSent(result: LivechatWidgetResult<LivechatWidgetMessage?>)`                                                              |
| function `LivechatWidgetEventsListener.onDraftSent(result: LivechatWidgetResult<String?>)`                                                                                                                               | function `LivechatWidgetEventsListener.onSent(result: LivechatWidgetResult<LivechatWidgetMessage?>)`                                                              |
| function `InAppChat.showInAppChatFragment(FragmentManager fragmentManager, int containerId)`                                                                                                                             | See how to display [InAppChatFragment](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/In%E2%80%90app-chat#display-an-in-app-chat-as-fragment)        |
| function `InAppChat.hideInAppChatFragment(FragmentManager fragmentManager)`                                                                                                                                              | See how to display [InAppChatFragment](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/In%E2%80%90app-chat#display-an-in-app-chat-as-fragment)        |
| function `InAppChat.hideInAppChatFragment(FragmentManager fragmentManager, Boolean disconnectChatWhenHidden)`                                                                                                            | See how to display [InAppChatFragment](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/In%E2%80%90app-chat#display-an-in-app-chat-as-fragment)        |
| function `InAppChat.showThreadsList() `                                                                                                                                                                                  | See how to display [InAppChatFragment](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/In%E2%80%90app-chat#display-an-in-app-chat-as-fragment)        |
| function `InAppChat.setLanguage(String language)`                                                                                                                                                                        | function `InAppChat.setLanguage(@NonNull LivechatWidgetLanguage language)`                                                                                        |
| function `InAppChat.setLanguage(String language, MobileMessaging.ResultListener<String> resultListener)`                                                                                                                 | function `InAppChat.setLanguage(@NonNull LivechatWidgetLanguage language, @Nullable MobileMessaging.ResultListener<LivechatWidgetLanguage> resultListener)`       |                                                                                                                                                                                                                                   |
| function `InAppChat.sendContextualData(@Nullable String data, @Nullable Boolean allMultiThreadStrategy)`                                                                                                                 | function `InAppChat.sendContextualData(@Nullable String data, @Nullable MultithreadStrategy flag)`                                                                |
| function `InAppChat.sendContextualData(@Nullable String data, @Nullable Boolean allMultiThreadStrategy, @Nullable MobileMessaging.ResultListener<Void> resultListener)`                                                  | function `InAppChat.sendContextualData(@Nullable String data, @Nullable MultithreadStrategy flag, @Nullable MobileMessaging.ResultListener<Void> resultListener)` |
| function `InAppChat.setActivitiesToStartOnMessageTap(Class<?>... activityClasses)`                                                                                                                                       | function `InAppChat.setNotificationInteractionHandler(@Nullable InAppChatNotificationInteractionHandler notificationTapHandler)`                                  |
| function `InAppChatFragment.sendChatMessage(message: String?, attachment: InAppChatMobileAttachment? = null)`                                                                                                            | function `InAppChatFragment.send(payload: MessagePayload, threadId: String? = null)`                                                                              |
| function `InAppChatFragment.sendChatMessageDraft(draft: String)`                                                                                                                                                         | function `InAppChatFragment.send(payload: MessagePayload, threadId: String? = null)`                                                                              |
| function `InAppChatFragment.sendContextualData(data: String, allMultiThreadStrategy: Boolean)`                                                                                                                           | function `InAppChatFragment.sendContextualData(data: String, flag: MultithreadStrategy)`                                                                          |
| function `InAppChatFragment.setLanguage(locale: Locale)`                                                                                                                                                                 | function `InAppChatFragment.setLanguage(language: LivechatWidgetLanguage)`                                                                                        |
| function `InAppChatFragment.EventsListener.onAttachmentPreviewOpened(url: String?, type: String?, caption: String?): Boolean`                                                                                            | function `InAppChatFragment.EventsListener.onChatAttachmentPreviewOpened(url: String?, type: String?, caption: String?): Boolean`                                 |
| function `InAppChatView.stopConnection()`                                                                                                                                                                                | function `InAppChatView.pauseChatConnection()`                                                                                                                    |
| function `InAppChatView.restartConnection()`                                                                                                                                                                             | function `InAppChatView.resumeChatConnection()`                                                                                                                   |
| function `InAppChatView.sendChatMessage(message: String?, attachment: InAppChatMobileAttachment? = null)`                                                                                                                | function `InAppChatView.send(payload: MessagePayload, threadId: String? = null)`                                                                                  |
| function `InAppChatView.sendChatMessageDraft(draft: String)`                                                                                                                                                             | function `InAppChatView.send(payload: MessagePayload, threadId: String? = null)`                                                                                  |
| function `InAppChatView.sendContextualData(data: String, allMultiThreadStrategy: Boolean)`                                                                                                                               | function `InAppChatView.sendContextualData(data: String, flag: MultithreadStrategy)`                                                                              |
| function `InAppChatView.setLanguage(locale: Locale)`                                                                                                                                                                     | function `InAppChatView.setLanguage(language: LivechatWidgetLanguage)`                                                                                            |
| function `InAppChatView.EventsListener.onAttachmentPreviewOpened(url: String?, type: String?, caption: String?)`                                                                                                         | function `InAppChatView.EventsListener.onChatAttachmentPreviewOpened(url: String?, type: String?, caption: String?)`                                              |
| function `onChatLoaded(controlsEnabled: Boolean)`                                                                                                                                                                        | function `InAppChatEventsListener.onChatLoadingFinished(result: LivechatWidgetResult<Unit>)`                                                                      |
| function `InAppChatEventsListener.onChatDisconnected()`                                                                                                                                                                  | function `InAppChatEventsListener.onChatConnectionPaused(result: LivechatWidgetResult<Unit>)`                                                                     |
| function `InAppChatEventsListener.onChatReconnected()`                                                                                                                                                                   | function `InAppChatEventsListener.onChatConnectionResumed(result: LivechatWidgetResult<Unit>)`                                                                    |
| function `InAppChatEventsListener.onChatMessageSent(result: LivechatWidgetResult<String?>)`                                                                                                                              | function `InAppChatEventsListener.onChatSent(result: LivechatWidgetResult<LivechatWidgetMessage?>)`                                                               |
| function `InAppChatEventsListener.onChatDraftSent(result: LivechatWidgetResult<String?>)`                                                                                                                                | function `InAppChatEventsListener.onChatSent(result: LivechatWidgetResult<LivechatWidgetMessage?>)`                                                               |
| function `InAppChatEventsListener.onChatWidgetThemeChanged(widgetThemeName: String)`                                                                                                                                     | function `InAppChatEventsListener.onChatWidgetThemeChanged(result: LivechatWidgetResult<String?>)`                                                                |
| function `InAppChatEventsListener.onChatViewChanged(widgetView: InAppChatWidgetView)`                                                                                                                                    | function `InAppChatEventsListener.onChatViewChanged(widgetView: LivechatWidgetView)`                                                                              |
| class `InAppChatMobileAttachment `                                                                                                                                                                                       | class `InAppChatMobileAttachment `                                                                                                                                |
| function `InAppChatAttachmentHelper.makeAttachment(final FragmentActivity context, final Intent data, final Uri capturedMediaStoreUri, final InAppChatAttachmentHelper.<br/>InAppChatAttachmentHelperListener listener)` | function `InAppChatAttachment.makeAttachment(context: Context, uri: Uri, maxBytesSize: Int)`                                                                      |
| class `InAppChatAttachmentHelperListener `                                                                                                                                                                               | Not needed, use new function `InAppChatAttachment.makeAttachment(context: Context, uri: Uri, maxBytesSize: Int)`                                                  |
| class `InAppChatActionBarProvider`                                                                                                                                                                                       | See how to display [InAppChatFragment](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/In%E2%80%90app-chat#display-an-in-app-chat-as-fragment)        |
| enum `InAppChatWidgetView`                                                                                                                                                                                               | enum `LivechatWidgetView`                                                                                                                                         |
| field `WidgetInfo.maxUploadContentSize`                                                                                                                                                                                  | field `WidgetInfo.attachmentConfig.maxSize`                                                                                                                       |

## Migration from '7.11.x' to '8.x.x'

### Introduction of Android 16
Since this version, we provide support for Android 16:
* compileSdkVersion was changed from 35 to 36
* targetSdkVersion was changed from 35 to 36

## Migration from '7.10.x' to '7.11.x'

### Changes for the JWT error codes

From this version, the JWT error codes are remapped from `20013` and `20014` to `JWT_TOKEN_STRUCTURE_INVALID` and `JWT_TOKEN_EXPIRED`, accordingly.

**Current Inbox APIs:** the string `"20013"` is reused for `InternalSdkError.INBOX_INVALID_PARAMETERS` (invalid Inbox input). This does not change the JWT migration above: current JWT structure/expiration checks still return `"JWT_TOKEN_STRUCTURE_INVALID"` / `"JWT_TOKEN_EXPIRED"`. Do not interpret every `"20013"` as a JWT error when supporting multiple SDK versions; consider the SDK version and operation. See the [current local SDK error reference](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Server-errors#local-sdk-errors-used-by-inbox) and [historical JWT codes](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Server-errors#historical-jwt-codes).

## Migration from '7.1.x' to '7.2.x'

### Changes for the in-app chat

Version [7.2.0](https://github.com/infobip/mobile-messaging-sdk-huawei/releases/tag/7.2.0) onwards introduces following changes:

#### Deprecated:

- function `InAppChat.showInAppChatFragment(fragmentManager: FragmentManager, containerId: Int)`
- function `InAppChat.hideInAppChatFragment(fragmentManager: FragmentManager)`
- function `InAppChat.hideInAppChatFragment(fragmentManager: FragmentManager, disconnectChatWhenHidden: Bolean)`
- function `InAppChat.showThreadsList()`

#### Changed:

| Deprecated API                                                                                                                | New API                                                                                                                                    |
|-------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| enum `InAppChatWidgetView`                                                                                                    | enum `LivechatWidgetView`                                                                                                                  |
| interface `InAppChat.JwtProvider`                                                                                             | interface `JwtProvider`                                                                                                                    |
| function `InAppChat.setJwtProvider(jwtProvider: InAppChat.JwtProvider)`                                                       | function `InAppChat.setWidgetJwtProvider(jwtProvider: JwtProvider)`                                                                        |
| function `InAppChat.getJwtProvider(): InAppChat.JwtProvider`                                                                  | function `InAppChat.getWidgetJwtProvider(): JwtProvider`                                                                                   |
| function `InAppChat.setLanguage(language: String)`                                                                            | function `InAppChat.setLanguage(language: LivechatWidgetLanguage)`                                                                         |
| function `InAppChat.setLanguage(language: String, resultListener: MobileMessaging.ResultListener<String>)`                    | function `InAppChat.setLanguage(language: LivechatWidgetLanguage, resultListener: MobileMessaging.ResultListener<LivechatWidgetLanguage>)` |
| function `InAppChatView.setLanguage(locale: Locale)`                                                                          | function `InAppChatView.setLanguage(language: LivechatWidgetLanguage)`                                                                     |
| function `InAppChatView.stopConnection()`                                                                                     | function `InAppChatView.pauseChatConnection()`                                                                                             |
| function `InAppChatView.restartConnection()`                                                                                  | function `InAppChatView.resumeChatConnection()`                                                                                            |
| function `InAppChatView.EventsListener.onChatLoaded(controlsEnabled: Boolean)`                                                | function `InAppChatView.EventsListener.onChatLoadingFinished(result: LivechatWidgetResult<Unit>)`                                          |
| function `InAppChatView.EventsListener.onChatDisconnected()`                                                                  | function `InAppChatView.EventsListener.onChatConnectionPaused(result: LivechatWidgetResult<Unit>)`                                         |
| function `InAppChatView.EventsListener.onChatReconnected()`                                                                   | function `InAppChatView.EventsListener.onChatConnectionResumed(result: LivechatWidgetResult<Unit>)`                                        |
| function `InAppChatView.EventsListener.onChatWidgetThemeChanged(widgetThemeName: String)`                                     | function `InAppChatView.EventsListener.onChatWidgetThemeChanged(result: LivechatWidgetResult<String?>)`                                    |
| function `InAppChatView.EventsListener.onChatViewChanged(widgetView: InAppChatWidgetView)`                                    | function `InAppChatView.EventsListener.onChatViewChanged(widgetView: LivechatWidgetView)`                                                  |
| function `InAppChatView.EventsListener.onAttachmentPreviewOpened(url: String?, type: String?, caption: String?)`              | function `InAppChatView.EventsListener.onChatAttachmentPreviewOpened(url: String?, type: String?, caption: String?)`                       |
| function `InAppChatFragment.setLanguage(locale: Locale)`                                                                      | function `InAppChatFragment.setLanguage(language: LivechatWidgetLanguage)`                                                                 |
| function `InAppChatFragment.EventsListener.onChatLoaded(controlsEnabled: Boolean)`                                            | function `InAppChatFragment.EventsListener.onChatLoadingFinished(result: LivechatWidgetResult<Unit>)`                                      |
| function `InAppChatFragment.EventsListener.onChatDisconnected()`                                                              | function `InAppChatFragment.EventsListener.onChatConnectionPaused(result: LivechatWidgetResult<Unit>)`                                     |
| function `InAppChatFragment.EventsListener.onChatReconnected()`                                                               | function `InAppChatFragment.EventsListener.onChatConnectionResumed(result: LivechatWidgetResult<Unit>)`                                    |
| function `InAppChatFragment.EventsListener.onChatWidgetThemeChanged(widgetThemeName: String)`                                 | function `InAppChatFragment.EventsListener.onChatWidgetThemeChanged(result: LivechatWidgetResult<String?>)`                                |
| function `InAppChatFragment.EventsListener.onChatViewChanged(widgetView: InAppChatWidgetView)`                                | function `InAppChatFragment.EventsListener.onChatViewChanged(widgetView: LivechatWidgetView)`                                              |
| function `InAppChatFragment.EventsListener.onAttachmentPreviewOpened(url: String?, type: String?, caption: String?): Boolean` | function `InAppChatFragment.EventsListener.onChatAttachmentPreviewOpened(url: String?, type: String?, caption: String?): Boolean`          |

## Migration from '6.7.x' to '7.x.x'

> Geofencing feature is **DEPRECATED** and not supported from SDK version [7.0.0](https://github.com/infobip/mobile-messaging-sdk-huawei/releases) onwards.

Since Geofencing feature is deprecated, you might have geo messages table remain on devices database (if you used this feature). To remove the table, you can implement the following code:
```SQL
    SQLiteDatabase db = this.getWritableDatabase();
    db.execSQL("DROP TABLE IF EXISTS geo_messages");
```

Scheduled jobs for Geofencing are removed from the system and no longer supported:
* GEO_TRANSITION_JOB_ID
* GEO_CONSISTENCY_JOB_ID

## Migration from '6.2.x' to '6.3.x'

### Changes for the in-app chat

Version [6.3.0](https://github.com/infobip/mobile-messaging-sdk-huawei/releases/tag/6.3.0) onwards introduces following changes:

- added public function `InAppChatView.EventsListener.onChatWidgetThemeChanged(widgetThemeName)` to detect when Livechat widget theme is changed
- added public variable `WidgetInfo.themeNames`
- added public variable `WidgetInfo.multiChannelConversationEnabled`
- renamed public variable `WidgetInfo.callsAvailable` to `WidgetInfo.callsEnabled`
- removed public variable `WidgetInfo.language`
- removed public variable `InAppChatStyle.isIbDefaultTheme`
- removed public variable `InAppChatToolbarStyle.isIbDefaultTheme`

## Migration from `5.x` to `6.x`

Added support for the [Full-Featured In-App notifications](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In-app-notifications#full-featured-in-app-notifications). This feature is disabled by default, check [Enabling Full-featured In-Apps](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In-app-notifications#enabling-full-featured-in-apps).
> **Notice:**  If you enabled the Full-features In-App feature, JavaScript will be enabled for the webView.

### Changes to the in-app notifications

- Original `InAppView` was renamed to `InAppNativeView`.
```java
//old
void buttonPressedFor(@NonNull InAppView inAppView, @NonNull Message message, NotificationCategory category, @NonNull NotificationAction action);

//new
void buttonPressedFor(@NonNull InAppNativeView inAppView, @NonNull Message message, NotificationCategory category, @NonNull NotificationAction action);
```

## Migration from `4.x` to `5.x`

### Changes for the in-app chat

Version [5.0.0](https://github.com/infobip/mobile-messaging-sdk-huawei/releases/tag/5.0.0) onwards introduces following changes:

- added public function `InAppChatView.EventsListener.onChatReconnected()` to detect when chat is reconnected
- removed public variable `InAppChatView.isChatLoaded`.


## Migration from `3.x` to `4.x`

Starting from [4.0.0](https://github.com/infobip/mobile-messaging-sdk-huawei/releases/tag/4.0.0) version, we introduced new possibilities in `InAppChat` integration and customization.  Also few dependencies are needed, if you do not have them already, when you include library as @aar:
```
dependencies {
    ...
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:+'
    implementation 'androidx.databinding:viewbinding:+'
    implementation 'androidx.lifecycle:lifecycle-runtime-ktx:+'
}
```

### Changes for the in-app chat

- Original `InAppChatView` was renamed to `InAppChatScreen`
```java
//old
InAppChat.getInstance(context).inAppChatView().show()
//new
InAppChat.getInstance(context).inAppChatScreen().show()
```

- We introduced new [`InAppChatView` android View](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/In%E2%80%90app-chat#display-in-app-chat-as-view) which you can embed into your Activity or Fragment

### Changes for the in-app chat customizations

We introduced [new approach to customize In-app chat](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/In%E2%80%90app-chat#customize-in-app-chat), where we added many new attributes to be customized. Simultaneously we have deprecated old customization approach, while there is still fallback to the old customization attributes when the new ones are not present.

Deprecated approach:
```xml
<resources>
    <style name="IB_AppTheme.Chat">
        <item name="colorPrimary">@color/colorPrimary</item> <!-- DEPRECATED | color of toolbar background and send chat button tint -->
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item> <!-- DEPRECATED | color of status / notification bar -->
        <item name="colorControlNormal">@android:color/white</item> <!-- DEPRECATED | color of navigation icon in toolbar -->
        <item name="titleTextColor">@android:color/white</item> <!-- DEPRECATED | color of toolbar title text -->
    </style>
</resources>
```

```xml
<resources>
    <style name="IB_AppTheme.ChatAttach">
        <item name="colorPrimary">@color/colorPrimary</item> <!-- DEPRECATED | color of toolbar background -->
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item> <!-- DEPRECATED | color of status / notification bar -->
        <item name="colorControlNormal">@android:color/white</item> <!-- DEPRECATED | color of navigation icon in toolbar -->
        <item name="titleTextColor">@android:color/white</item> <!-- DEPRECATED | color of toolbar title text -->
    </style>
</resources>
```

is equals to new approach

```xml
<resources>
    <style name="IB_AppTheme.Chat">
        <item name="ibChatToolbarStyle">@style/InAppChat.Demo.Toolbar</item> <!-- In-app chat toolbar style -->
        <item name="ibChatAttachmentToolbarStyle">@style/InAppChat.Demo.Toolbar</item> <!-- In-app chat attachment preview toolbar style -->
    </style>

    <style name="Demo"/>

    <style name="InAppChat.Demo.Toolbar" parent="Demo">
        <item name="ibChatToolbarBackgroundColor">@color/colorPrimary</item> <!-- color of toolbar background and send chat button tint -->
        <item name="ibChatStatusBarBackgroundColor">@color/colorPrimaryDark</item> <!-- color of status / notification bar -->
        <item name="ibChatNavigationIconTint">@android:color/white</item> <!-- color of navigation icon in toolbar -->
        <item name="ibChatTitleTextColor">@android:color/white</item> <!-- color of toolbar title text -->
    </style>
</resources>
```

## Migration from `2.x` to `3.x`

Starting from `3.0.0-rc` version we've migrated library to [AndroidX](https://developer.android.com/jetpack/androidx/migrate), changed `com.huawei.agconnect:agcp` to `1.6.0.300` version which has some breaking changes. For release version `3.0.0` we've added back geofencing module and updated `com.huawei.hms:location` to `6.8.0.300` version, please check [Geofencing docs](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/Geofencing-API) to see the required permissions and options for requesting them properly.

### Changes in Android SDK versions:
* minSdkVersion was changed from 17 to 19
* compileSdkVersion was changed from 28 to 33
* targetSdkVersion was changed from 28 to 33

### Changes for Geofencing feature:
In this version location permissions are provided, so merged manifest should have this permission automatically added:
```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

For more information about Geofencing usage, please check [Geofencing docs](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/Geofencing-API)

### Security improvements

* We have removed deprecated ECB cryptor from our SDK, so if you have installations of the application with MobileMessaging SDK version < [2.0.0](https://github.com/infobip/mobile-messaging-sdk-huawei/releases/tag/2.0.0), follow [this article](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/ECB-Cryptor-migration) to migrate encrypted data using the new cryptor.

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
