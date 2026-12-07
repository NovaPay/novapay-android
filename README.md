# NovaPay Android SDK

A powerful and secure payment processing SDK for Android applications that enables seamless integration of various payment methods.

## 📦 Installation

### Remote Repository (Recommended)

1. Add the NovaPay repository to your `settings.gradle`:
    ```gradle
    dependencyResolutionManagement {
        repositories {
            google()
            mavenCentral()
            // Add NovaPay repository
            maven {
                url = uri("https://storage.googleapis.com/np_public")
            }
        }
    }
    ```
2. Add the dependency in your module's `build.gradle`:
    ```gradle
    implementation("ua.novapay:sdk:1.5.0")
    ```

## 🚀 Getting Started

### Initialization

Initialize the SDK once in your `Application.onCreate()`, before showing any sheet:

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        PaymentSdk.initialize(
            context = this,
            environment = EnvironmentType.PRODUCTION, // Options: PRODUCTION, STAGING, DEVELOPMENT(baseUrl)
            language = LanguageType.UK // Options: UK, EN
        )
    }
}
```

Register your `Application` class in `AndroidManifest.xml`:

```xml
<application
    android:name=".App"
    ... >
```

## 💳 Features

### Payment Sheet

The SDK provides a ready-to-use payment sheet that handles the complete payment flow:

```kotlin
PaymentSdk.showPaymentSheet(
    fragmentActivity = activity,
    sessionIds = sessionIds, // List<String>: session IDs received from server's /init endpoint
    merchantId = merchantId,
    merchantName = merchantName,
    themeMode = SdkThemeMode.SYSTEM, // Options: LIGHT, DARK, SYSTEM
    paymentSheetStatus = { result ->
        // result.sessionId, result.orderNumber, result.status
        when (val status = result.status) {
            is PaymentSheetStatus.Completed -> {
                // Session status received, status.status: SessionStatusType
                when (status.status) {
                    SessionStatusType.PAID, SessionStatusType.HOLDED -> {
                        // Success, no polling needed
                    }
                    SessionStatusType.FAILED, SessionStatusType.VOIDED -> {
                        // Failure, no polling needed
                    }
                    else -> {
                        // Intermediate status (e.g. PROCESSING)
                        // ✅ Start status polling: PaymentSdk.startSessionsStatusPooling(result.sessionId)
                    }
                }
            }
            is PaymentSheetStatus.Failed -> {
                // Server rejected the payment (HTTP 4xx), status.error: String
                // ❌ No polling needed
            }
            is PaymentSheetStatus.Error -> {
                // Payment outcome is unknown, status.error: String
                // ✅ Start status polling: PaymentSdk.startSessionsStatusPooling(result.sessionId)
            }
            is PaymentSheetStatus.Canceled -> {
                // User closed the sheet
                // ❌ No polling needed
            }
        }
    },
    on3DsRequired = {
        PaymentSdk.show3DsScreen(activity)
    }
)
```

#### Payment results

| Status | Meaning | Call `startSessionsStatusPooling`? | What to do |
|--------|---------|:---:|------------|
| `Completed(status)` | The SDK got the session status (`SessionStatusType`). It may be final (`PAID`, `HOLDED`, `FAILED`, `VOIDED`) or intermediate (e.g. `PROCESSING`). **`Completed` does not mean success**: check `status` | ✅ **Only if intermediate** | `PAID` / `HOLDED`: show success. `FAILED` / `VOIDED`: show failure. Any other status: poll until a final one |
| `Error(error)` | The outcome is unknown: timeout (`"Session Timeout"`), network error, HTTP 5xx, or the status could not be fetched | ✅ **Yes** | **Do not treat as failed**: the payment may still have been processed. Poll the status (or check it on your server) |
| `Failed(error)` | The server rejected the payment request (HTTP 4xx). `error` is the message from the server | ❌ No | Show the error; the payment was **not** made |
| `Canceled` | The user closed the payment sheet | ❌ No | — |

> ⚠️ **Since 1.4.1** `PaymentSheetStatus` has a new subtype `Error`. Errors that used to come as `Failed` (timeouts, network and server errors) now come as `Error`. An exhaustive `when` over `PaymentSheetStatus` must add an `is PaymentSheetStatus.Error` branch, or it will not compile.

### Supported Payment Methods

- 💳 Manual card payments
- 👛 Wallet card
- 🏷️ Google Pay

### Session Management

> **When to poll:** start `startSessionsStatusPooling` only after `PaymentSheetStatus.Error`, or after `PaymentSheetStatus.Completed` with an intermediate status (not `PAID`, `HOLDED`, `FAILED`, `VOIDED`) from `showPaymentSheet`. After `Failed`, `Canceled` or `Completed` with a final status polling is not needed.

The flow requests the session status every second for up to 5 minutes and emits `PaymentSheetStatus`:

- `Completed(status)` every second with the current status. While the payment is in progress the status is intermediate (e.g. `PROCESSING`).
- `Failed(error)` if the session status became `FAILED` and the server returned a reason. Without a reason `FAILED` comes as `Completed(FAILED)`.
- `Error(error)` if the status could not be fetched. The outcome is still unknown: check the payment on your server.

The flow stops by itself on `PAID`, `HOLDED`, `Failed` or after 5 minutes. On `VOIDED` it keeps polling, so **call `stopSessionsStatusPooling()` as soon as you get a final status**, and when the screen is closed:

```kotlin
lifecycleScope.launch {
    PaymentSdk.startSessionsStatusPooling(sessionId).collect { status ->
        when (status) {
            is PaymentSheetStatus.Completed -> when (status.status) {
                SessionStatusType.PAID, SessionStatusType.HOLDED -> {
                    PaymentSdk.stopSessionsStatusPooling()
                    // Show success
                }
                SessionStatusType.FAILED, SessionStatusType.VOIDED -> {
                    PaymentSdk.stopSessionsStatusPooling()
                    // Show failure
                }
                else -> Unit // Intermediate status, keep waiting
            }
            is PaymentSheetStatus.Failed -> {
                PaymentSdk.stopSessionsStatusPooling()
                // Show failure: status.error
            }
            is PaymentSheetStatus.Error -> {
                PaymentSdk.stopSessionsStatusPooling()
                // Outcome unknown: check the payment on your server
            }
            is PaymentSheetStatus.Canceled -> Unit
        }
    }
}
```

Stop sessions status pooling:

```kotlin
PaymentSdk.stopSessionsStatusPooling()
```

### Wallet Sheet

The SDK provides settings for managing payment methods and preferences:

```kotlin
PaymentSdk.showWalletSheet(
    context = this@MainActivity,
    token = token,
    themeMode = SdkThemeMode.SYSTEM,
    onDismiss = {
        // Handle dismiss screen
    }
)
```

### Payout Sheet

The SDK provides initiating a payout process:

```kotlin
PaymentSdk.showPayoutSheet(
    context = activity,
    sessionId = "your_session_id", // Session ID received from server's /init-payout endpoint
    themeMode = SdkThemeMode.SYSTEM, // Options: LIGHT, DARK, SYSTEM
    payoutSheetStatus = { status -> 
        // Handle session status updates
        when (status) {
            is PayoutSheetStatus.Completed -> { 
                // Handle complete 
            }
            is PayoutSheetStatus.Failed -> {
                // Handle error message 
            }
            is PayoutSheetStatus.Canceled -> {
                // Handle canceled 
            }
        }
    })
