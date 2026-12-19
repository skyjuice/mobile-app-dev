# Mobile platform matrix

Use this when translating one concept across platforms. API names can change between OS releases and library majors. Verify the project's target versions and installed dependencies before writing code.

| Concept | iOS native | Android native | React Native / Expo | Flutter |
|---|---|---|---|---|
| Navigation stack | SwiftUI `NavigationStack`; UIKit `UINavigationController` | Navigation Compose `NavHost` and `NavController`; Views with Navigation Component | Expo Router stack; React Navigation native stack | `Navigator`; `go_router` |
| Tab navigation | `TabView`; `UITabBarController` | Material 3 `NavigationBar`; `NavigationRail` for wide layouts | Expo Router tabs; React Navigation bottom tabs | `NavigationBar`; `BottomNavigationBar` |
| Bottom sheet | `.sheet` with `.presentationDetents`; `UISheetPresentationController` | Material 3 `ModalBottomSheet`; `BottomSheetBehavior` | `@gorhom/bottom-sheet` | `showModalBottomSheet`; `DraggableScrollableSheet` |
| Spring animation | SwiftUI `.spring`; `UISpringTimingParameters` | `SpringForce`; Compose `spring()` | Reanimated `withSpring` | `SpringSimulation`; `SpringDescription` |
| Shared-element transition | `matchedGeometryEffect`; UIKit custom transitioning | Compose `SharedTransitionLayout`; Material motion transitions | Reanimated shared-element transitions; shared-element libraries | `Hero` |
| Haptics | `UIImpactFeedbackGenerator`; `UINotificationFeedbackGenerator`; Core Haptics | `HapticFeedbackConstants`; `VibratorManager` with `VibrationEffect`; Compose `HapticFeedback` | `expo-haptics`; community haptics libraries | `HapticFeedback`; community packages |
| Safe area and edge-to-edge | `safeAreaLayoutGuide`; SwiftUI `.safeAreaInset` | `WindowInsets.systemBars()`; `enableEdgeToEdge()` | `react-native-safe-area-context` | `SafeArea`; `MediaQuery.paddingOf` |
| Keyboard avoidance | `keyboardLayoutGuide`; SwiftUI automatic avoidance | `WindowInsets.ime`; `adjustResize` with edge-to-edge | `KeyboardAvoidingView` | `resizeToAvoidBottomInset`; `viewInsets` |
| Virtualized lists | `UICollectionView` compositional layout; SwiftUI `List` or `LazyVStack` | Compose `LazyColumn` or `LazyVerticalGrid`; `RecyclerView` | `FlashList`; `FlatList` | `ListView.builder`; slivers |
| Local persistence | SwiftData; Core Data; GRDB; SQLite | Room; DataStore; SQLite | `expo-sqlite`; WatermelonDB; MMKV; Drizzle | Drift; Isar; sqflite; `shared_preferences` |
| State management | SwiftUI `@Observable`; TCA; `@State` | `ViewModel` with `StateFlow`; MVI | Zustand; Redux Toolkit; Jotai | Riverpod; Bloc |
| Background work | `BGTaskScheduler`; background `URLSession` | `WorkManager`; `JobScheduler` | `expo-background-task`; `expo-task-manager` | `workmanager` |
| Geofencing and location | `CLLocationManager`; `CLCircularRegion` | `FusedLocationProviderClient`; `GeofencingClient` | `expo-location`; `expo-task-manager` | `geolocator`; background location packages |
| Push notifications | APNs; `UNUserNotificationCenter` | FCM; `NotificationCompat`; notification channels | `expo-notifications`; Firebase Messaging | `firebase_messaging`; `flutter_local_notifications` |
| Deep links | Universal Links; Associated Domains | App Links; `autoVerify` intent filters | Expo Router linking; React Navigation linking config | `go_router`; `app_links` |
| Secure storage | Keychain Services | Android Keystore-backed storage | `expo-secure-store`; `react-native-keychain` | `flutter_secure_storage` |
| Lifecycle hooks | `scenePhase`; `UIApplicationDelegate` | `ProcessLifecycleOwner`; `ActivityLifecycleCallbacks` | `AppState` | `WidgetsBindingObserver`; `AppLifecycleListener` |
| Local authentication | `LocalAuthentication`; `LAContext` | `BiometricPrompt`; `BiometricManager` | `expo-local-authentication` | `local_auth` |
| Performance tooling | Xcode Instruments; Metal System Trace | Android Studio Profiler; Perfetto; Macrobenchmark | React DevTools; Hermes profiler; Flipper alternatives | Flutter DevTools; Impeller tracing |
| Test tooling | XCTest; XCUITest | JUnit; Espresso; Compose UI Test | Jest; Maestro; Detox | `flutter_test`; `integration_test`; Patrol |
