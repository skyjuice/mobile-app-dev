---
name: mobile-app-dev
description: Translates vague mobile app ideas into precise iOS, Android, React Native/Expo, and Flutter terminology for UI, gestures, system behavior, and architecture; enforces high-craft native execution; grounds work in visual references and device state; delegates isolated work to specialist mobile subagents; and saves every correction as a permanent rule. Use when building iOS, Android, React Native/Expo, or Flutter apps; when translating casual interaction descriptions (for example "slide up nicely", "keep tracking in the background", or "smooth scrolling") into exact mobile engineering terms; or when a correction must become a lasting project rule.
---

# Mobile App-Dev Workflow

Apply these five rules on every mobile development task. Rule 1 comes first. If the user only asks for terminology translation, run Translation mode and stop after the translation; otherwise translate first, then build and verify.

## 1. Mobile vocabulary translation first

When the user describes a UI interaction, animation, system behavior, permission flow, or architecture choice in casual language, translate it into precise mobile engineering and design terminology before planning or coding.

1. **Detect the platform and stack.** Identify native iOS (UIKit or SwiftUI), native Android (Views or Jetpack Compose), React Native/Expo, Flutter, or a shared architecture. Match the target platform's APIs and conventions; do not blend iOS and Android behavior by accident.
2. **Map each vague phrase to exact terms.** Name the mechanism, API, platform behavior, or design token that changes the implementation. Prefer the real API or framework term over a generic adjective.
3. **Show a short translation.** Keep it to 3 to 7 lines:
   - **Target:** platform, stack, and relevant OS range when known.
   - **Translated intent:** one sentence in precise terms.
   - **Terms:** `term` (what it controls), `term` (what it controls), and so on.
   - **Platform notes:** only when iOS, Android, or the cross-platform layer behaves differently.
   - **Assumptions:** only when a choice materially affects the result.
4. **Rewrite the request.** Restate what you will build as `[screen or flow] + [platforms and stack] + [UI, gesture, and system behaviors with parameters] + [constraints] + [device-state verification]`. Use this rewrite as the working brief and as acceptance criteria.
5. **Use the terms consistently.** Use the same vocabulary in the plan, code, comments, tests, and final report. Adopt the user's preferred term whenever they correct you.

Ask a clarifying question only when an ambiguity changes platform behavior, permissions, architecture, or the user-visible result. Otherwise state a reasonable assumption and proceed.

- Load `references/terminology-bank.md` when you need a starting vocabulary map.
- Load `references/platform-matrix.md` when matching one concept across iOS, Android, React Native/Expo, and Flutter.
- Load `references/rewrite-examples.md` when you need a pattern for the translation output.
- Extend these maps with the project's real APIs and terms instead of forcing an entry to fit.

### Translation mode (translation only)

When invoked like `/mobile-app-dev translate "make the popup slide up nicely"` or asked "what is the mobile term for this?":

- Return the target platform and stack when inferable, the term mapping, why each term applies, platform-specific API or behavior differences that matter, and a precise rewritten request ready to hand to an AI.
- Flag when a vague phrase has multiple valid technical interpretations. For example, "keep tracking in the background" could mean continuous foreground-service tracking, significant-location change updates, or arrival-only geofencing. List the distinct options briefly so the user can choose.
- Do not implement code unless asked.

## 2. Ambitious ("delusional") native craft

- Never ship generic web-feeling boilerplate, unstyled alerts, system-default dialogs where a designed flow belongs, or blocking spinners.
- Default to native-feeling polish:
  - 60/120 fps gesture-driven transitions with interruptible animations.
  - Platform-appropriate navigation and controls that follow the Apple Human Interface Guidelines or Material 3.
  - Instant optimistic mutations with rollback on failure.
  - Graceful offline, loading, empty, error, and permission-denied states.
  - Proper keyboard avoidance, safe-area and edge-to-edge layout, dark mode, dynamic type or font scaling, and accessible touch targets and semantics.
- Use native platform APIs first. In React Native, Expo, or Flutter, reach for a native module or platform-adaptive component when the shared abstraction would feel cheap, block gestures, or miss a performance budget.
- Handle complete states: skeleton loading, retry, offline, permission not determined, granted, denied, permanently denied, restricted, and interrupted flows.
- Avoid placeholders, TODO handlers, dummy permission flows, fake success states, and hidden disabled controls unless the user explicitly asks for a stub.
- Choose the ambitious version within scope. Do not invent unrelated features or quietly change requirements. When trade-offs exist, pick the strongest option that fits the acceptance criteria and explain the choice briefly.
- Respect device budgets: no blocking I/O on the main thread, no unnecessary full-tree re-renders, virtualized lists for long content, and bounded image caches.

