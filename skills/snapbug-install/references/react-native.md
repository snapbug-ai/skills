# Snapbug in a React Native app

Requirements: React Native 0.73 or later, React 18 or later, Android `minSdk` 24 or higher plus the toolchain floor below, iOS 15 or later (Apple-silicon simulators only).

The package brings the native SDK with it. **Do not edit `MainActivity`, `MainApplication` or `AppDelegate`, and do not add `ai.snapbug:*` Gradle dependencies.** On Android, the module already wires the debug SDK and the release no-op twin.

## Expo

Stop and tell the user if `package.json` depends on `expo` and the project has no `android/` or `ios/` folder (managed workflow), or is run in Expo Go. The SDK is a native module: Expo Go cannot load it, and the managed workflow needs `npx expo prebuild` first. Expo support in the published package is not verified yet. Offer to continue on a prebuilt project at the user's own risk, and do not claim it works until a debug build runs.

## 1. Dependency

Install with the project's package manager (look for `yarn.lock`, `pnpm-lock.yaml`, `bun.lockb` or `package-lock.json`):

```bash
npm install snapbug-react-native
```

The package has its own version number, separate from the native SDK it brings, so a package version that differs from the pod versions below is expected. Let the package manager choose the version.

If `android/build.gradle` sets `minSdkVersion` below 24, raise it to 24 and tell the user.

## Android toolchain floor

The SDK's Android artifacts need a recent build toolchain. Older project templates (for example Flutter 3.24 and React Native 0.73) ship below it and fail to build until it is raised:

| What | Minimum | Where |
| --- | --- | --- |
| `compileSdk` | 36 | `android/app/build.gradle(.kts)` |
| Android Gradle plugin | 8.6.0 | `android/settings.gradle(.kts)` (`com.android.application`) or `android/build.gradle` |
| Gradle wrapper | 8.7 | `android/gradle/wrapper/gradle-wrapper.properties` |
| Kotlin Gradle plugin | 2.2 | `org.jetbrains.kotlin.android` next to AGP, or the `kotlinVersion` / `kotlin_version` property |

Raise only what is below the minimum, and never lower anything. Typical errors when a floor is missed: `requires … compileSdk 36`, `requires Android Gradle plugin 8.6.0`, `incompatible version of Kotlin`. These upgrades touch the user's toolchain, so list each one explicitly in your final summary.

## Workaround for SDK 0.1.1: missing network security config

<!-- Maintainers: delete this section once the published snapbug-react-native brings SDK 1.0.1 or newer
     on Android — the core AAR ships the resource from then on. -->

The current `snapbug-react-native` release on npm brings SDK 0.1.1 on Android. That SDK points the app at `@xml/network_security_config` but does not ship the file. A debug build then fails with `resource xml/network_security_config ... not found`. Unless `android/app/src/main/AndroidManifest.xml` already sets its own `android:networkSecurityConfig`, create `android/app/src/debug/res/xml/network_security_config.xml` with exactly this content:

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Needed by Snapbug SDK 0.1.1 in debug builds; delete after upgrading Snapbug. -->
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">localhost</domain>
        <domain includeSubdomains="true">127.0.0.1</domain>
    </domain-config>
</network-security-config>
```


## 2. iOS release twin

CocoaPods has no automatic debug/release swap. In `ios/Podfile`, make sure the platform is at least iOS 15. Templates from React Native 0.76 on use `platform :ios, min_ios_version_supported`, which is already 15.1, so leave that line alone. Older templates need `platform :ios, '15.0'`. Then, inside the app target (for example right after `config = use_native_modules!`), add:

```ruby
pod 'Snapbug',       '~> 1.0.8', :configurations => ['Debug']
pod 'Snapbug-no-op', '~> 1.0.8', :configurations => ['Release']
```

Keep `1.0.8` and do not raise it: CocoaPods trunk became read-only on December 2, 2026, so the `Snapbug` pods are frozen there, and on iOS the wrapper runs native SDK 1.0.8.

Then run `cd ios && bundle exec pod install` (or plain `pod install` if the project has no `Gemfile`). The first run also creates or updates Xcode project files. That is normal, and the user should commit them.

Both pods provide a module named `Snapbug`, so the warning `'Snapbug' is missing a dependency on 'Snapbug-no-op'` is expected and harmless.

## 3. Start the SDK

In the app's JS entry file (`index.js` or `index.ts`, the file named by `main` in `package.json`, which calls `AppRegistry.registerComponent`), before the registration:

```javascript
import { Snapbug, patchFetch } from 'snapbug-react-native';

