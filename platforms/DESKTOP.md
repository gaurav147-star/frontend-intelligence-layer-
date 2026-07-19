# Desktop Platform Adapter (DESKTOP.md)

This adapter maps the universal outcomes in `SKILL.md` and `DESIGN.md` to desktop-specific environments, including Electron, WPF/WinForms (.NET), macOS AppKit, Qt, and JavaFX.

---

## 1. Environment Detection Indicators
This adapter applies when:
* **File extensions**: `.cs`, `.xaml`, `.cpp`, `.h`, `.java`, `.js`, `.ts` (with desktop-specific manifest configuration)
* **Dependency files**: `.csproj`, `CMakeLists.txt`, `pom.xml`, `package.json` (with electron/tauri dependencies)
* **Common imports**: `System.Windows`, `AppKit`, `QtWidgets`, `javafx`

---

## 2. Universal Outcome Mappings

### A. Semantic Controls & Input
* **Primary Trigger**: Use native buttons that support mouse click, Enter/Spacebar keyboard activation, and screen reader announcements.
* **Primary Inputs**: Support mouse hover, mouse scrollwheel, and drag-and-drop actions.
* **Mnemonic Access Keys**: Support shortcut access keys (e.g. `Alt + F` for File menu) by prefixing letters with accelerators where supported by the native framework.

### B. Keyboard Focus & Navigation
* **Focus Traversals**: Use logical Tab order navigation. Wrap complex forms or lists in focus traversal groups.
* **Visible Focus**: Visible focus rings MUST have a contrast ratio of at least **3.0:1** against adjacent surfaces.
* **Modal Containment**: Dialog boxes MUST block input to background parent windows (modal dialogs). Focus must be trapped inside the active window.
* **Escape Dismissal**: Ensure the Escape key acts as a dismissal event for non-critical dialogs or hover overlays. Focus MUST return to the trigger button that launched the overlay.

### C. Layout, Windowing & DPI Scaling
* **Window Resizing**: Layouts MUST handle dynamic resizing of host windows. Define minimum width and height boundaries to prevent UI elements from overlapping or clipping.
* **DPI Scaling**: Interfaces SHOULD support system-level high-DPI scaling configurations. Fonts and icons must scale linearly without pixelation.
* **System High-Contrast Themes**: Interfaces SHOULD detect system high-contrast theme overrides (e.g. Windows High Contrast Mode) and adjust local color styles accordingly.

### D. Motion Preferences
* **System Settings**: Detect and respect OS-level animation and visual effects settings (e.g. Windows animations setting, macOS "Reduce Motion" setting). Disable decorative animations if visual effects are off.

---

## 3. Lifecycle States & UI Blueprints

### A. Progress & Loading
* Use native status bar message updates and activity indicators.
* Disable action buttons when asynchronous mutations are active.

---

## 4. Verification Tools
* **Windows**: Accessibility Insights for Windows, Visual Studio Live Visual Tree, UI Automation testing.
* **macOS**: Accessibility Inspector (Xcode tool), VoiceOver utility.
* **Cross-platform**: Native debuggers, compiler diagnostics, and UI automation frameworks.
