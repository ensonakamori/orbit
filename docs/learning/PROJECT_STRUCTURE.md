# Orbit Project Structure

**⏱️ Time to read:** 20 minutes
**🎯 Goal:** Navigate the monorepo confidently
**📅 Updated:** November 19, 2025

---

## Monorepo Overview

Orbit uses a **monorepo** structure with Bun workspaces. All packages live in `packages/` and are independently buildable but can depend on each other.

🧠 **Mental Model:** Think of it like a city with different districts - each has its own purpose but they're all connected by roads (imports/exports).

```
orbit/                          # Root
├── packages/                   # All source code here
│   ├── core/                   # 🏛️ Domain logic (tasks, events, schedulers)
│   ├── api/                    # 📋 API type definitions
│   ├── api-client/             # 🔌 API client implementation
│   ├── app/                    # 📱 Mobile & web app (React Native + Expo)
│   ├── backend/                # ☁️ Cloud functions (Firebase)
│   ├── ui/                     # 🎨 Shared React Native components
│   ├── store-shared/           # 💾 Storage interfaces
│   ├── store-fs/               # 📂 File system storage (Node/RN)
│   ├── store-web/              # 🌐 IndexedDB storage (browser)
│   ├── sync/                   # 🔄 Sync logic
│   ├── web-component/          # 🔌 Embeddable web component
│   ├── ingester/               # 📝 Markdown → tasks
│   ├── interpreter/            # 🔍 Content parsing
│   ├── anki-import/            # 📥 Anki deck import
│   ├── embedded-support/       # 🤝 Shared embed code
│   ├── sample-data/            # 🎲 Test data
│   └── docs/                   # 📚 Documentation site
├── docs/                       # Project documentation
│   └── learning/               # ← YOU ARE HERE
├── package.json                # Root workspace config
├── bun.lockb                   # Dependency lock file
└── LICENSE*                    # License files
```

---

## Core Packages (Start Here)

### `core/` - Domain Logic

**Purpose:** Pure TypeScript business logic
**Runs on:** Node, Browser, React Native (everywhere!)
**No dependencies on:** UI, storage, network

```
packages/core/src/
├── index.ts                    # Main exports
├── entities/
│   ├── task.ts                 # ⭐ Task entity and types
│   └── attachmentReference.ts  # File attachments
├── event.ts                    # ⭐ All event types
├── eventReducer.ts             # ⭐ Event → state computation
├── schedulers/
│   └── spacedRepetitionScheduler.ts  # ⭐ SRS algorithm
├── reviewQueue.ts              # Task queue management
├── generateUniqueID.ts         # ID generation
└── __tests__/                  # Unit tests
```

