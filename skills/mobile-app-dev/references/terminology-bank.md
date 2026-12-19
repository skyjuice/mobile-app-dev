# Mobile terminology bank

Use this as a starting map, not a limit. Detect the target platform and stack first, then replace or extend entries with the project's real APIs, library names, and OS-version constraints. Every term should name a mechanism, API, parameter, or technique that changes what gets built or tuned.

## UI, navigation, and motion

| Vague phrase | Precise terms | What it controls |
|---|---|---|
| "popup slides up nicely" | Modal bottom sheet with detent snap points (iOS `UISheetPresentationController.Detent` or SwiftUI `.presentationDetents`; Android Material 3 `ModalBottomSheet` or `BottomSheetBehavior`), spring animation (`damping`, `stiffness`, or `response` and `dampingFraction`), drag indicator, dimmed backdrop, interactive dismissal, rubber-banding at limits | Presentation height, snap physics, and dismissal behavior |
| "smooth scrolling" | Virtualized lists (`UICollectionView` compositional layout, Compose `LazyColumn`, React Native `FlashList` or `FlatList`, Flutter `ListView.builder`), frame pacing at 60 or 120 fps, prefetching, image downsampling and caching, stable item keys, lightweight item layout, platform scroll physics (bouncing versus clamping) | Scroll frame time, memory use, and platform feel |
| "nice screen transition" | Shared-element transition or hero transition (`matchedGeometryEffect`, Compose `SharedTransitionLayout`, Flutter `Hero`, React Native shared-element transition), interactive swipe-back, navigation stack push and pop, reduce-motion fallback | Spatial continuity between screens |
| "modern clean UI" | Design tokens, 8-point spacing grid, type scale, semantic color roles (iOS semantic colors, Material 3 color roles), elevation and shadow tokens, dynamic color | Visual consistency and theming |
| "good onboarding" | Paged onboarding or carousel, progressive disclosure, permission priming, coach marks, empty states, skeleton loaders, first-run routing | First-run comprehension and permission conversion |
| "don't make me wait" | Skeleton shimmer or redacted placeholders, optimistic UI updates, pull-to-refresh, prefetching, stale-while-revalidate cache, indeterminate progress, retry affordance | Perceived latency and perceived performance |
| "easy to tap" | Minimum 44 by 44 point touch target on iOS and 48 by 48 dp on Android, spacing between hit targets, thumb-zone placement, pressed states, haptic confirmation, accessibility labels | Tap accuracy and ergonomics |
| "accessible" | Dynamic Type and font scaling (`sp`, `textScaler`), semantic labels and traits, focus order, VoiceOver and TalkBack, color contrast, reduce-motion support, large touch targets, captions for audio | Usability across abilities and settings |
| "keyboard covers the input" | Keyboard avoidance (`keyboardLayoutGuide`, `WindowInsets.ime`, `KeyboardAvoidingView`, `resizeToAvoidBottomInset`), scroll-to-focused-field, dismiss-on-drag, submit-next-field chain | Form ergonomics |
| "edge-to-edge layout" | Safe-area insets (`safeAreaLayoutGuide`, `WindowInsets.systemBars()`), display cutout insets, gesture and navigation bar insets, `enableEdgeToEdge()`, `react-native-safe-area-context`, `MediaQuery.paddingOf` | Layout around notches and system bars |
| "dark mode" | Semantic colors, system appearance APIs (`userInterfaceStyle`, `isSystemInDarkTheme`, `useColorScheme`, `Theme.of(context).brightness`), elevated surfaces, contrast checks, asset variants, launch screen appearance | Theme correctness |
| "feels native" | Platform conventions: Apple Human Interface Guidelines versus Material 3; iOS large titles, edge swipe-back, and tab bar; Android top app bar, Material 3 navigation bar or rail, and predictive back | Platform familiarity |
| "animation with bounce" | Spring animation (`SpringForce`, `SpringAnimation`, `UISpringTimingParameters`, Reanimated `withSpring`, Flutter `SpringSimulation`), damping ratio, stiffness, mass, velocity handoff, interruptible animation | Motion feel and interruptibility |
| "fast app launch" | Cold, warm, and hot start, launch screen handoff, deferred initialization, lazy module loading, Android Baseline Profiles, first-frame time | Time to first frame and initial responsiveness |
| "smooth tab switching" | Top-level navigation bar, per-tab back stack, lazy tab composition, retained tab state, deep-link selection, badge state | Navigation state and frame cost |
| "list row swipe actions" | Swipe actions (`UIContextualAction`, SwiftUI `.swipeActions`, Compose `SwipeToDismissBox`, React Native swipeable row, Flutter `Dismissible`), destructive confirmation, undo snackbar | Row interaction and recovery |

