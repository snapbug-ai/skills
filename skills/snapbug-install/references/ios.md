# Snapbug on iOS (native Swift app)

Requirements: iOS 15 or later. Simulators must run on Apple silicon (the framework has no `x86_64` simulator slice).

Choose the install path in this order:

1. The app uses **Compose Multiplatform** for its iOS UI: use the Kotlin Multiplatform path at the end of this file. The XCFramework embeds its own Compose runtime and would clash with the app's (duplicate symbols).
2. Otherwise, use **Swift Package Manager**, even when the app already has a `Podfile`: SPM packages and pods coexist in one project. CocoaPods trunk became read-only on December 2, 2026, so the `Snapbug` pods are frozen at 1.0.8 and every newer SDK ships only through SPM. Use the CocoaPods section only if the user explicitly asks for pods and accepts 1.0.8.

## Swift Package Manager

Add the package `https://github.com/snapbug-ai/snapbug-ios` and its `Snapbug` library product to the app target. With XcodeGen or Tuist, edit their manifest instead of `project.pbxproj`. Editing `project.pbxproj` by hand is a last resort: if you cannot add the package safely, tell the user to do it from Xcode (**File → Add Package Dependencies…**) and continue with the code steps. In a `Package.swift` manifest:

```swift
.package(url: "https://github.com/snapbug-ai/snapbug-ios", from: "1.0.10")
```

SPM has no per-configuration dependencies, so guard the call site yourself: wrap `Snapbug.start()` in `#if DEBUG … #endif`. The framework still ships in Release, but the SDK never starts there.

## CocoaPods (frozen at 1.0.8)

Only on the user's explicit request. In the `Podfile`, inside the app target, add both lines:

```ruby
pod 'Snapbug',       '~> 1.0.8', :configurations => ['Debug']
pod 'Snapbug-no-op', '~> 1.0.8', :configurations => ['Release']
```

Both lines are required. With only the first one, the Release configuration has no `Snapbug` module and fails to compile. If the project has extra configurations (for example `Staging`), put a configuration in the live list only if internal testers install builds made from it. Anything that can reach the App Store goes in the no-op list. If you are unsure, ask the user.

Keep the target's existing `use_frameworks!` setting. Then run `pod install` (it needs network access to CocoaPods trunk) and keep using the `.xcworkspace`.

Both pods provide a module named `Snapbug`, and CocoaPods builds both in every configuration. Warnings like `Multiple targets match implicit dependency for linker flags '-framework Snapbug'` and `'Snapbug-no-op' is missing a dependency on 'Snapbug'` are therefore expected and harmless. Do not try to fix them.

## Start the SDK

Call `Snapbug.start()` once at launch. The SDK waits for the first window scene and attaches the floating bubble to it (it also works when started from `App.init()`).

SwiftUI: in the `App`'s `init()`. If it already has an `init()`, add the call inside it.

```swift
import Snapbug
import SwiftUI

@main
struct MyApp: App {
    init() {
        #if DEBUG
        Snapbug.start()
        #endif
    }

    var body: some Scene {
        WindowGroup { ContentView() }
    }
}
```

UIKit: in `application(_:didFinishLaunchingWithOptions:)`, before `return true`, inside the same `#if DEBUG` guard.

Only on the frozen CocoaPods path may the guard be dropped: there the Release build links the no-op pod, and the call does nothing.

## Info.plist keys (required)

Add these two keys to the app's Info.plist, unless they are already present. Where the keys go:

- If the target has `GENERATE_INFOPLIST_FILE = YES` and no Info.plist file of its own, add them as build settings `INFOPLIST_KEY_NSMicrophoneUsageDescription` and `INFOPLIST_KEY_NSCameraUsageDescription`.
- With XcodeGen or Tuist, add them to the manifest (XcodeGen: `info.properties` in `project.yml`). Otherwise the next generate erases them.

 iOS kills the app outright when it touches the camera or the microphone without a usage string, and that looks like a crash in the SDK.

```xml
<key>NSMicrophoneUsageDescription</key>
<string>The microphone is used to narrate bug report recordings.</string>
<key>NSCameraUsageDescription</key>
<string>The camera is used to scan the Snapbug pairing QR code.</string>
```

If the app already has one of these keys, keep its existing text.

## Network capture

Swift `URLSession` traffic is not captured automatically (no swizzling). The `Snapbug` package ships drop-in helpers instead. They stay in Release builds, but without `Snapbug.start()` there is no inspector to send to:

```swift
import Snapbug

let (data, response) = try await SnapbugURLSession.data(for: request)   // or data(from: url)
// pass session: when the app uses its own URLSession: SnapbugURLSession.data(for: request, session: apiSession)
```

Apply it only where the app has one place that performs its requests (an API client or a request executor around `URLSession.data(for:)`): replace that one call. Pass the app's own `URLSession` as `session:` if it has one. Do not rewrite calls scattered across screens, and do not touch `dataTask` completion-handler code, Alamofire, or image loaders; if there is no single place, skip it and say in your final summary that network requests will not appear in the inspector. A Kotlin Multiplatform Ktor client is hooked with `install(SnapbugKtorPlugin)` (`import io.snapbug.sdk.ktor.SnapbugKtorPlugin`).

