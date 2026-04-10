# Native Module Integration | Bridging, TurboModules, Platform-Specific Code

**Bridging Native iOS and Android Code into React Native Applications**

Built by **Tanveer Hussain** — Freelance React Native Developer with native bridging expertise for platform-specific features that go beyond JavaScript.

---

## Overview

When React Native's JavaScript layer needs access to platform-specific APIs — custom camera pipelines, Bluetooth hardware, proprietary SDKs, or performance-critical computations — native modules bridge the gap. This section documents custom native module development, TurboModule adoption under the New Architecture, and strategies for integrating third-party native SDKs into React Native projects.

---

## Native Module Architecture

```
+---------------------------------------------------------------+
|                 REACT NATIVE APP                               |
|                                                                |
|  +---------------------------+                                 |
|  |   JAVASCRIPT / TSX LAYER  |                                 |
|  |                           |                                 |
|  |  React Components         |                                 |
|  |  useNativeModule() hooks  |                                 |
|  |  Event listeners           |                                 |
|  +-------------+-------------+                                 |
|                |                                                |
|       +--------+--------+                                      |
|       |                 |                                      |
|       v                 v                                      |
|  +---------+     +------------+                                |
|  |  BRIDGE |     |    JSI     |                                |
|  | (Legacy)|     | (New Arch) |                                |
|  +---------+     +------------+                                |
|       |                 |                                      |
|       +--------+--------+                                      |
|                |                                                |
|  +-------------v--------------------------------------------+  |
|  |           NATIVE MODULES                                  |  |
|  |                                                           |  |
|  |  +---------------------+  +-------------------------+    |  |
|  |  |   iOS MODULE        |  |   ANDROID MODULE        |    |  |
|  |  |                     |  |                         |    |  |
|  |  |  Swift / Obj-C      |  |  Kotlin / Java          |    |  |
|  |  |  RCT_EXPORT_METHOD   |  |  @ReactMethod           |    |  |
|  |  |  RCTEventEmitter     |  |  WritableMap events     |    |  |
|  |  |  CocoaPods           |  |  Gradle dependencies    |    |  |
|  |  +---------------------+  +-------------------------+    |  |
|  +-----------------------------------------------------------+  |
+---------------------------------------------------------------+
```

---

## Technology Stack

| Component | Technology |
|---|---|
| **Bridge (Legacy)** | RCTBridgeModule, RCT_EXPORT_METHOD, RCTEventEmitter |
| **New Architecture** | TurboModules, Fabric, JSI, Codegen |
| **iOS Native** | Swift, Objective-C, CocoaPods, Swift Package Manager |
| **Android Native** | Kotlin, Java, Gradle, Maven |
| **Build Tools** | Xcode, Android Studio, React Native CLI |
| **Code Generation** | react-native-codegen for type-safe interfaces |
| **Testing** | XCTest (iOS), JUnit (Android), Jest (JS layer) |

---

## Native Module Types Delivered

| Module Type | Description |
|---|---|
| Camera Pipelines | Custom camera overlays, frame processing, barcode/QR scanning with native performance |
| Bluetooth Integration | BLE device pairing, characteristic read/write, background scanning |
| Payment SDKs | Stripe native SDK, Apple Pay, Google Pay bridged to React Native |
| Analytics SDKs | Custom bridges for Mixpanel, Amplitude, Firebase Analytics |
| Hardware Access | NFC reading, accelerometer streams, haptic feedback controls |
| Security Modules | Biometric auth wrappers, encrypted storage, certificate pinning |
| UI Components | Custom native views (maps, charts, video players) as React Native components |
| Background Tasks | Background fetch, silent push handling, location tracking in background |

---

## Bridge vs. New Architecture

| Aspect | Old Bridge | New Architecture (JSI) |
|---|---|---|
| Communication | Async JSON serialization | Synchronous C++ direct calls |
| Performance | Serialization overhead | Near-native performance |
| Type Safety | Runtime type checking | Codegen type-safe interfaces |
| Threading | Bridge thread bottleneck | Any thread access |
| Renderer | Paper (old) | Fabric (new) |
| Setup | Simple, well-documented | More complex, rapidly improving |

---

## Integration Workflow

```
NATIVE MODULE DEVELOPMENT FLOW
================================

1. Define Spec (TypeScript interface)
    |
    v
2. Run Codegen (react-native-codegen)
    |
    v
3. Implement iOS Module (Swift/ObjC)
    |
    +---> Register with RCTBridgeModule or TurboModuleRegistry
    +---> Implement methods, event emitters
    +---> Add CocoaPods dependencies
    |
    v
4. Implement Android Module (Kotlin/Java)
    |
    +---> Register with ReactPackage or TurboModulePackage
    +---> Implement methods, event emitters
    +---> Add Gradle dependencies
    |
    v
5. Create JS/TS Wrapper
    |
    +---> NativeModules.MyModule or TurboModuleRegistry
    +---> Custom hook (useMyModule)
    +---> TypeScript types
    |
    v
6. Test on Both Platforms
```

---

## Industries & Applications

- **IoT & Hardware** — Bluetooth device controllers, sensor data readers, firmware updaters
- **Fintech** — Native payment SDK integrations, biometric verification, secure enclaves
- **Healthcare** — Medical device connectivity, HealthKit/Google Fit bridges, HIPAA-compliant storage
- **Retail** — NFC tag reading, custom barcode scanners, receipt printers
- **Automotive** — OBD-II readers, CarPlay integration, vehicle telemetry dashboards

---

## Hire Me

| Platform | Link |
|---|---|
| **Upwork** | [Hire Me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View All Projects](https://github.com/tannu64) |

---

### Keywords

`React Native native modules` `TurboModules` `React Native bridge` `JSI React Native` `native SDK integration` `React Native Bluetooth` `React Native camera` `Fabric renderer` `React Native New Architecture` `custom native module` `React Native iOS bridge` `React Native Android bridge` `freelance React Native developer`