## Gestures, input, and haptics

| Vague phrase | Precise terms | What it controls |
|---|---|---|
| "swipe to dismiss" | Interactive dismissal gesture, `UIPercentDrivenInteractiveTransition`, `.interactiveDismissDisabled`, Android predictive back (`OnBackPressedDispatcher`, `PredictiveBackHandler`), gesture recognizer simultaneity and failure requirements | Gesture recognition and transition handoff |
| "draggable sheet" | Multi-detent bottom sheet, drag tracking, velocity-based snap target, rubber-banding, nested scroll and gesture arbitration | Sheet drag physics and scroll conflict |
| "pinch to zoom" | Pinch gesture recognizer, focal-point zoom, minimum and maximum zoom scale, double-tap zoom, simultaneous gesture recognition with pan | Image, map, and canvas zoom |
| "tactile feedback" | Haptics: iOS `UIImpactFeedbackGenerator`, `UISelectionFeedbackGenerator`, `UINotificationFeedbackGenerator`, Core Haptics; Android `HapticFeedbackConstants`, `VibratorManager` with `VibrationEffect`, Compose `HapticFeedback`; respect the system haptics setting | Tactile confirmation and perceived weight |
| "pull down to refresh" | Pull-to-refresh (`UIRefreshControl`, Material 3 `PullToRefreshBox`, React Native `RefreshControl`, Flutter `RefreshIndicator`), trigger threshold, progress indicator, cancellation | Refresh affordance |
| "swipe between tabs or pages" | Pager (`UIPageViewController`, SwiftUI `TabView` page style, Compose `HorizontalPager`, React Native `PagerView`, Flutter `PageView`), tab and pager sync, lazy page composition, gesture conflict with horizontal scrollers | Horizontal navigation |
| "responsive to taps" | Main-thread work budget, blocking I/O off the main thread, precomputed layout, press-state feedback, input latency measurement, hit-testing | Interaction latency |
| "sticky header" | Pinned section header (`UICollectionView` supplementary view with pinning, Compose `stickyHeader`, Flutter `SliverPersistentHeader`, React Native sticky header indices) | Section navigation and scroll context |
| "avoid accidental taps" | Gesture disambiguation, touch slop, minimum target size, tap delay on scroll, press-state cancellation, confirm destructive actions | Input accuracy |

## System, permissions, location, and background work