patchFetch();      // captures every fetch() call
Snapbug.start();
```

`patchFetch()` must run before any module makes a request. Keep it at the top of the entry file, after the imports. Only `fetch` is patched. axios uses `XMLHttpRequest` by default, so unless the app sets `adapter: 'fetch'`, tell the user that axios calls will not appear in the network tab. If the app does not use axios, say nothing about it.

In TypeScript entry files the same code applies unchanged.

## 4. Analytics

Nothing is sent automatically. Wire it only where the app already has a single tracking point (its own tracker module, or one wrapper around `@react-native-firebase/analytics`, Amplitude, Segment or AppMetrica). Forward each event there, next to the real call, with the provider's name as the label:

```javascript
import { Snapbug } from 'snapbug-react-native';

export function logEvent(name, params = {}) {
  analytics().logEvent(name, params); // existing call stays
  Snapbug.analytics('firebase').logEvents([
    { eventName: name, properties: Object.fromEntries(Object.entries(params).map(([k, v]) => [k, String(v)])) },
  ]);
}
```

Property values must be strings. In release the native side is the no-op twin, so the call stays and does nothing.

If events are sent from many screens with no shared wrapper, do not add Snapbug calls across the screens. Tell the user analytics needs one tracking point, and leave it.

## 5. Crashes, logs and database

- **Crashes.** Native crashes (Kotlin/Java, Swift and Objective-C) are caught by the native SDK and reach the Crashes tab the next time the app connects. JS errors are **not** reported by default. They are reported only when the app replaces the default plugin list, with `new SnapbugCrashReporter({ catchFatalErrors: true })` and all the others kept. The handler is installed once the app connects to the inspector, and it chains to React Native's own handler. Do this only if the user asks:

  ```javascript
  import { Snapbug, SnapbugNetwork, SnapbugAnalytics, SnapbugCrashReporter, SnapbugLogs } from 'snapbug-react-native';

  Snapbug.start({
    plugins: [new SnapbugNetwork(), new SnapbugAnalytics(), new SnapbugCrashReporter({ catchFatalErrors: true }), new SnapbugLogs()],
  });
  ```

  The `catchFatalErrors` option of `Snapbug.start` itself applies to native crashes only. To report a caught error, call `SnapbugCrashReporter.reportError(error)`.
- **Logs.** No code needed. `console.*` reaches the Logs tab: on Android through logcat (tag `ReactNativeJS`), on iOS through the JS plugin that `Snapbug.start()` installs.
- **Database.** There is no JS database plugin, and the module starts the native SDK without the file scan, so `react-native-sqlite-storage`, `op-sqlite`, WatermelonDB and others do not appear in the Database tab. Say so if the user asks. Do not add code for it.

## 6. Verify

```bash
cd android && ./gradlew assembleDebug assembleRelease && cd ..
cd ios && xcodebuild -workspace <App>.xcworkspace -scheme <App> -configuration Debug -sdk iphonesimulator ARCHS=arm64 CODE_SIGNING_ALLOWED=NO build   # macOS with Xcode only
```

Use the app's real workspace and scheme names (`xcodebuild -list`, not the `Pods-…` scheme).

Then run `npm run lint` if that script exists. In a TypeScript project, also run `npx tsc --noEmit`.