## Analytics

Nothing is sent automatically. Wire it only where the app already has a single tracking point (its own tracker, or one wrapper around Firebase, Amplitude, Segment or AppMetrica). Forward each event there, next to the real call, with the provider's name as the label. The analytics API comes from the Kotlin framework that `import Snapbug` re-exports, under the module name `SnapbugSDK`:

```swift
import Snapbug

func logEvent(_ name: String, _ params: [String: String]) {
    Analytics.logEvent(name, parameters: params)   // existing call stays
    SnapbugSDK.Snapbug.Companion.shared.analytics(analyticsTableId: "firebase").logEvents(events_: [
        AnalyticsEvent(
            eventName: name,
            properties_: params.map { AnalyticsPropertiesConfig(name: $0.key, value: $0.value) }
        ),
    ])
}
```

Write `SnapbugSDK.Snapbug`, not `Snapbug`: the bare name is the Swift wrapper that only has `start()`. Values are strings. With SPM, put it inside the same `#if DEBUG` guard as `Snapbug.start()`. On the frozen CocoaPods path the Release no-op pod has the same API, so the call may stay unguarded.

If events are sent from many screens with no shared wrapper, do not add Snapbug calls across the screens. Tell the user analytics needs one tracking point, and leave it.

## Crashes, logs and database

- **Crashes**: no code needed. Swift runtime traps (`fatalError`, force unwrap, out-of-range index), uncaught `NSException`s and fatal signals are caught after `Snapbug.start()`. The report is saved on the device and reaches the Crashes tab the next time the app connects, so after a crash the user restarts the app and connects. Previously installed handlers keep running.
- **Logs**: no code needed. `print` and `NSLog` (stdout and stderr) stream to the Logs tab. `os_log` and `Logger` (unified logging) are **not** captured. If the app logs through `Logger`, tell the user those lines will not appear. Do not rewrite the app's logging.
- **Database**: the iOS SDK has no database plugin, so the Database tab stays empty (Core Data, GRDB, SQLite, Realm alike). Say so if the user asks.

## Verify

```bash
xcodebuild -workspace App.xcworkspace -scheme App -configuration Debug -sdk iphonesimulator ARCHS=arm64 CODE_SIGNING_ALLOWED=NO build
xcodebuild -workspace App.xcworkspace -scheme App -configuration Release -sdk iphonesimulator ARCHS=arm64 CODE_SIGNING_ALLOWED=NO build
```

`ARCHS=arm64` is needed because the framework has no Intel simulator slice.

With SPM, check that every `Snapbug.start()` call sits inside `#if DEBUG`. On the frozen CocoaPods path a green Release build does not prove the swap on its own, because both pods are compiled: `Snapbug.framework` inside `<App>.app/Frameworks/` should be about 7 MB (no-op), and about 31 MB means the live SDK leaked into Release.

Use `-project App.xcodeproj` instead of `-workspace` for SPM projects without a workspace. Use the app's real scheme name from `xcodebuild -list`, not the `Pods-…` one. Without Xcode in this environment, say that the build was not verified.

## Kotlin Multiplatform path (Compose Multiplatform apps)

Add the Kotlin artifact to `iosMain` of the shared module that builds the iOS framework:

```kotlin
kotlin {
    sourceSets {
        iosMain.dependencies {
            implementation("ai.snapbug:snapbug:1.0.10")
        }
    }
}
```

Kotlin/Native has no debug/release dependency split. Ask the user how they tell internal builds from App Store builds (often a Gradle property passed by the Xcode build phase). Use `ai.snapbug:snapbug-no-op:1.0.10` for App Store builds, chosen by that switch.

Start once, from the function that creates the root `UIViewController` (for example `MainViewController()`):

```kotlin
import io.snapbug.sdk.SnapbugContext
import io.snapbug.sdk.startSnapbug
import io.snapbug.sdk.crashreporter.SnapbugCrashReporter
import io.snapbug.sdk.debugfeedback.DebugFeedbackConfig
import io.snapbug.sdk.debugfeedback.SnapbugDebugFeedbackIos
import io.snapbug.sdk.device.SnapbugDevice
import io.snapbug.sdk.plugins.analytics.SnapbugAnalytics
import io.snapbug.sdk.plugins.debugfeedback.SnapbugDebugFeedback

private var snapbugStarted = false

private fun startSnapbugOnce() {
    if (snapbugStarted) return
    snapbugStarted = true
    startSnapbug(SnapbugContext()) {
        install(SnapbugDebugFeedback)
        install(SnapbugAnalytics)
        install(SnapbugCrashReporter) { catchFatalErrors = true }
        install(SnapbugDevice)
    }
    SnapbugDebugFeedbackIos.start(DebugFeedbackConfig())
}
```

The Info.plist keys above apply here too.
