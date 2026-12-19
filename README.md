# mobile-app-dev

An agent skill that turns vague mobile app ideas into precise iOS, Android, React Native/Expo, and Flutter vocabulary, rewrites the request so an AI can execute it accurately, then enforces ambitious native craft, device-state grounding, specialist delegation, and permanent rule capture.

## What it does

- **Mobile vocabulary translation first:** maps casual language such as "slide up nicely", "keep tracking in the background", or "smooth scrolling" to exact APIs, mechanisms, and parameters for the target platform.
- **Rewrite for execution:** restates the request as screen or flow, platforms and stack, behaviors with parameters, constraints, and device-state verification.
- **Ambitious native craft:** pushes for complete, high-craft implementations with proper loading, empty, error, offline, keyboard, safe-area, dark-mode, accessibility, and permission states.
- **Visual and device-state grounding:** asks for screenshots, recordings, logs, or traces when visual, gesture, lifecycle, or location ambiguity blocks progress.
- **Specialist delegation:** splits large work across UI and motion, platform and native bridge, state and sync, and mobile QA roles with paths and acceptance criteria.
- **Permanent rule capture and build proof:** appends every correction to `AGENTS.md` or the project rules location, then proves the work with build, test, and simulator or device verification.

## Install globally

Install once for every project:

```bash
npx skills add skyjuice/mobile-app-dev -g -y
```

## Install in a local project

Run this from the root of the project that should use the skill:

```bash
npx skills add skyjuice/mobile-app-dev -y
```

The CLI installs the skill into `.agents/skills/mobile-app-dev/` and records it in `skills-lock.json`. Commit both so teammates and their coding agents get the same skill.

To install from a local checkout instead, run this inside the target project:

```bash
npx skills add /path/to/mobile-app-dev -y
```

Or copy the skill folder manually:

```bash
mkdir -p .agents/skills
cp -R /path/to/mobile-app-dev/skills/mobile-app-dev .agents/skills/mobile-app-dev
```

## Use

Call the skill by name in a session, or ask for the translation directly:

```text
/mobile-app-dev make the popup slide up nicely and keep tracking in the background
```

```text
/mobile-app-dev translate "make the list scroll buttery and keep the login forever"
```

Translation mode returns the target platform, precise terms, platform differences, and an AI-ready rewritten request without changing code.

## Repository layout

```text
skills/
  mobile-app-dev/
    SKILL.md
    references/
      platform-matrix.md
      rewrite-examples.md
      terminology-bank.md
```

The skill follows the open Agent Skills format: a directory with `SKILL.md` and optional `references/` files loaded on demand.

## License

MIT. See [LICENSE](./LICENSE).
