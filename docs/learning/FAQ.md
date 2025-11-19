# Orbit FAQ - Frequently Asked Questions

**📅 Updated:** November 19, 2025
**🎯 For:** New developers joining the Orbit project

---

## General Questions

### What is Orbit?

Orbit is a cross-platform spaced repetition learning system. It helps users remember what they learn by scheduling reviews at optimal intervals using scientifically-backed algorithms.

Think of it as Anki for the modern web - but designed for embedding in educational content, syncing across devices, and enabling learning research.

### Is this a production app or research project?

**Research first, product second.** Orbit is primarily a vehicle for exploring ideas in learning science. It's functional and used by real people, but the main goal is understanding how systems like this can work, not shipping features or polishing every edge.

See the [main README](../../Readme.md#L7) for Andy's explanation.

### Who maintains Orbit?

[Andy Matuschak](https://andymatuschak.org) created and directs Orbit. It's not a traditional open-source project seeking broad community contributions - it's research-driven with focused collaboration.

---

## Setup & Installation

### Why use Bun instead of npm/yarn?

Bun is **3-5x faster** than npm and includes a bundler, test runner, and runtime in one tool. The project standardized on Bun for:
- ✅ Faster installs and runs
- ✅ Better monorepo support
- ✅ Built-in TypeScript support
- ✅ Less configuration

See [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md#bun) for details.

### Do I need a Firebase account for local development?

**No!** The Firebase emulators run entirely locally. You only need a Firebase account if deploying to production.

```bash
cd packages/backend
bun run dev  # Starts local emulators, no account needed
```

### What Node.js version should I use?

**Node.js 20+ required** (project specifies Node 20)
**Node.js 22 recommended** (Active LTS as of Nov 2025)

The backend runs on Node 20 in production, but 22 is compatible and has performance improvements.

### Installation fails with "command not found: bun"

Install Bun:
```bash
curl -fsSL https://bun.sh/install | bash

# Then reload your shell
source ~/.bashrc  # or ~/.zshrc
```

See [GETTING_STARTED.md](./GETTING_STARTED.md#issue-1-bun-command-not-found) for more.

---

## Architecture & Design

### Why event sourcing instead of traditional database updates?

Event sourcing is perfect for Orbit because:

1. **Learning research needs complete history** - Every review, every interaction recorded
2. **Time-travel debugging** - Replay events to any point
3. **Analytics** - Rich data on learning patterns
4. **Flexibility** - Add new features by reprocessing events

Trade-off: More complex than CRUD, but worth it for this use case.

See [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md#1-event-sourcing) for details.

### What's the difference between Task and Event?

**Task:**
- A reviewable item (flashcard, cloze deletion, Q&A pair)
- Has content (question, answer)
- Has scheduling state (when due, interval)
- Mutable (state changes over time)

**Event:**
- A fact that occurred (user reviewed task, task created, etc.)
- Immutable (never changes)
- Past tense ("TaskReviewed", not "ReviewTask")
- Source of truth for deriving task state

🧠 **Mental Model:** Events are like Git commits (immutable history), Tasks are like files (current state derived from commits).

### Why use React Native instead of separate native apps?

React Native allows:
- ✅ Share 80%+ code between iOS, Android, and web
- ✅ Faster development iteration
- ✅ Consistent UX across platforms
- ✅ Single team can maintain all platforms

Trade-off: Slightly larger bundle size than pure native, but development speed gains outweigh this.

### What's a monorepo and why does Orbit use one?

A **monorepo** stores multiple packages in one repository:

```
orbit/
└── packages/
    ├── core/       # Package 1
    ├── app/        # Package 2
    └── backend/    # Package 3
```

**Benefits:**
- ✅ Share code easily between packages
- ✅ Atomic commits across packages
- ✅ Consistent tooling and dependencies
- ✅ Easier refactoring

**Trade-offs:**
- Larger repo clone
- More complex build setup (Bun handles this well)

See [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) for details.

---

## Development Workflow

### How do I run just the mobile app?

```bash
cd packages/app
bun start

# Then:
# - Press 'w' for web
# - Press 'i' for iOS simulator
# - Press 'a' for Android emulator
# - Scan QR with Expo Go on your phone
```

### How do I test backend changes?

```bash
cd packages/backend
bun run dev         # Start emulators

# In another terminal:
bun run test        # Run backend tests
```

The Firebase emulators run entirely locally - no cloud deployment needed!

### How do I add a new package to the monorepo?

1. Create directory in `packages/`:
   ```bash
   mkdir packages/my-new-package
   cd packages/my-new-package
   ```

2. Create `package.json`:
   ```json
   {
     "name": "@withorbit/my-new-package",
     "version": "0.0.1",
     "main": "./dist/index.js",
     "types": "./dist/index.d.ts",
     "private": true
   }
   ```

3. Create `tsconfig.json`:
   ```json
   {
     "extends": "../tsconfig.base.json",
     "compilerOptions": {
       "outDir": "./dist"
     },
     "include": ["src"]
   }
   ```

4. Run `bun install` from root
5. Add to build scripts if needed

### What's the difference between `.web.ts` and `.native.ts` files?

Platform-specific file extensions:

- **`.ts`** - Shared code (runs everywhere)
- **`.web.ts`** - Web-only code (browser)
- **`.native.ts`** - React Native-only code (mobile)

The bundler automatically picks the right file:
```typescript
import { fetch } from './fetch';
// Uses fetch.web.ts in browser
// Uses fetch.native.ts in React Native
// Uses fetch.ts if no platform-specific version
```

See [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md#platform-specific-files) for examples.

---

## React Native Specific

### What's the difference between React and React Native?

**React (Web):**
```jsx
<div onClick={() => alert('clicked')}>
  <span>Hello</span>
</div>
```

**React Native:**
```jsx
<View onPress={() => Alert.alert('clicked')}>
  <Text>Hello</Text>
</View>
```

**Key differences:**
- No HTML - use `<View>`, `<Text>`, etc.
- No CSS - use `StyleSheet.create({})`
- Different events - `onPress` not `onClick`
- Platform-specific APIs

But: Same hooks, same component patterns, same React!

### What is Expo and why does Orbit use it?

**Expo** is a framework for React Native that provides:
- 📦 Pre-built native modules (camera, notifications, etc.)
- 🔄 Over-the-air updates (update app without app store)
- 🚀 Easier development (no Xcode/Android Studio needed)
- 📱 Expo Go app for testing

Like `create-react-app` but for React Native.

### Can I use web libraries in React Native?

**Sometimes.** Libraries must:
- ✅ Not use DOM APIs (`document`, `window`, etc.)
- ✅ Not use browser-only features
- ✅ Be pure JavaScript or have React Native support

**Safe to use:**
- lodash, date-fns, uuid
- Most state management (zustand, redux)
- Business logic libraries

**Won't work:**
- jQuery, D3.js (DOM-dependent)
- Browser-specific polyfills
- CSS frameworks

---

## TypeScript

### Why does TypeScript complain about `@withorbit/core` not found?

**Solution:** Build the packages first:
```bash
bun run build
```

Workspace packages need to be built before TypeScript can find their types.

### What's `__opaqueType` in type definitions?

**Branded types** for type safety:

```typescript
export type TaskID = string & { __taskIDOpaqueType: never };
```

This prevents accidentally using a regular string as a TaskID:

```typescript
const id: TaskID = "abc123";       // ❌ Error
const id: TaskID = "abc123" as TaskID;  // ✅ OK
const id = generateTaskID();       // ✅ OK (returns TaskID)
```

It's a compile-time-only check - at runtime it's just a string.

### How do I add a new type to `core`?

1. Define type in appropriate file (e.g., `core/src/entities/myEntity.ts`)
2. Export from `core/src/index.ts`
3. Rebuild: `bun run build`
4. Import in other packages: `import { MyType } from "@withorbit/core"`

---

## Testing

### What testing framework does Orbit use?

**Jest 29** for unit and integration tests.

Note: Vitest is faster and modern (2025 trend), but **Jest is correct for React Native** projects. See [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md#jest---v2970) for comparison.

### How do I run tests for a specific package?

```bash
# Option 1: cd into package
cd packages/core
bun test

# Option 2: From root with filter
cd packages
jest --projects core

# Option 3: File pattern
bun test task.test.ts
```

### How do I mock Firebase in tests?

Use Firebase emulators or mock the Firebase SDK:

```typescript
jest.mock('firebase-admin', () => ({
  firestore: jest.fn(() => ({
    collection: jest.fn(),
    // ...
  })),
}));
```

See backend tests for examples: [`packages/backend/__tests__/`](../../packages/backend/__tests__/)

---

## Firebase & Backend

### What Firebase services does Orbit use?

- **Cloud Functions** - API and background jobs
- **Firestore** - Database (NoSQL)
- **Cloud Storage** - File uploads
- **Authentication** - User auth
- **Cloud Messaging** - Push notifications

### How do I deploy to Firebase?

```bash
cd packages/backend

# Build first
bun run build

# Deploy functions
bun run deploy

# Deploy Firestore rules
bun run deployFirestoreConfig
```

**Note:** You need appropriate Firebase project permissions!

### What's the difference between Firebase client and admin SDKs?

**Client SDK** (`firebase`):
- Used in app (mobile/web)
- User authentication
- Client-side security rules
- Version: v10.7.1 (project)

**Admin SDK** (`firebase-admin`):
- Used in backend (Cloud Functions)
- Server-side, full access
- No security rules (runs as admin)
- Version: v12.0.0 (project)

---

## Contributing

### Can I just open a PR with a new feature?

**Better approach:**
1. Check existing issues first
2. Look for "help wanted" issues
3. Discuss substantial changes before implementing
4. Start with small bug fixes to get familiar

Remember: Orbit is research-focused, not seeking open-ended contributions. See [main README contributing section](../../Readme.md#contributing).

### What's the code style?

- **ESLint** enforces style
- **Prettier** formats code
- **TypeScript** strict mode

Run before committing:
```bash
bun run lint:fix   # Auto-fix issues
bun run build      # Ensure it compiles
bun run test       # Ensure tests pass
```

### How do I find a good first issue?

Check GitHub issues with label ["🚩 Help wanted"](https://github.com/andymatuschak/orbit/issues?q=is%3Aopen+is%3Aissue+label%3A%22🚩+Help+wanted%22)

See also: [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)

---

## Common Errors

### "Cannot find module '@withorbit/core'"

**Cause:** Packages not built
**Fix:**
```bash
bun run build
```

### "Port 5001 already in use"

**Cause:** Firebase emulator already running
**Fix:**
```bash
lsof -ti:5001 | xargs kill -9
# Or change port in firebase.json
```

### "Unable to resolve module"

**Cause:** Metro bundler cache issue
**Fix:**
```bash
cd packages/app
bun start --clear
```

### TypeScript errors after pulling latest

**Fix:**
```bash
bun install
bun run build
```

See [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md) for more troubleshooting.

---

## Performance

### Why is bun install/build so fast?

Bun is written in Zig (low-level systems language) and uses:
- Native speed (not JavaScript)
- Parallel processing
- Optimized algorithms

3-5x faster than npm in most cases!

### Why is the React Native bundle large?

React Native includes:
- React library
- Native bridge code
- All imported npm packages
- Platform polyfills

**Optimize with:**
- Code splitting (where possible)
- Tree shaking (remove unused code)
- Production builds (minification)

---

## Miscellaneous

### What license is Orbit under?

**Dual license:**
- **Libraries:** Apache 2.0 (permissive)
- **App/Backend:** Choose:
  - AGPL 3.0+ (strong copyleft), OR
  - BUSL 1.1 (becomes Apache 2.0 after 3 years)

See [LICENSE file](../../LICENSE) and [README](../../Readme.md#license).

### Can I use Orbit's code in my own project?

**Libraries (core, api, etc.):** Yes! Apache 2.0 licensed.

**App/Backend:** Check license requirements. AGPL requires open-sourcing your modifications if you run it as a service.

### Where can I learn more about spaced repetition?

- **Nicky Case:** https://ncase.me/remember/ (interactive explanation)
- **Andy Matuschak:** https://numinous.productions/ttft/ (mnemonic medium)
- **Gwern:** https://www.gwern.net/Spaced-repetition (comprehensive review)
- **SuperMemo:** https://supermemo.guru/wiki/Spaced_repetition (original research)

### How does Orbit compare to Anki?

**Similarities:**
- Spaced repetition algorithm
- Flashcards and cloze deletions
- Cross-platform

**Differences:**
- Orbit is cloud-first (Anki is desktop-first)
- Orbit embeds in websites (Anki is standalone)
- Orbit is research-focused (Anki is mature product)
- Orbit uses modern web tech (Anki uses Qt)

**Use Anki if:** You want mature, feature-rich, offline-first app

**Use Orbit if:** You're an author embedding prompts in content, or interested in research

---

## Getting Help

### Where do I ask questions?

1. **Check this FAQ first**
2. **Read relevant docs** in `docs/learning/`
3. **Search GitHub issues**
4. **Open a new issue** (if it's a bug or feature request)
5. **Email Andy** (for substantial collaboration): andy@andymatuschak.org

### I'm still stuck after reading all the docs!

That's okay! Complex codebases take time to understand.

**Next steps:**
1. Try [CODE_TOURS.md](./CODE_TOURS.md) - guided walkthroughs
2. Try [EXERCISES.md](./EXERCISES.md) - hands-on practice
3. Debug with `console.log` - old-fashioned but effective
4. Ask specific questions in GitHub issues

---

## Quick Answers

**"Should I use npm or bun?"** → Bun

**"Do I need Firebase account?"** → Not for local dev

**"Can I use React libraries?"** → Most yes, some no (check for DOM usage)

**"What Node version?"** → 20+ (22 recommended)

**"Event sourcing or CRUD?"** → Event sourcing (it's core to Orbit)

**"Where do I start?"** → [GETTING_STARTED.md](./GETTING_STARTED.md)

**"Can I contribute?"** → Yes, but read [contributing guide](../../Readme.md#contributing) first

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Maintained by:** Orbit docs team
