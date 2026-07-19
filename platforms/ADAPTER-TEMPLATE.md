# Platform Adapter Template (ADAPTER-TEMPLATE.md)

This template serves as a guide for implementing new platform-specific mappings for the Frontend Intelligence Layer. Use this structure to map universal outcomes from `SKILL.md` and `DESIGN.md` to specific target languages, runtimes, or UI toolkits.

---

## 1. Environment Detection Indicators
Define how the AI agent recognizes this platform:
* **File extensions**: [e.g., .swift, .kt, .tsx, .dart]
* **Dependency files**: [e.g., package.json, pubspec.yaml, Package.swift]
* **Common imports**: [e.g., import SwiftUI, import flutter]

---

## 2. Universal Outcome Mappings

Map the universal guidelines to platform-native components or features.

### A. Semantic Controls
* **Primary Trigger**: [e.g., Button, ElevatedButton]
* **Navigation/Link**: [e.g., NavigationLink, InkWell]
* **Group Container**: [e.g., VStack, Column, div]

### B. Accessibility APIs & Names
* **Accessible Name**: [e.g., accessibilityLabel, contentDescription, Semantics]
* **Aria/Status updates**: [e.g., UIAccessibility.post, LiveRegions, Semantics liveRegion]
* **State attributes (Disabled/Invalid)**: [e.g., .disabled(), isEnabled, stateDescription]

### C. Focus & Keyboard Model
* **Tab-index/Order**: [e.g., FocusTraversalGroup, tabIndex, focusSequence]
* **Focus Containment (Trapping)**: [How modal views trap navigation keys]
* **Focus Restoration**: [How focus resets on closing overlays]

### D. Layout & Viewports
* **Fluid Containers**: [e.g., Spacer, Modifier.weight(), Flex]
* **Safe Areas**: [Handling device notches, status bars, and on-screen keyboards]
* **Logical Spacing**: [e.g., marginStart, Padding Directional, ps- classes]

### E. Motion Preferences
* **Reduced Motion Detection**: [e.g., prefers-reduced-motion, UIAccessibility.isReduceMotionEnabled]
* **Animation Disabling**: [How to turn off/simplify loops based on preferences]

---

## 3. Lifecycle States & UI Blueprints

Detail how to represent asynchronous loading and submission states in this platform.
* **Loading indicator**: [e.g., ActivityIndicator, CircularProgressIndicator, Skeleton view]
* **Skeleton geometry**: [Aspect-ratio matched boxes or placeholder cards]
* **Form Submission Lock**: [e.g., button disable flags, state locks]

---

## 4. Verification Tools & Verification Command
Define the tools the AI should run to verify changes:
* **Linting / Formatting**: [e.g., npm run lint, flutter analyze, swift-format]
* **Compiler / Build checks**: [e.g., npm run build, xcodebuild, gradlew build]
* **Accessibility auditing tools**: [e.g., Accessibility Inspector, web accessibility audits]

---

## 5. Platform-Specific Exceptions & Caveats
List known quirks or exceptions unique to this toolkit:
* [e.g., VoiceOver focus jumping in certain modals]
* [e.g., Android virtual keyboard not adjusting page layout size by default]
