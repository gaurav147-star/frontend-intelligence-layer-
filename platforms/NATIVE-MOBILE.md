# Native Mobile Platform Adapter (NATIVE-MOBILE.md)

This adapter maps the universal outcomes in `SKILL.md` and `DESIGN.md` to native iOS and Android UI toolkits, including SwiftUI, Jetpack Compose, Flutter, and React Native.

---

## 1. Environment Detection Indicators
This adapter applies when:
* **File extensions**: `.swift`, `.kt`, `.dart`, `.tsx`, `.xml`
* **Dependency files**: `Package.swift`, `build.gradle`, `pubspec.yaml`, `package.json`
* **Common imports**: `SwiftUI`, `androidx.compose.ui`, `package:flutter/material.dart`, `react-native`

---

## 2. Universal Outcome Mappings

### A. Semantic Controls
* **Primary Trigger**:
  * *SwiftUI*: `Button("Title") { ... }`
  * *Jetpack Compose*: `Button(onClick = { ... }) { Text("Title") }`
  * *Flutter*: `ElevatedButton(onPressed: () {}, child: Text("Title"))`
  * *React Native*: `<Pressable>` or `<TouchableOpacity>` (avoid nested non-semantic layouts).
* **Navigation/Link**:
  * *SwiftUI*: `NavigationLink`
  * *Jetpack Compose*: Set up navigation actions via Navigation Controller.
  * *Flutter*: `Navigator.push` or `context.go`
  * *React Native*: React Navigation wrappers.

### B. Accessibility APIs (Semantic Labels)
* **Accessible Name / Label**:
  * *SwiftUI*: `.accessibilityLabel("Name")` / `.accessibilityHint("Description")`
  * *Jetpack Compose*: `Modifier.semantics { contentDescription = "Name" }`
  * *Flutter*: `Semantics(label: "Name", child: ...)`
  * *React Native*: `accessibilityLabel="Name"`
* **Live Notifications**:
  * *SwiftUI*: `UIAccessibility.post(notification: .announcement, argument: "Text")`
  * *Jetpack Compose*: Local accessibility manager announcements.
  * *Flutter*: `SemanticsService.announce("Text", TextDirection.ltr)`
  * *React Native*: `AccessibilityInfo.announceForAccessibility("Text")`
* **Disabled States**: Ensure button disabled bindings map to native disables (e.g. `.disabled(true)`, `enabled = false`) so screen readers announce "Double tap to activate" changes.

### C. Touch Targets & Layout
* **Minimum Target (FORMAL CONFORMANCE)**: Native mobile touch targets MUST be at least **48x48dp** (Android) or **44x44pt** (iOS) to prevent tap errors, with a minimum of 8dp spacing between adjacent interactive controls.
* **Safe Areas**:
  * *SwiftUI*: Respect default window safe areas; use `.ignoresSafeArea()` only for backgrounds.
  * *Jetpack Compose*: Consume `WindowInsets.safeDrawing`.
  * *Flutter*: Wrap pages in a `SafeArea` widget.
  * *React Native*: Use `<SafeAreaView>` or `react-native-safe-area-context`.
* **Virtual Keyboard Avoidance**:
  * Ensure layouts adjust size dynamically when virtual keyboards slide up.
  * *Flutter*: Default `Scaffold.resizeToAvoidBottomInset = true`.
  * *SwiftUI/Compose*: Utilize default keyboard-aware container adjustments.

### D. Motion Preferences
* **Reduced Motion Detection**:
  * *SwiftUI*: Detect `@Environment(\.accessibilityReduceMotion) var reduceMotion`.
  * *Jetpack Compose*: Read system animator duration scale context.
  * *Flutter*: Read `MediaQuery.of(context).disableAnimations`.
  * *React Native*: Read `AccessibilityInfo.isReduceMotionEnabled()`.
* **Behavior**: Simplify or eliminate panning, zooming, and rapid pulse transitions (including progress loaders) when reduced-motion preferences are active.

---

## 3. Lifecycle States & UI Blueprints

### A. Progress & Loading States
* **Activity Indicator**:
  * *SwiftUI*: `ProgressView()`
  * *Jetpack Compose*: `CircularProgressIndicator()`
  * *Flutter*: `CircularProgressIndicator()`
  * *React Native*: `<ActivityIndicator>`
* **Skeletons**: Use basic grey blocks matching target geometries. Pulse opacity if reduced motion is disabled.

### B. Modals, Sheets, and Dismissals
* On mobile viewports, modals are represented as bottom sheets or full-screen covers.
* **Dismissal gesture**: Support swipe-down sheet dismissals or physical Android Back buttons programmatically.

---

## 4. Verification Tools
* **SwiftUI**: Xcode Canvas previews, Xcode Accessibility Inspector, UITests.
* **Jetpack Compose**: Compose Previews, Android Studio Layout Inspector, TalkBack emulator.
* **Flutter**: Flutter Inspector, DevTools Accessibility audit, `flutter test`.
* **React Native**: React Native Debugger, system accessibility checks on emulator.
