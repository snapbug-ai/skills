# Snapbug on Android (native app)

Requirements: an app module applying `com.android.application`, and a toolchain at or above this floor:

| What | Minimum | Where |
| --- | --- | --- |
| `minSdk` | 23 | app module |
| `compileSdk` | 36 | app module |
| Android Gradle plugin | 8.6.0 | `settings.gradle(.kts)` or the root build file |
| Gradle wrapper | 8.7 | `gradle/wrapper/gradle-wrapper.properties` |
| Kotlin Gradle plugin | 2.2 | `org.jetbrains.kotlin.android`; with AGP 9's built-in Kotlin, the AGP version already satisfies it |

Raise only what is below the minimum, and never lower anything. List every toolchain upgrade explicitly in your final summary.

Expect the debug APK to grow by tens of megabytes (the inspector transport and the overlay UI). A minified release (R8, `isMinifyEnabled = true`) grows by only tens of kilobytes. Without minification the no-op twin still brings the libraries its API names (Ktor, gRPC, Room), a couple of megabytes. Mention this to the user.

## 1. Dependencies

Edit the **app module** (the one applying `com.android.application`), not the root build file.

If the project has `gradle/libs.versions.toml`, merge these entries into its existing `[versions]` and `[libraries]` tables. Do not add a second table header: that is invalid TOML.

```toml
[versions]
snapbug = "1.0.10"

[libraries]
snapbug = { module = "ai.snapbug:snapbug", version.ref = "snapbug" }
snapbug-no-op = { module = "ai.snapbug:snapbug-no-op", version.ref = "snapbug" }
```

```kotlin
dependencies {
    debugImplementation(libs.snapbug)
    releaseImplementation(libs.snapbug.no.op)
}
```

Gradle turns `-` into `.` in catalog accessors, so `snapbug-no-op` becomes `libs.snapbug.no.op`, not `libs.snapbug.noOp`.

Without a catalog, Kotlin DSL (`build.gradle.kts`):

```kotlin
dependencies {
    debugImplementation("ai.snapbug:snapbug:1.0.10")
    releaseImplementation("ai.snapbug:snapbug-no-op:1.0.10")
}
```

Groovy (`build.gradle`):

```groovy
dependencies {
    debugImplementation 'ai.snapbug:snapbug:1.0.10'
    releaseImplementation 'ai.snapbug:snapbug-no-op:1.0.10'
}
```

The artifacts come from Maven Central. Make sure `mavenCentral()` is present in `dependencyResolutionManagement.repositories` (in `settings.gradle(.kts)`) or in the module's `repositories`.

If the app has build types other than `debug` and `release` (for example `staging`, `qa`), add the matching line for each one: `stagingImplementation(...)` with the live artifact for internal builds that testers use, and the no-op one for builds that go to end users. If you are unsure which is which, ask the user.

## 2. Start the SDK

Find the launcher Activity: the one with the `android.intent.action.MAIN` + `android.intent.category.LAUNCHER` intent filter in `AndroidManifest.xml`. In its `onCreate`, right after `super.onCreate(savedInstanceState)`:

```kotlin
import io.snapbug.sdk.Snapbug
import io.snapbug.sdk.start

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Snapbug.start(this)
        // ... existing code
    }
}
```

`import io.snapbug.sdk.start` is the extension function that provides `Snapbug.start`. It is required, even though some IDEs show it as unused.

In a Java Activity, call `SnapbugStartKt.start(Snapbug.Companion, this, config -> kotlin.Unit.INSTANCE);`. If the project has any Kotlin at all, a one-line Kotlin helper is cleaner. If the project is Java-only, use the Java form.

If the app has a splash or router Activity that finishes immediately, put the call in the first Activity that stays on screen, and tell the user which one you chose.

This one line enables every plugin (network, logs, crashes, database, analytics, device info, deep links, files, preferences) and the floating bubble. Leave the default configuration alone unless the user asked for something.

## 3. Network capture

The SDK cannot see HTTP traffic on its own: hook each client the app builds. The classes are already in the all-in-one artifact, so do **not** add more dependencies.

