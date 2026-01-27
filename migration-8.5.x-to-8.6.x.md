# Migration from '8.5.x' to '8.6.x'

## Changes for the in-app chat

Version [8.6.0](https://github.com/infobip/mobile-messaging-sdk-huawei/releases/tag/8.6.0) onwards introduces following changes:

### Deprecated:

The following attributes are deprecated and will be removed in a future major version. They remain functional but are replaced by more consistently named alternatives:

| Deprecated Attribute                               | Replacement                                           | Migration                      |
|----------------------------------------------------|-------------------------------------------------------|--------------------------------|
| `ibChatNetworkConnectionErrorLabelBackgroundColor` | `ibChatNetworkConnectionErrorBackgroundColor`         | Simple rename in XML theme     |
| `InAppChatStyle.networkConnectionText`             | `InAppChatStyle.networkConnectionErrorText`           | Simple property rename in code |
| `InAppChatStyle.networkConnectionTextRes`          | `InAppChatStyle.networkConnectionErrorTextRes`        | Simple property rename in code |
| `InAppChatStyle.networkConnectionTextAppearance`   | `InAppChatStyle.networkConnectionErrorTextAppearance` | Simple property rename in code |
| `InAppChatStyle.networkConnectionTextColor`        | `InAppChatStyle.networkConnectionErrorTextColor`      | Simple property rename in code |

### Migration Examples:

**XML Theme Migration:**

Before:
```xml
<style name="MyChat" parent="IB.Chat">
    <item name="ibChatNetworkConnectionErrorLabelBackgroundColor">@color/error_red</item>
</style>
```

After:
```xml
<style name="MyChat" parent="IB.Chat">
    <item name="ibChatNetworkConnectionErrorBackgroundColor">@color/error_red</item>
</style>
```

**Kotlin Programmatic Migration:**

Before:
```kotlin
val style = InAppChatStyle(
    networkConnectionText = "No internet connection.",
    networkConnectionTextColor = Color.WHITE,
    // ... other properties
)
InAppChat.getInstance(context).setTheme(
    InAppChatTheme(chatStyle = style, /* ... */)
)
```

After:
```kotlin
val style = InAppChatStyle(
    networkConnectionErrorText = "No internet connection.",
    networkConnectionErrorTextColor = Color.WHITE,
    networkConnectionErrorBackgroundColor = Color.parseColor("#CF182E"),
    networkConnectionErrorIcon = R.drawable.ic_network_error,
    networkConnectionErrorIconVisible = true,
    // ... other properties
)
InAppChat.getInstance(context).setTheme(
    InAppChatTheme(chatStyle = style, /* ... */)
)
```

<details>
<summary>Java</summary>

Before:
```java
InAppChatStyle style = new InAppChatStyle();
style.setNetworkConnectionText("No internet connection.");
style.setNetworkConnectionTextColor(Color.WHITE);
// ... other setters

InAppChat.getInstance(context).setTheme(
    new InAppChatTheme(/* ... */, style, /* ... */)
);
```

After:
```java
InAppChatStyle style = new InAppChatStyle();
style.setNetworkConnectionErrorText("No internet connection.");
style.setNetworkConnectionErrorTextColor(Color.WHITE);
style.setNetworkConnectionErrorBackgroundColor(Color.parseColor("#CF182E"));
style.setNetworkConnectionErrorIcon(R.drawable.ic_network_error);
style.setNetworkConnectionErrorIconVisible(true);
// ... other setters

InAppChat.getInstance(context).setTheme(
    new InAppChatTheme(/* ... */, style, /* ... */)
);
```
</details>