**Key files to read:**
1. [`task.ts:1-100`](../../packages/core/src/entities/task.ts#L1-L100) - Understand `Task` interface
2. [`event.ts`](../../packages/core/src/event.ts) - All event types
3. [`eventReducer.ts`](../../packages/core/src/eventReducer.ts) - How events create state
4. [`spacedRepetitionScheduler.ts`](../../packages/core/src/schedulers/spacedRepetitionScheduler.ts) - SRS math

🎯 **Remember:** `core` has ZERO external dependencies - it's pure logic!

### `ui/` - Shared Components

**Purpose:** React Native components used across platforms
**Runs on:** Browser, React Native
**Dependencies:** `core` only

```
packages/ui/src/
├── index.ts
├── components/
│   ├── Button.tsx              # Custom button
│   ├── Card.tsx                # Card container
│   ├── Icon.tsx                # Icon system
│   ├── TextInput.tsx           # Form input
│   ├── PromptFieldRenderer/   # Render Q&A and cloze
│   └── *.stories.tsx           # Storybook stories
├── styles/
│   └── colors.ts               # Color system
└── util/
    └── hooks/                  # Custom hooks
```

**Key files:**
- [`Button.tsx`](../../packages/ui/src/components/Button.tsx) - Button component example
- [`Icon.tsx`](../../packages/ui/src/components/Icon.tsx) - Icon usage
- [`PromptFieldRenderer/`](../../packages/ui/src/components/PromptFieldRenderer/) - Task rendering

🌉 **Bridge from React:** These look like normal React components but use React Native primitives (`<View>`, `<Text>` instead of `<div>`, `<span>`).

### `app/` - Mobile Application

**Purpose:** The actual user-facing app (iOS, Android, Web)
**Tech:** React Native + Expo SDK 51
**Dependencies:** `core`, `ui`, `store-*`, `api-client`

```
packages/app/src/
├── index.js                    # Entry point
├── app/                        # Expo Router app directory
│   ├── (tabs)/                 # Tab navigation
│   ├── _layout.tsx             # Root layout
│   └── [...routes].tsx         # Other routes
├── authentication/             # Auth flow
├── reviewSession/              # Review UI
├── embedded/                   # Web component support
├── model2/                     # ❓ Needs investigation
└── util/
    └── store.ts                # Storage setup
```

**Navigation:** Uses Expo Router (file-based routing)
- `app/(tabs)/index.tsx` → Home tab
- `app/(tabs)/review.tsx` → Review tab
- `app/settings.tsx` → Settings screen

**Key files:**
- [`reviewSessionManager.ts`](../../packages/app/src/reviewSessionManager.ts#L1-L50) - Review session logic
- [`ReviewSessionContainer.tsx`](../../packages/app/src/ReviewSessionContainer.tsx) - Review UI

🎯 **Remember:** `app/` directory uses Expo Router (file-based, like Next.js)

### `backend/` - Cloud Functions

**Purpose:** Firebase Cloud Functions (API, notifications, etc.)
**Runs on:** Node.js 20 (Firebase)
**Dependencies:** `core`, `api`, `store-shared`

```
packages/backend/src/
├── index.ts                    # Exports all functions
├── api/
│   └── endpoints/              # REST API handlers
├── firebaseFunctions/
│   ├── sync/                   # Sync endpoints
│   └── tasks/                  # Task endpoints
├── db/                         # Firestore helpers
├── email/                      # Email notifications
├── notifications/              # Push notifications
├── logging/                    # Analytics logging
└── fileStorageService/         # Cloud storage
```

**Deployment:**
```bash
cd packages/backend
bun run deploy              # Deploy to Firebase
```

**Local development:**
```bash
bun run dev                 # Start emulators
# Visit http://localhost:4000 for UI
```

**Key files:**
- [`api.ts`](../../packages/backend/src/api.ts) - API setup
- [`sync/`](../../packages/backend/src/firebaseFunctions/sync/) - Sync logic

---

## Storage Packages

### `store-shared/` - Abstract Interfaces

**Purpose:** TypeScript interfaces for storage
**No implementation:** Just types and interfaces

```typescript
// Example from store-shared
export interface EventStore {
  ingestEvents(events: Event[]): Promise<void>;
  listEvents(query: EventQuery): Promise<Event[]>;
  // ...
}
```

### `store-fs/` - File System Storage

**Purpose:** Storage for Node.js and React Native
**Uses:** Node `fs` module or React Native File System
**Storage:** JSON files on disk or device

### `store-web/` - Browser Storage

**Purpose:** Storage for web browsers
**Uses:** IndexedDB (primary), localStorage (metadata)
**Storage:** In-browser database

🧠 **Mental Model:** Same interface, different implementation - like different database drivers (MySQL, PostgreSQL) with same query language.

---

## Integration Packages

### `web-component/` - Embeddable Widget

**Purpose:** `<orbit-reviewarea>` web component for authors
**Runs on:** Any website (vanilla JS)
**Build:** Bundles to single JS file

**Usage example:**
```html
<script src="https://js.withorbit.com/orbit-web-component.js"></script>
<orbit-prompt question="What is 2+2?" answer="4"></orbit-prompt>
```

### `ingester/` - Markdown Processor

**Purpose:** Convert markdown files to Orbit tasks
**Used by:** Authors creating content

**Example input:**
```markdown
Q. What is spaced repetition?
A. A learning technique using increasing intervals.
```

### `anki-import/` - Anki Integration

**Purpose:** Import Anki `.apkg` decks
**Converts:** Anki cards → Orbit tasks

---

## Platform-Specific Files

Orbit uses file extensions to handle platform differences:

### File Naming Convention

```
fetch.ts           # ← Shared code (both platforms)
fetch.web.ts       # ← Web-only override
fetch.native.ts    # ← React Native override
```

**Resolution rules:**
1. If `.web.ts` or `.native.ts` exists, use that
2. Otherwise fall back to `.ts`

**Examples in codebase:**
```
packages/api-client/src/util/
├── fetch.ts           # Shared fetch logic
├── fetch.web.ts       # Browser-specific fetch
└── fetch.native.ts    # React Native fetch
```

### When to use which extension

**`.ts` (shared):**
- Business logic
- Pure functions
- Type definitions
- Utilities

**`.web.ts`:**
- Browser-specific APIs (DOM, localStorage)
- Web-only optimizations
- Browser polyfills

**`.native.ts`:**
- React Native APIs
- Mobile-specific features
- Platform modules

🎯 **Remember:** Metro (RN bundler) and Webpack (web) automatically pick the right file!

---

## Dependencies Between Packages

### Dependency Graph

```
         core (no deps)
          ↑   ↑   ↑
          │   │   │
    ┌─────┘   │   └────┐
    │         │        │
   api    store-shared  ui
    ↑         ↑        ↑
    │         │        │
api-client  store-*    │
    ↑         ↑        │
    └────┬────┴────────┘
         │
        app
```

**Dependency rules:**
1. **`core`** depends on nothing (pure logic)
2. **`api`** and **`store-shared`** depend only on `core`
3. **Implementation packages** depend on interfaces
4. **`app`** depends on everything
5. **`backend`** depends on `core`, `api`, `store-shared`

### Import Examples

```typescript
// From app package
import { Task, Event } from "@withorbit/core";
import { Button, Card } from "@withorbit/ui";
import { OrbitAPIClient } from "@withorbit/api-client";
import { IndexedDBEventStore } from "@withorbit/store-web";

// ✅ Valid - app can import from anywhere

// From core package
import { Task } from "./entities/task";  // ✅ Internal imports only
import { Button } from "@withorbit/ui";  // ❌ Invalid - no UI deps!
```

---

## Configuration Files

### Root Level

```
orbit/
├── package.json           # Workspace configuration
├── bun.lockb              # Dependency lock (binary)
├── .eslintrc.js           # ESLint config
├── .prettierrc.js         # Prettier config
└── tsconfig.json          # Root TypeScript config
```

### Package Level (in packages/)

```
packages/
├── tsconfig.base.json      # Shared TS config
├── tsconfig.json           # Root TS config for packages
├── .eslintrc.js            # Shared ESLint config
├── .prettierrc.js          # Shared Prettier config
├── jest.config.js          # Jest configuration
└── babel.config.js         # Babel configuration
```

### Individual Package

```
packages/app/
├── package.json            # Package dependencies
├── tsconfig.json           # TypeScript config
├── app.json                # Expo configuration
└── firebase.json           # Firebase config (backend only)
```

---

## Finding Files

### By Feature

**Want to understand tasks?**
- Start: [`packages/core/src/entities/task.ts`](../../packages/core/src/entities/task.ts)
- UI: [`packages/ui/src/components/PromptFieldRenderer/`](../../packages/ui/src/components/PromptFieldRenderer/)
- App: [`packages/app/src/reviewSession/`](../../packages/app/src/reviewSession/)

**Want to understand events?**
- Types: [`packages/core/src/event.ts`](../../packages/core/src/event.ts)
- Reducer: [`packages/core/src/eventReducer.ts`](../../packages/core/src/eventReducer.ts)
- Storage: [`packages/store-shared/src/`](../../packages/store-shared/src/)

**Want to understand scheduling?**
- Algorithm: [`packages/core/src/schedulers/spacedRepetitionScheduler.ts`](../../packages/core/src/schedulers/spacedRepetitionScheduler.ts)
- Queue: [`packages/core/src/reviewQueue.ts`](../../packages/core/src/reviewQueue.ts)

**Want to understand API?**
- Types: [`packages/api/src/`](../../packages/api/src/)
- Client: [`packages/api-client/src/`](../../packages/api-client/src/)
- Backend: [`packages/backend/src/api/`](../../packages/backend/src/api/)

### By Technology

**React Native components:**
- [`packages/ui/src/components/`](../../packages/ui/src/components/)
- [`packages/app/src/`](../../packages/app/src/)

**Firebase functions:**
- [`packages/backend/src/firebaseFunctions/`](../../packages/backend/src/firebaseFunctions/)

**TypeScript types:**
- [`packages/core/src/`](../../packages/core/src/)
- [`packages/api/src/`](../../packages/api/src/)

**Tests:**
- Unit: `packages/*/src/**/*.test.ts`
- Integration: `packages/*/__tests__/`

---

## Build Output

After running `bun run build`:

```
packages/*/
├── src/              # Source code (TypeScript)
└── dist/             # Built output (JavaScript)
    ├── *.js          # Compiled JavaScript
    ├── *.d.ts        # Type definitions
    └── *.js.map      # Source maps
```

**Import resolution:**
- Development: Points to `src/` (TypeScript)
- Production: Points to `dist/` (JavaScript)

---

## Testing Structure

### Unit Tests

```
packages/*/src/**/*.test.ts     # Co-located with source
```

Example:
```
packages/core/src/
├── task.ts
└── task.test.ts               # Tests for task.ts
```

### Integration Tests

```
packages/*/__tests__/           # Integration tests
```

Example:
```
packages/backend/__tests__/
└── api.test.ts                # API integration tests
```

### Running Tests

```bash
# All tests
bun run test

# Specific package
cd packages/core
bun test

# Watch mode
bun test --watch

# Coverage
bun test --coverage
```

---

## Development Workflow

### Typical Development

```bash
# Terminal 1: Watch mode (auto-rebuild on changes)
bun run watch

# Terminal 2: Run app
cd packages/app
bun start

# Terminal 3: Run backend emulators
cd packages/backend
bun run dev

# Make changes in src/ - they auto-rebuild!
```

### Adding a New File

**In existing package:**
1. Create file in `src/`
2. Export from `index.ts` (if public API)
3. TypeScript auto-compiles

**New package:**
1. Create `packages/new-package/`
2. Add `package.json` with name `@withorbit/new-package`
3. Add to root `package.json` workspaces (automatic)
4. Run `bun install`

---

## Next Steps

**Now that you understand the structure:**

1. **Explore packages in order:**
   - [`core/`](../../packages/core/src/) - Domain logic
   - [`ui/`](../../packages/ui/src/) - Components
   - [`app/`](../../packages/app/src/) - Application

2. **Read detailed guides:**
   - [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md) - How packages fit together
   - [CODE_TOURS.md](./CODE_TOURS.md) - Follow data through packages

3. **Learn patterns:**
   - [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md) - Code standards

---

## Quick Reference

**Key commands:**
```bash
bun install         # Install all packages
bun run build       # Build all packages
bun run watch       # Watch mode
bun run test        # Run all tests
```

**Key directories:**
```bash
packages/core       # Domain logic
packages/app        # Mobile app
packages/backend    # Cloud functions
packages/ui         # Components
```

**File extensions:**
```bash
.ts                 # Shared code
.web.ts             # Web only
.native.ts          # React Native only
```

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Confidence:** High