OkHttp (also covers Retrofit, Coil and Glide when they use the app's `OkHttpClient`):

```kotlin
import io.snapbug.sdk.okhttp.SnapbugOkhttpInterceptor

val client = OkHttpClient.Builder()
    .addInterceptor(authInterceptor)              // existing interceptors stay first
    .addInterceptor(SnapbugOkhttpInterceptor())   // Snapbug goes after them
    // ... rest of the existing configuration
    .build()
```

Add it as the **last** `addInterceptor` call, so it sees the final request headers (auth and others). Use `addInterceptor`, not `addNetworkInterceptor`. In a DI module (Hilt, Koin, Dagger) that provides the `OkHttpClient`, edit that provider.

Ktor client:

```kotlin
import io.snapbug.sdk.ktor.SnapbugKtorPlugin

val client = HttpClient(OkHttp) {
    install(SnapbugKtorPlugin)
}
```

## 4. Database

The Database tab shows only what the app hands over. Nothing appears by default.

**Room:** register each database where it is built. Queries from the inspector then go through Room's own connection, which avoids WAL locking issues:

```kotlin
import io.snapbug.sdk.database.room.snapbugRegisterDatabase

val db = Room.databaseBuilder(context, AppDatabase::class.java, "app.db").build()
snapbugRegisterDatabase("app.db", db)
```

For Room 3 (`androidx.room3`), import from `io.snapbug.sdk.database.room3` instead.

**SQLite without Room** (SQLDelight, `SQLiteOpenHelper`, …): these files appear only if the start call scans the app's `databases/` folder. Despite its name, `room()` is that scan, and it lists every SQLite file there:

```kotlin
import io.snapbug.sdk.database.room.room

Snapbug.start(this) {
    database { room() }
}
```

This is configuration, so do not add it on your own. Tell the user the Database tab stays empty for non-Room databases, and add it if they want it. A database stored outside `databases/` (a custom path, Realm, ObjectBox) does not appear at all.

## 5. Analytics

Nothing is sent automatically: the app's own events reach the Analytics tab only through `Snapbug.analytics(...)`. Wire it only where the app already has a single tracking point (its own `AnalyticsTracker`, or one wrapper around Firebase, Amplitude, Segment or AppMetrica). Forward each event there, next to the real call, with the provider's name as the label:

```kotlin
import io.snapbug.sdk.Snapbug
import io.snapbug.sdk.plugins.analytics.analytics
import io.snapbug.sdk.plugins.analytics.model.AnalyticsEvent
import io.snapbug.sdk.plugins.analytics.model.analyticsProperty

fun logEvent(name: String, params: Map<String, String>) {
    firebaseAnalytics.logEvent(name, params.toBundle())   // existing call stays
    Snapbug.analytics("firebase").logEvents(
        AnalyticsEvent(name, params.map { (k, v) -> k analyticsProperty v }),
    )
}
```

`import io.snapbug.sdk.plugins.analytics.analytics` is the extension that provides `Snapbug.analytics`. It is required. Property values are strings, so convert numbers with `toString()`. The no-op twin has the same API, so the call stays in release and does nothing there.

If events are sent from many screens with no shared wrapper, do not add Snapbug calls across the screens. Tell the user analytics needs one tracking point, and leave it.

## 6. Crashes and logs

No code needed:

- **Crashes.** Uncaught Java and Kotlin exceptions on any thread are caught after `Snapbug.start`. The report is saved on the device and reaches the Crashes tab the next time the app connects to the inspector, so after a crash the user restarts the app and connects. The handler chains to the one installed before it, so Crashlytics and similar keep working.
- **Logs.** The app's own logcat output (`Log.*`, Timber, `println`) streams to the Logs tab from `Snapbug.start` on.

## 7. Verify

```bash
./gradlew :app:assembleDebug :app:assembleRelease
```

Replace `:app` with the real module path. Both must succeed. A `Duplicate class` error in release means a per-plugin Snapbug artifact was added: remove it and keep only the `snapbug` / `snapbug-no-op` pair. `incompatible Kotlin metadata version` (or a similar Kotlin version error) means the app's Kotlin is older than the SDK needs. Tell the user to upgrade the Kotlin Gradle plugin (2.2 or later) instead of downgrading Snapbug.

To confirm the swap, list the release APK's classes (`apkanalyzer dex packages app/build/outputs/apk/release/*.apk`, or `dexdump` on its `classes*.dex`): `io.snapbug` classes are expected, `org.webrtc` classes or `libjingle_peerconnection_so.so` mean the live SDK leaked into release.

If release fails only on signing, `:app:compileReleaseKotlin` is enough to prove the no-op swap compiles.

## Not covered here

- **Compose overlay instead of the system bubble.** `Snapbug.start(this) { overlay = OverlayMode.FAB }` needs `SnapbugDebugFeedbackSdk.Overlay()` (`io.snapbug.sdk.debugfeedback`) in the Compose tree. Only do this if the user asks.
- **Release builds that should still send bug reports** to a cloud inbox (`snapbug-lite`). This needs an ingest key from the user. See https://snapbug.ai/docs/getting-started.