| Vague phrase | Precise terms | What it controls |
|---|---|---|
| "keep tracking in the background" | Continuous location: iOS `CLLocationManager` with `allowsBackgroundLocationUpdates` and `UIBackgroundModes: location`; Android foreground service with `foregroundServiceType="location"` and a persistent notification, `ACCESS_FINE_LOCATION` plus `ACCESS_BACKGROUND_LOCATION`, and `FusedLocationProviderClient`. OS battery limits and store policy apply. | Continuous location and OS policy compliance |
| "notify me when I arrive" | Geofencing: iOS `CLCircularRegion` with `startMonitoring(for:)` (20-region limit, `didEnterRegion` and `didExitRegion`), Android `GeofencingClient` with `Geofence` enter, exit, and dwell transitions, background location permission, dwell latency | Arrival and departure monitoring |
| "track location occasionally" | Significant-location change (iOS `startMonitoringSignificantLocationChanges`), balanced-power location requests (`FusedLocationProviderClient`, desired interval and smallest displacement), passive location updates, last-known location | Low-power location freshness |
| "run sync in the background" | iOS `BGTaskScheduler` with `BGAppRefreshTask` or `BGProcessingTask`, background `URLSession`; Android `WorkManager` with constraints, unique work, and expedited work, or `JobScheduler`; Expo `expo-background-task` and `expo-task-manager`; Flutter `workmanager` | Deferred background execution and retry |
| "persistent background status" | Android foreground service notification with channel, ongoing flag, and `foregroundServiceType`; iOS background location indicator and Live Activities (`ActivityKit`) where appropriate. iOS does not allow a persistent general-purpose foreground service. | User-visible ongoing work |
| "permission popup" | Permission request flow: `notDetermined` leads to `requestAuthorization`; `denied` or `restricted` leads to rationale and settings deep link. Android runtime permissions use `shouldShowRequestPermissionRationale` and permanent-denial handling. Pre-permission priming and just-in-time prompts reduce denial. | Permission grant rate and recovery |
| "use my location" | Location authorization tiers: iOS `whenInUse` versus `always`, accuracy authorization (`fullAccuracy` or `reducedAccuracy`); Android `ACCESS_FINE_LOCATION` versus `ACCESS_COARSE_LOCATION`, foreground versus background access | Location capability and privacy |
| "push notification" | APNs on iOS and FCM on Android, device token registration and refresh, notification permission, Android notification channels from Android 8, iOS provisional authorization, payload routing, badge management | Remote notifications |
| "open the app from a link" | Universal Links on iOS (Associated Domains and `apple-app-site-association`), Android App Links (`assetlinks.json` and `autoVerify` intent filters), custom URL scheme fallback, Expo Router or React Navigation linking config, Flutter `go_router` or `app_links`, cold and warm start routing, deferred deep links | Deep linking and attribution |
| "remember where I was" | State restoration (`@SceneStorage`, `onSaveInstanceState`, navigation state persistence), cold-start routing, tab and stack restoration, background snapshot privacy cover | Continuity across process death |
| "permission was revoked while app was open" | Lifecycle and permission re-check on foreground (`scenePhase`, `ProcessLifecycleOwner`, `AppState`, `WidgetsBindingObserver`), graceful fallback, settings deep link, cached-data degradation | Runtime resilience |
| "background task scheduler" | iOS `BGTaskScheduler`, Android `WorkManager`, Expo background task APIs, Flutter `workmanager`. OS scheduling is best-effort, not exact-time. | Background execution timing |

## Data, sync, auth, and security