```

## 📱 Integration Example

```kotlin
class YourActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // SDK is already initialized in Application.onCreate() (see "Initialization")

        // Show payment sheet
        PaymentSdk.showPaymentSheet(
            fragmentActivity = this,
            sessionIds = sessionIds,
            merchantId = merchantId,
            merchantName = merchantName,
            themeMode = SdkThemeMode.SYSTEM, // Options: LIGHT, DARK, SYSTEM
            paymentSheetStatus = { result ->
                when (val status = result.status) {
                    is PaymentSheetStatus.Completed -> when (status.status) {
                        SessionStatusType.PAID, SessionStatusType.HOLDED -> handleSuccess(result.sessionId)
                        SessionStatusType.FAILED, SessionStatusType.VOIDED -> handleFailure(message = status.status.name)
                        // Intermediate status (e.g. PROCESSING): poll until final
                        // (see "Session Management" for handling polling results)
                        else -> pollSessionStatus(result.sessionId)
                    }
                    // Outcome unknown: poll before showing a result
                    is PaymentSheetStatus.Error -> pollSessionStatus(result.sessionId)
                    // Final results: no polling
                    is PaymentSheetStatus.Failed -> handleFailure(message = status.error)
                    is PaymentSheetStatus.Canceled -> handleCancel(result.sessionId)
                }
            },
            on3DsRequired = {
                PaymentSdk.show3DsScreen(this)
            }
        )
    }

    private fun pollSessionStatus(sessionId: String) {
        lifecycleScope.launch {
            PaymentSdk.startSessionsStatusPooling(sessionId).collect { status ->
                // Handle statuses and stop polling on a final one, see "Session Management"
            }
        }
    }
}
```

## ⚙️ Requirements

- Android API level 21+
- Google Play Services (for Google Pay)
- Internet permission in `AndroidManifest.xml`:
    ```xml
    <uses-permission android:name="android.permission.INTERNET" />
    ```
- Meta-data in AndroidManifest.xml to enable Google Pay:
   ```xml
    <meta-data
    android:name="com.google.android.gms.wallet.api.enabled"
    android:value="true" />
    ```

## 🛡️ ProGuard / R8 Rules

If you use ProGuard or R8, add the following rules to your `proguard-rules.pro` file:

```pro
-keep class ua.novapay.sdk.presentation.** { *; }
-keep class ua.novapay.sdk.domain.model.** { *; }
-keep class ua.novapay.sdk.data.model.** { *; }
-keep class ua.novapay.sdk.data.cache.bd.entity.** { *; }
-keep class ua.novapay.sdk.data.interceptor.** { *; }
-dontwarn java.lang.invoke.StringConcatFactory
```

## 🌍 Environment Configuration

| Environment | Description |
|------------|-------------|
| `EnvironmentType.DEVELOPMENT(baseUrl)` | Development and testing environment with a custom base URL |
| `EnvironmentType.STAGING` | Pre-production testing environment |
| `EnvironmentType.PRODUCTION` | Production environment |

## 🔒 Security Features

- Secure handling of sensitive payment information
- HTTPS communication
- Optional card details storage
- Comprehensive error handling through status callbacks

## 📞 Support

For technical support or questions, please contact NovaPay support team.

## 📄 License

This SDK is proprietary software. Usage terms and conditions are defined in your license agreement.

---

For detailed implementation examples and advanced features, please refer to the example app included in the SDK package. 
