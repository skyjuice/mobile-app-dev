# Rewrite examples

Use these as patterns for Rule 1. Match the user's actual platform and stack, and keep the translation shorter than the implementation it guides.

## Example 1: Bottom sheet presentation

Input: "make the popup slide up nicely"

**Target:** iOS with SwiftUI (assume native iOS; confirm if the project is cross-platform).

**Translated intent:** Present the popup as a modal bottom sheet with two detent heights, a visible drag indicator, spring-based presentation, and interactive dismissal.

**Terms:** `.sheet` with `.presentationDetents([.medium, .large])`, `.presentationDragIndicator(.visible)`, `.presentationCornerRadius`, interactive swipe-to-dismiss, dimmed backdrop, scroll-to-expand coordination when content scrolls.

**Platform notes:** On Android, use Material 3 `ModalBottomSheet` or `BottomSheetBehavior` with peek, half-expanded, and expanded states. In React Native, use a bottom-sheet library with snap points. In Flutter, use `showModalBottomSheet` with `DraggableScrollableSheet`.

**Rewritten brief:** Present the popup as a SwiftUI `.sheet` with medium and large detents, a visible drag indicator, rounded corners, and an interactive swipe-to-dismiss gesture. Ensure scrolling inside the large detent expands the sheet before the underlying content scrolls. Respect reduce motion. Verify by opening, dragging between detents, scrolling the sheet content, and dismissing on an iPhone simulator.

## Example 2: Background tracking

Input: "keep tracking in the background and tell me when I get to work"

**Target:** iOS and Android, native or cross-platform not yet specified.

**Translated intent:** There are two distinct capabilities here. Arrival detection should use geofencing. Continuous location is only needed if the product requires live tracking while the app is backgrounded.

**Terms:** Geofencing (iOS `CLCircularRegion` and `CLLocationManager.startMonitoring(for:)`; Android `GeofencingClient` with enter, exit, or dwell transitions), significant-location change (`startMonitoringSignificantLocationChanges`), background location mode on iOS, Android foreground service with `foregroundServiceType="location"` and a persistent notification, permission tiers (`whenInUse` versus `always`; fine versus background location), dwell latency, battery impact.

**Assumptions:** The user only needs an arrival notification, not live map tracking.

**Rewritten brief:** Implement arrival detection with geofencing around the workplace address and a local notification on entry, including dwell or hysteresis to avoid GPS jitter. Request foreground location first, then background location only when the user enables arrival alerts, with a rationale screen and settings recovery when denied. Verify on device with simulated location changes, app terminated, and permission denied and revoked states. Confirm battery impact is limited to the `balanced` accuracy level.

## Example 3: Feed scrolling performance

Input: "the feed feels laggy when I scroll, make it smooth"

**Target:** React Native with Expo (assume).

**Translated intent:** The feed needs a virtualized list, fixed-cost row layout, downsampled images, and stable item identities so scrolling holds the display frame budget.

**Terms:** `FlashList` or `FlatList` virtualization, `getItemLayout` or estimated item size, stable keys, memoized row components, image downsampling and caching, cursor pagination, prefetch threshold, skeleton shimmer for initial load, 60 or 120 Hz frame pacing, Hermes profiling.

**Rewritten brief:** Replace the feed list with a virtualized list, memoize the row component, stabilize keys, downsample and cache remote images, and add cursor pagination with a prefetch threshold. Render skeleton rows during initial load and keep the empty and error states. Measure scroll frame drops with React DevTools and a release-mode build on a physical device, targeting no sustained frames over 16.67 ms on a 60 Hz device.

## Example 4: Offline comment posting

Input: "let people post comments offline and have them show up when they're back online"

**Target:** Flutter app with a REST backend (assume).

**Translated intent:** Use an offline-first outbox with optimistic UI, idempotent server writes, and deterministic retry and ordering.

**Terms:** Local database as source of truth, outbox or mutation queue, optimistic UI with pending state, idempotency key per comment, retry with exponential backoff and jitter, ordered queue drain, rollback or failed state, conflict handling, sync cursor.

**Rewritten brief:** Store posted comments in the local database immediately with a pending status and render them optimistically in the list. Enqueue the mutation in an outbox with an idempotency key, retry with backoff and jitter when connectivity returns, and mark failed comments with a retry action. Preserve composer input on navigation and app restart. Verify in airplane mode, after process death, on duplicate retries, and after reconnecting with the app in the background.

## Example 5: Translation mode only

Invocation: `/mobile-app-dev translate "make the list scroll buttery and keep the login forever"`

**Target:** iOS and Android, stack unknown.

**Terms:** Virtualized list rendering, stable IDs, image downsampling, frame pacing, skeleton loading, prefetching; persistent session storage in Keychain on iOS and Keystore-backed storage on Android, refresh token rotation, silent refresh, logout invalidation.

**Why:** "Buttery" describes frame pacing and list virtualization under load, not an animation style. "Keep the login forever" is really persistent session storage plus token lifetime policy; indefinite sessions need refresh-token rotation and an explicit expiry and logout policy.

**Rewritten request:** Implement virtualized list rendering with stable IDs, image downsampling, and prefetching so scrolling stays within the display frame budget. Persist the session in Keychain on iOS and Keystore-backed secure storage on Android, refresh access tokens silently, rotate refresh tokens, and revoke them on logout. Verify scroll performance on a physical device and session restoration after app restart and token expiry.