| Vague phrase | Precise terms | What it controls |
|---|---|---|
| "works offline" | Offline-first architecture: local database as source of truth, outbox or mutation queue, retry with exponential backoff and jitter, conflict resolution (last-write-wins, version vectors, or CRDTs), sync cursor or delta sync, optimistic updates with rollback, reachability monitoring | Data availability and eventual consistency |
| "smooth lists with lots of data" | Keyset or cursor pagination, background queries (Room, SwiftData, Core Data, SQLite, Drift), list virtualization, stable IDs, diffing, incremental page loading, placeholders for unloaded rows | Large-data UI performance |
| "doesn't lose my login" | Secure token storage: iOS Keychain, Android Keystore-backed storage, Expo SecureStore, `flutter_secure_storage`; access and refresh token rotation, silent refresh, logout invalidation | Session persistence and security |
| "biometric login" | Local authentication: iOS Face ID or Touch ID through `LAContext` and `LocalAuthentication`, Android BiometricPrompt through `BiometricManager` and `BiometricPrompt`; keystore-gated tokens, passcode fallback, lockout handling | Sensitive action gating |
| "sign in with Apple or Google" | Federated authentication: Sign in with Apple (`ASAuthorization`), Android Credential Manager, OAuth 2.0 or OpenID Connect with PKCE, callback deep link, nonce and state validation, account linking | Federated authentication |
| "keeps data fresh" | Realtime transport (WebSocket, server-sent events, Firebase or Firestore listeners), foreground refresh, stale-while-revalidate cache, reachability monitoring, background refresh | Freshness versus battery trade-off |
| "no duplicate submissions" | Idempotency keys, disable-on-submit with optimistic state, request deduplication, retry-safe payment and order APIs, offline mutation ordering | Safe retries and double-tap safety |
| "secure storage" | Keychain and Keystore, encrypted local database (for example SQLCipher), certificate pinning with a rotation plan, Secure Enclave or StrongBox where available, no secrets in the app bundle, UserDefaults, SharedPreferences, or logs | Data at rest |
| "secure sign-in" | OAuth 2.0 Authorization Code with PKCE, short-lived access tokens, refresh token rotation, device-bound tokens, secure storage, session revocation | Auth security |
| "background upload continues" | Background transfer sessions (`URLSession` background configuration), resumable uploads, chunking, retry policy, progress persistence, foreground recovery | Reliable large uploads |
| "cache images" | Memory and disk image cache with size limits, downsampling to display size, request coalescing, cancellation on cell reuse, placeholder and failure state | Image performance and memory |
| "data survives reinstall" | iCloud or cloud backup, server-side sync, keychain persistence caveats, Android Auto Backup rules and `dataExtractionRules`, explicit export and restore | Data durability across devices |

## Architecture, performance, and quality

| Vague phrase | Precise terms | What it controls |
|---|---|---|
| "clean architecture" | Layered architecture (presentation, domain, data), unidirectional data flow, MVVM or MVI, repository pattern, dependency injection, feature modules, typed navigation routes, single source of truth | Testability and change safety |
| "state management" | Unidirectional state container: SwiftUI `@Observable` or TCA, Android `ViewModel` with `StateFlow`, React Native Zustand, Redux Toolkit, or Jotai, Flutter Riverpod or Bloc; event to reducer to state, derived state, side-effect isolation | Predictable UI state |
| "no jank" | Frame budget at 60 or 120 Hz (16.67 ms or 8.33 ms), main-thread versus render-thread work, Impeller, Metal, or Skia rendering, composited animations, recomposition or rebuild scope, profiling with Xcode Instruments, Android Studio Profiler, Perfetto, React DevTools, or Flutter DevTools | Frame pacing |
| "support 120 Hz" | Variable refresh rate: `CADisplayLink.preferredFrameRateRange`, Android display mode or refresh-rate requests where appropriate, frame-rate-aware animations, `UIScrollView.decelerationRate`, ProMotion support | High-refresh smoothness |
| "fast startup" | Cold, warm, and hot start, Android Baseline Profiles and Macrobenchmark, deferred initialization, lazy dependency graph, reduced main-thread I/O, launch screen handoff | Time to first frame |
| "no memory leaks" | Retain cycles in closures and delegates, weak references, lifecycle-bound observers, image cache limits, Xcode Instruments Leaks and Allocations, Android Studio Memory Profiler, LeakCanary, Flutter DevTools memory | Stability over time |
| "tested" | Unit tests for domain and state, integration tests, UI and E2E tests (XCUITest, Espresso, Maestro, Detox, Patrol, Flutter `integration_test`), golden or snapshot tests, accessibility audits | Regression safety |
| "works on all phones" | Responsive layout classes, size classes, foldables and tablets, landscape, split view, adaptive navigation (tab bar versus navigation rail), font scaling extremes, small-screen overflow checks | Device coverage |
| "release-ready" | App signing and provisioning, version and build numbers, environment configuration, crash reporting, analytics events, feature flags, staged rollout, privacy manifest or data-safety form, release notes | Shipping readiness |