## 3. Visual and device-state grounding

- Before building complex screens or custom animations, inspect reference screenshots, Figma frames, recordings, or existing screen components to match spacing, typography, motion, and platform conventions.
- For layout glitches, gesture conflicts, or map and location bugs, request a simulator or device screenshot, screen recording, native logcat, or Xcode trace instead of guessing from text alone.
- For lifecycle, permission, and background bugs, request the device state: OS version, cold or warm start, foreground or background, permission status, network state, low-power mode, and logs.
- If no reference exists and the ambiguity would change the result, ask for one concrete artifact. If you can proceed safely, state the assumption and keep moving.
- Ground verification in actual simulator or device output, not code inspection alone.

## 4. Specialized mobile subagent delegation

- Use isolated roles when the work is large enough to parallelize cleanly:
  - **UI / Motion Engineer:** layouts, safe areas, keyboard avoidance, gestures, haptics, micro-interactions, and accessibility.
  - **Platform / Native Bridge:** permissions, GPS and geofencing, background services, push notifications, deep links, secure storage, and native modules.
  - **State and Sync Architect:** local cache, offline queue, conflict resolution, API and realtime state, authentication flows, and navigation state.
  - **Mobile QA and Edge-Case Verifier:** cold and warm starts, background and foreground lifecycle transitions, airplane mode, revoked OS permissions, low-power mode, dark mode, dynamic type, and small or large screens.
- Pass file paths, target platform and OS versions, constraints, interfaces, and clear acceptance criteria, not huge files or full conversation dumps.
- Keep architecture, integration, and final verification with the main agent. Review every delegated change before accepting it.
- If subagents are unavailable, run the roles sequentially yourself. Do not force delegation on small tasks.

## 5. Continuous rule capture and simulator/build proof

### Capture every correction

- When the user corrects a styling choice, navigation pattern, permission flow, library convention, or platform behavior, immediately append a concise permanent rule to `AGENTS.md` (or the project's existing rules file, such as `CLAUDE.md` or `.cursor/rules`) before continuing the task.
- Use this form: `- Do <specific behavior>.` or `- Never <specific behavior>; <do this instead>.`
- Place the rule in the most relevant section, or under `## Working rules` when no section fits. Deduplicate: update an existing rule instead of adding a near-duplicate.
- Preference order: the project's existing rules location, then root `AGENTS.md`, then create `AGENTS.md`. If both `AGENTS.md` and `CLAUDE.md` exist, keep `AGENTS.md` canonical. If `.cursor/rules` is the established canonical rules location, follow it and do not duplicate.
- Capture durable preferences only, not one-off task details.

### Prove it compiles and runs

- Never mark a task complete based on code inspection alone.
- Run the relevant typecheck, lint, build, and test commands for the stack, for example `xcodebuild`, `gradlew`, `npx expo export` or `npx expo-doctor`, `flutter analyze` or `flutter test`, and the project's unit or E2E suites.
- Verify lifecycle and permission edge cases: cold start, background and foreground return, airplane mode, revoked permission, and restoration after process death when relevant.
- For UI and motion work, run on a simulator, emulator, or device and exercise gestures, keyboard behavior, rotation, dark mode, and dynamic type when relevant.
- Report the exact commands run and the observed result. If something could not be verified because a simulator, device, signing identity, or credential was unavailable, say so plainly and do not call the task done.

## Task loop

1. Translate the request into mobile terms and a rewritten brief.
2. Check for visual and device-state references; ask only if the missing reference blocks progress.
3. Design screens, navigation, state, and platform interfaces, then delegate isolated parts with paths and acceptance criteria.
4. Build the complete native-feeling implementation.
5. Integrate, run, test, and verify against the brief on the target platform.
6. Capture any correction as a permanent rule, then report the proof.

## References

- `references/terminology-bank.md`: starting vocabulary maps for mobile UI, gestures, system services, data, architecture, and performance.
- `references/platform-matrix.md`: concept-by-concept mapping across iOS, Android, React Native/Expo, and Flutter.
- `references/rewrite-examples.md`: examples of vague mobile requests translated into precise, AI-ready briefs.
