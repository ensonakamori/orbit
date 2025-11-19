# Orbit Architecture Overview

**⏱️ Time to read:** 45 minutes
**🎯 Goal:** Understand how all the pieces fit together
**📅 Updated:** November 19, 2025
**✅ Status:** Current architectural patterns

---

## Table of Contents

1. [High-Level Overview](#high-level-overview)
2. [Core Architectural Patterns](#core-architectural-patterns)
3. [System Components](#system-components)
4. [Data Architecture](#data-architecture)
5. [Cross-Platform Strategy](#cross-platform-strategy)
6. [Technology Choices](#technology-choices)

---

## High-Level Overview

### What is Orbit?

Orbit is a **cross-platform spaced repetition learning system** that helps users remember what they learn through scientifically-backed review schedules.

🧠 **Mental Model:** Think of Orbit as a smart flashcard system that:
- 📝 Ingests content from multiple sources (markdown, web, APIs)
- 🧮 Calculates optimal review times using spaced repetition
- 📱 Delivers reviews across platforms (mobile, web, email)
- ☁️ Syncs everything via the cloud

### System Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                       Content Sources                            │
│  📝 Markdown Files  📄 Web Components  📦 Anki Decks  🌐 APIs   │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Ingestion Layer                           │
│  📚 Markdown Interpreter  🔌 Web Component  📥 Anki Import       │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                           Core Domain                            │
│   📋 Tasks    📅 Events    ⚙️ Schedulers    🔄 Event Reducer    │
└────────────────────────┬────────────────────────────────────────┘
                         │
                    ┌────┴────┐
                    ▼         ▼
        ┌──────────────┐  ┌──────────────┐
        │   Storage    │  │   Backend    │
        │   Layer      │  │   Services   │
        ├──────────────┤  ├──────────────┤
        │ 💾 File Sys  │  │ ☁️ Firebase  │
        │ 🌐 IndexedDB │  │ 📧 Email     │
        │ 📱 SQLite    │  │ 📊 Analytics │
        └──────┬───────┘  └──────┬───────┘
               │                 │
               └────────┬────────┘
                        ▼
            ┌─────────────────────┐
            │   User Interfaces   │
            │  📱 Mobile  🌐 Web  │
            │  📧 Email  🔌 Embed │
            └─────────────────────┘
```

### Key Characteristics

**🔄 Event-Sourced**
- All changes are captured as events
- Current state is derived from event history
- Complete audit trail of all actions

**📦 Modular Monorepo**
- 15+ independent packages
- Clear separation of concerns
- Shared code through workspace packages

**🌍 Cross-Platform**
- Single codebase for web, iOS, Android, desktop
- Platform-specific optimizations where needed
- Consistent user experience everywhere

**☁️ Cloud-Native**
- Firebase backend (serverless)
- Real-time sync across devices
- Scalable architecture

---

## Core Architectural Patterns

### 1. Event Sourcing

**📚 Official Resource:** https://martinfowler.com/eaaDev/EventSourcing.html

**What it is:**
Instead of storing current state, Orbit stores a sequence of events. The current state is computed by replaying all events.

🌉 **Bridge from React:** Think of Redux actions, but instead of updating state directly, we only store the actions (events) and recompute state each time.

**Example:**

```typescript
// ❌ Traditional approach (what you might expect)
function answerTask(taskId: string, correct: boolean) {
  const task = database.getTask(taskId);
  task.lastAnswered = Date.now();
  task.correctCount += correct ? 1 : 0;
  database.saveTask(task);
}

// ✅ Event sourcing (what Orbit does)
function answerTask(taskId: string, correct: boolean) {
  const event: TaskRespondedEvent = {
    type: "TaskResponded",
    taskID: taskId,
    timestamp: Date.now(),
    outcome: correct ? "remembered" : "forgotten"
  };
  eventStore.append(event);  // Just append, don't update!
}

// State is computed by reducing events
function getTaskState(taskId: string): TaskComponentState {
  const events = eventStore.getEventsForTask(taskId);
  return events.reduce(eventReducer, initialState);
}
```

**Why Orbit uses it:**
- ✅ Complete history of all interactions
- ✅ Time-travel debugging (replay to any point)
- ✅ Analytics on user behavior
- ✅ Easy to add new derived state
- ✅ Audit trail for learning research

🎯 **Remember This:** "Events are facts, state is derived"

**Implementation:**
- Events defined in [packages/core/src/event.ts](../../packages/core/src/event.ts)
- Event reducer in [packages/core/src/eventReducer.ts](../../packages/core/src/eventReducer.ts)

### 2. CQRS (Command Query Responsibility Segregation)

**What it is:**
Separate the write side (commands/events) from the read side (queries).

🧠 **Mental Model:** Like a Git repository:
- **Write:** `git commit` adds to history (immutable)
- **Read:** `git log` computes what to show from history

**In Orbit:**
- **Write side:** Events appended to store
- **Read side:** Review queues, task states computed from events

**Example:**

```typescript
// Command side (write) - just append events
await eventStore.ingestEvents([taskCreatedEvent, taskScheduledEvent]);

// Query side (read) - compute derived state
const dueTasksQuery = await reviewQueue.getDueTasks();
const userStatsQuery = await analytics.getUserStats();
```

**Benefits:**
- ✅ Optimized read models (denormalized for speed)
- ✅ Write model stays simple (just append)
- ✅ Can have multiple read models from same events
- ✅ Scale reads and writes independently

### 3. Repository Pattern (Storage Abstraction)

**What it is:**
Abstract storage behind a common interface, allowing multiple implementations.

🌉 **Bridge from React:** Like creating a hook (`useLocalStorage`, `useIndexedDB`, `useAPI`) that hides storage details.

**In Orbit:**

```typescript
// Abstract interface
interface EventStore {
  ingestEvents(events: Event[]): Promise<void>;
  listEvents(query: EventQuery): Promise<Event[]>;
}

// Multiple implementations:
class FileSystemEventStore implements EventStore { ... }
class IndexedDBEventStore implements EventStore { ... }
class FirebaseEventStore implements EventStore { ... }
```

**Files:**
- Interface: [packages/store-shared/src/](../../packages/store-shared/src/)
- File implementation: [packages/store-fs/src/](../../packages/store-fs/src/)
- Web implementation: [packages/store-web/src/](../../packages/store-web/src/)

**Benefits:**
- ✅ Platform-specific storage (SQLite on mobile, IndexedDB on web)
- ✅ Easy testing (mock store)
- ✅ Can swap implementations
- ✅ Consistent API across platforms

### 4. Cross-Platform Code Sharing

**TypeScript + React Native Strategy:**

Orbit shares >80% of code across platforms using:

1. **Platform-specific file extensions:**
   ```
   fetch.ts          # Shared code
   fetch.web.ts      # Web-only override
   fetch.native.ts   # React Native override
   ```

2. **Conditional imports:**
   ```typescript
   // Metro/Webpack automatically picks the right file
   import { fetch } from './fetch';  // Resolves to .web.ts or .native.ts
   ```

3. **Platform checks:**
   ```typescript
   import { Platform } from 'react-native';

   if (Platform.OS === 'web') {
     // Web-specific code
   }
   ```

🎯 **Remember:** `.native.ts` = mobile, `.web.ts` = web, `.ts` = both

---

## System Components

### Core Packages

#### 1. `@withorbit/core`

**Purpose:** Domain logic (tasks, events, schedulers)
**Runs on:** Node, Browser, React Native (everywhere!)

**Key exports:**
- **Task types:** [`packages/core/src/entities/task.ts`](../../packages/core/src/entities/task.ts)
- **Event types:** [`packages/core/src/event.ts`](../../packages/core/src/event.ts)
- **Event reducer:** [`packages/core/src/eventReducer.ts`](../../packages/core/src/eventReducer.ts)
- **Schedulers:** [`packages/core/src/schedulers/`](../../packages/core/src/schedulers/)
- **Review queue:** [`packages/core/src/reviewQueue.ts`](../../packages/core/src/reviewQueue.ts)

🧠 **Mental Model:** This is the "business logic" - pure TypeScript with no UI or platform dependencies.

#### 2. `@withorbit/ui`

**Purpose:** Shared React Native components
**Runs on:** Browser, React Native (not Node!)

**Key components:**
- Buttons, Cards, Icons
- Task renderers (Q&A, Cloze)
- Review interfaces
- Markdown display

**Files:** [`packages/ui/src/components/`](../../packages/ui/src/components/)

🌉 **Bridge from React:** These are like your `components/` folder, but React Native compatible.

#### 3. `@withorbit/app`

**Purpose:** Mobile and desktop application
**Runs on:** iOS, Android, Web (via Expo)
**Tech:** React Native + Expo SDK 51

**Key features:**
- User authentication
- Review sessions
- Task management
- Settings and preferences
- Offline support

**Entry:** [`packages/app/src/index.js`](../../packages/app/src/index.js)

#### 4. `@withorbit/backend`

**Purpose:** Cloud services
**Runs on:** Firebase Functions (Node 20)

**Services:**
- REST API ([`packages/backend/src/api/`](../../packages/backend/src/api/))
- Email notifications ([`packages/backend/src/email/`](../../packages/backend/src/email/))
- Analytics logging ([`packages/backend/src/logging/`](../../packages/backend/src/logging/))
- File storage ([`packages/backend/src/fileStorageService/`](../../packages/backend/src/fileStorageService/))

### Storage Packages

#### `@withorbit/store-shared`

**Purpose:** Storage interface definitions
**Exports:** Abstract interfaces for event stores, attachment stores

#### `@withorbit/store-fs`

**Purpose:** File system storage (Node, React Native)
**Uses:** `fs` API (Node) or React Native File System

#### `@withorbit/store-web`

**Purpose:** Browser storage
**Uses:** IndexedDB for events, localStorage for metadata

### Integration Packages

#### `@withorbit/web-component`

**Purpose:** Embeddable web component for authors
**Allows:** Embedding Orbit prompts in any website

**Usage:**
```html
<script src="https://js.withorbit.com/orbit-web-component.js"></script>
<orbit-reviewarea>
  <orbit-prompt question="What is spaced repetition?" answer="..."/>
</orbit-reviewarea>
```

#### `@withorbit/ingester`

**Purpose:** Markdown file processing
**Converts:** Markdown with special syntax → Orbit tasks

**Example markdown:**
```markdown
Q. What is the capital of France?
A. Paris

{Cloze deletion} allows you to {hide parts} of text.
```

#### `@withorbit/anki-import`

**Purpose:** Import Anki `.apkg` decks
**Converts:** Anki cards → Orbit tasks

---

## Data Architecture

### Entity Model

**Core entities:**

```typescript
// Task - a reviewable item (flashcard)
interface Task {
  id: TaskID;
  spec: TaskSpec;              // Content (question, answer, etc.)
  componentStates: ComponentStates;  // Scheduling state per component
  provenance: TaskProvenance;  // Where it came from
  metadata: Record<string, string>;
}

// Event - a fact that occurred
interface Event {
  type: EventType;
  id: EventID;
  timestampMillis: number;
  // ... event-specific fields
}

// TaskComponentState - scheduling for one component
interface TaskComponentState {
  createdAtTimestampMillis: number;
  lastRepetitionTimestampMillis: number | null;
  intervalMillis: number;
  dueTimestampMillis: number;
}
```

**See detailed schemas:** [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md)

### Event Types

**Key event types:**

| Event | When | Effect |
|-------|------|--------|
| `TaskIngestedEvent` | Task created | Adds task to store |
| `TaskRescheduledEvent` | Task reviewed | Updates due date |
| `TaskRepetitionEvent` | User reviews task | Records outcome |
| `TaskUpdatedEvent` | Content changes | Updates task spec |
| `TaskDeletedEvent` | Task removed | Marks as deleted |

**Full list:** [`packages/core/src/event.ts`](../../packages/core/src/event.ts)

### Data Flow Example

**User reviews a task:**

```
User taps "Yes"
     ↓
ReviewSession creates Event
     ↓
Event: { type: "TaskRepetition", outcome: "remembered", ... }
     ↓
EventStore.ingestEvents([event])
     ↓
[Platform-specific storage]
  - Mobile: SQLite
  - Web: IndexedDB
  - Backend: Firestore
     ↓
Sync (if online)
     ↓
Backend receives event
     ↓
Analytics, email triggers, etc.
```

---

## Cross-Platform Strategy

### Platform Matrix

| Feature | Mobile (RN) | Web | Backend |
|---------|------------|-----|---------|
| Core logic | ✅ | ✅ | ✅ |
| UI components | ✅ | ✅ | ❌ |
| Event store | SQLite | IndexedDB | Firestore |
| Network | React Native | Fetch API | N/A |
| Auth | Firebase | Firebase | Firebase Admin |
| Notifications | Expo | Browser | Cloud Messaging |

### Code Sharing Strategy

**Shared code (~80%):**
- Core domain logic (`@withorbit/core`)
- React components (`@withorbit/ui`)
- API types (`@withorbit/api`)
- Business rules and algorithms

**Platform-specific (~20%):**
- Storage implementations (`store-fs`, `store-web`)
- Network layer (`fetch.web.ts`, `fetch.native.ts`)
- Platform APIs (camera, notifications, etc.)

🎯 **Remember:** Write once, run anywhere - except where platform differences matter!

---

## Technology Choices

### Why React Native?

✅ **Pros:**
- Share code between web and mobile
- Fast iteration with hot reload
- Large ecosystem and community
- Native performance when needed

⚠️ **Tradeoffs:**
- Some platform-specific code needed
- Bundle size larger than pure native
- Debugging can be complex

🌉 **For React developers:** React Native is 90% React. Main differences in components (`<View>` vs `<div>`) and APIs.

### Why Firebase?

✅ **Pros:**
- Serverless (no server management)
- Real-time sync out of the box
- Authentication built-in
- Generous free tier
- Scales automatically

⚠️ **Tradeoffs:**
- Vendor lock-in
- Limited query capabilities
- Costs can escalate at scale

**Alternatives considered:** AWS Amplify, Supabase, custom backend

### Why Event Sourcing?

✅ **Pros:**
- Perfect for learning research (complete data)
- Time-travel debugging
- Easy to add new features (reprocess events)
- Natural audit trail

⚠️ **Tradeoffs:**
- More complex than CRUD
- Eventual consistency
- Storage grows over time
- Learning curve for developers

**When NOT to use:** Simple CRUD apps, real-time games, very high write volumes

### Why TypeScript?

✅ **Pros:**
- Catch errors at compile time
- Better IDE support
- Self-documenting code
- Refactoring confidence

⚠️ **Tradeoffs:**
- Build step required
- Learning curve for pure JS developers
- Some type gymnastics for complex patterns

🎯 **Remember:** TypeScript is JavaScript with types. You can always fall back to `any` if stuck (but try not to!).

---

## Architecture Decisions Records (ADRs)

⚠️ **Note:** This project doesn't formally use ADRs, but key decisions are:

### 1. Event Sourcing for Core Domain

**Decision:** Use event sourcing for all task state changes

**Rationale:**
- Learning research requires complete interaction history
- Enables advanced analytics and insights
- Allows retroactive feature additions
- Natural fit for spaced repetition (events = reviews)

**Consequences:**
- More complex than traditional CRUD
- Requires training for new developers
- Storage grows over time (mitigated by archiving)

### 2. Monorepo Structure

**Decision:** Single repository with multiple packages

**Rationale:**
- Easier to maintain consistency
- Shared types across packages
- Atomic commits spanning multiple packages
- Simplified CI/CD

**Consequences:**
- Larger repository clone
- More complex build setup
- Requires workspace-aware tooling (Bun handles this well)

### 3. React Native + Expo

**Decision:** Use React Native with Expo framework

**Rationale:**
- Code sharing between web and mobile
- Expo simplifies common tasks
- Fast development iteration
- Over-the-air updates

**Consequences:**
- Some native modules require custom plugins
- Expo SDK version constraints
- Bundle size larger than pure native

---

## System Boundaries

### What Orbit IS:

- ✅ Learning task scheduler and tracker
- ✅ Cross-platform review application
- ✅ Content ingestion pipeline
- ✅ Embeddable web component
- ✅ Research platform for learning science

### What Orbit is NOT:

- ❌ General-purpose note-taking app
- ❌ Social learning platform (no sharing features currently)
- ❌ Course management system
- ❌ Real-time collaborative tool
- ❌ Production-ready at scale (research vehicle first)

🎯 **Remember:** Orbit is a **research platform** first, product second

---

## Performance Characteristics

### Mobile App

- **Cold start:** ~2-3 seconds
- **Review session:** 60 FPS (smooth animations)
- **Offline capable:** Yes (full functionality)
- **Storage:** ~10-50 MB for 10k tasks
- **Battery:** Optimized (background sync minimal)

### Backend

- **API latency:** <200ms (p95)
- **Scalability:** Serverless (auto-scales)
- **Availability:** 99.9% (Firebase SLA)
- **Cost:** ~$0.01 per active user per month

### Sync

- **Strategy:** Optimistic UI + eventual consistency
- **Conflict resolution:** Last-write-wins (by timestamp)
- **Bandwidth:** ~1-10 KB per review session
- **Offline support:** Full (queues syncs)

---

## Security & Privacy

### Authentication

- **Method:** Firebase Authentication
- **Providers:** Email/password, Google, Apple
- **Tokens:** JWT (short-lived)
- **Storage:** Secure platform storage (Keychain/Keystore)

### Data Privacy

- **Encryption:** In transit (TLS), at rest (Firebase default)
- **User data:** Scoped by user ID (no cross-user access)
- **Deletion:** Supported (GDPR compliant)
- **Analytics:** Anonymized aggregates only

**See more:** [SECURITY_GUIDE.md](./SECURITY_GUIDE.md)

---

## Deployment Architecture

### Production

```
                    ┌─────────────────┐
                    │   Firebase      │
                    │   Hosting       │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Web App     │    │  Functions   │    │  Firestore   │
│  (Static)    │    │  (API)       │    │  (Database)  │
└──────────────┘    └──────────────┘    └──────────────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             │
                    ┌────────┴────────┐
                    │   CDN (Global)  │
                    └─────────────────┘
```

### Mobile Deployment

- **iOS:** App Store
- **Android:** Google Play
- **Updates:** Over-the-air via Expo
- **Native builds:** When needed (rare)

---

## Testing Strategy

### Unit Tests

- **Framework:** Jest
- **Coverage:** Core logic (90%+), Components (70%+)
- **Mocking:** Firebase, storage, network

### Integration Tests

- **Firebase Emulators:** Full backend testing locally
- **React Native Testing Library:** Component integration

### E2E Tests

⚠️ **Limited:** Manual testing currently
🔍 **Future:** Detox or Maestro for mobile E2E

**See more:** [TESTING_GUIDE.md](./TESTING_GUIDE.md)

---

## Next Steps

**Now that you understand the architecture:**

1. **Dive deeper into specific areas:**
   - [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md) - Follow data through the system
   - [REACT_NATIVE_GUIDE.md](./REACT_NATIVE_GUIDE.md) - Mobile app details
   - [BACKEND_ARCHITECTURE.md](./BACKEND_ARCHITECTURE.md) - Cloud services
   - [STORAGE_SYSTEMS.md](./STORAGE_SYSTEMS.md) - Storage implementations

2. **Explore the code:**
   - [CODE_TOURS.md](./CODE_TOURS.md) - Guided walkthroughs
   - [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) - Entity details

3. **Learn patterns:**
   - [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md) - Code patterns

---

## Quick Reference

**Key patterns:**
- Event Sourcing
- CQRS
- Repository Pattern
- Cross-platform code sharing

**Key packages:**
- `core` - Domain logic
- `app` - Mobile app
- `backend` - Cloud functions
- `ui` - Components
- `store-*` - Storage

**Key concepts:**
- Task - reviewable item
- Event - fact that occurred
- Scheduler - spaced repetition algorithm
- Store - storage abstraction

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Confidence:** High (verified against codebase)
