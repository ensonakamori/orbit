# Orbit Database Schema and Data Models

**⏱️ Time:** 20-30 minutes
**🎯 Goal:** Understand Orbit's core data structures
**📅 Updated:** November 19, 2025

---

## Introduction

In traditional databases, you design tables and relationships. In Orbit's event-sourced architecture, you design **events** and **entities**. This guide covers every data structure you'll encounter.

---

## Core Entities

### Task - The Reviewable Item

**File:** [`packages/core/src/entities/task.ts`](../../packages/core/src/entities/task.ts)

```typescript
interface Task<TC extends TaskContent = TaskContent> {
  // Unique identifier (branded type for safety)
  id: TaskID;

  // Content (question, answer, etc.)
  spec: TaskSpec<TC>;

  // Scheduling state for each component
  componentStates: TaskComponentStates<TC>;

  // Where did this task come from?
  provenance: TaskProvenance | null;

  // Soft delete flag
  isDeleted: boolean;

  // Arbitrary metadata (tags, difficulty, etc.)
  metadata: { [key: string]: string };
}
```

**Mental model:** A Task is like a flashcard + scheduling info + metadata.

**Example:**
```typescript
const task: Task = {
  id: "abc123xyz" as TaskID,
  spec: {
    type: "qa",
    content: {
      body: {
        text: "What is the capital of France?",
        attachments: [],
      },
      answer: {
        text: "Paris",
        attachments: [],
      },
    },
  },
  componentStates: {
    main: {
      createdAtTimestampMillis: 1700000000000,
      lastRepetitionTimestampMillis: 1700086400000,
      intervalMillis: 86400000, // 1 day
      dueTimestampMillis: 1700172800000,
    },
  },
  provenance: {
    url: "https://example.com/article",
    title: "Geography Basics",
  },
  isDeleted: false,
  metadata: {
    tags: "geography,europe",
    difficulty: "easy",
  },
};
```

---

### TaskSpec - Content Definition

```typescript
type TaskSpec<TC extends TaskContent = TaskContent> = {
  type: TC["type"];
  content: TC;
};

// Two main types:

// 1. Q&A Prompt
interface QATaskContent {
  type: "qa";
  body: TaskContentField; // The question
  answer: TaskContentField; // The answer
}

// 2. Cloze Deletion
interface ClozeTaskContent {
  type: "cloze";
  body: TaskContentField; // Text with {deletions}
}
```

**Q&A Example:**
```typescript
const qaSpec: TaskSpec = {
  type: "qa",
  content: {
    body: {
      text: "What is spaced repetition?",
      attachments: [],
    },
    answer: {
      text: "A learning technique using increasing intervals",
      attachments: [],
    },
  },
};
```

**Cloze Example:**
```typescript
const clozeSpec: TaskSpec = {
  type: "cloze",
  content: {
    body: {
      text: "The capital of {France} is {Paris}",
      attachments: [],
    },
  },
};

// Creates TWO review components:
// 1. "The capital of {...} is Paris"
// 2. "The capital of France is {...}"
```

---

### TaskComponentState - Scheduling Info

```typescript
interface TaskComponentState {
  // When was this component created?
  createdAtTimestampMillis: number;

  // When was it last reviewed?
  lastRepetitionTimestampMillis: number | null;

  // Current interval (time between reviews)
  intervalMillis: number;

  // When is it next due?
  dueTimestampMillis: number;
}
```

**Why separate components?**

A cloze task with multiple deletions has **multiple components**, each scheduled independently:

```typescript
// Task: "The {capital} of France is {Paris}"
componentStates: {
  "cloze-0": {  // First deletion: {capital}
    intervalMillis: 86400000,  // 1 day
    dueTimestampMillis: tomorrow,
  },
  "cloze-1": {  // Second deletion: {Paris}
    intervalMillis: 172800000,  // 2 days (remembered more recently)
    dueTimestampMillis: dayAfterTomorrow,
  },
}
```

---

### Event - Immutable Facts

**File:** [`packages/core/src/event.ts`](../../packages/core/src/event.ts)

```typescript
// Base interface all events extend
interface EventBase<T extends EventType> {
  type: T;
  id: EventID;
  timestampMillis: number;
}

// Union of all possible events
type Event =
  | TaskIngestedEvent
  | TaskRepetitionEvent
  | TaskRescheduledEvent
  | TaskUpdatedEvent
  | TaskDeletedEvent;
```

**Key events:**

#### TaskIngestedEvent

```typescript
interface TaskIngestedEvent extends EventBase<EventType.TaskIngested> {
  taskID: TaskID;
  task: Task; // Full task data
}
```

**When:** New task created (from markdown, manual input, etc.)

#### TaskRepetitionEvent

```typescript
interface TaskRepetitionEvent extends EventBase<EventType.TaskRepetition> {
  taskID: TaskID;
  componentID: TaskComponentID;
  outcome: ReviewOutcome; // "remembered" | "forgotten"
}
```

**When:** User reviews a task

**Most common event!** This is created every time a user answers a flashcard.

#### TaskRescheduledEvent

```typescript
interface TaskRescheduledEvent extends EventBase<EventType.TaskRescheduled> {
  taskID: TaskID;
  componentID: TaskComponentID;
  newDueTimestampMillis: number;
}
```

**When:** Manually change when a task is due (rare)

#### TaskUpdatedEvent

```typescript
interface TaskUpdatedEvent extends EventBase<EventType.TaskUpdated> {
  taskID: TaskID;
  spec: TaskSpec; // New content
}
```

**When:** Edit question/answer

#### TaskDeletedEvent

```typescript
interface TaskDeletedEvent extends EventBase<EventType.TaskDeleted> {
  taskID: TaskID;
  deletionTimestampMillis: number;
}
```

**When:** User deletes a task (soft delete - task marked isDeleted=true)

---

## Branded Types (Type Safety)

Orbit uses **branded types** to prevent mixing up IDs:

```typescript
// NOT just strings!
export type TaskID = string & { __taskIDOpaqueType: never };
export type EventID = string & { __eventIDOpaqueType: never };
export type AttachmentID = string & { __attachmentIDOpaqueType: never };

// This prevents:
const taskID: TaskID = generateTaskID();
const eventID: EventID = generateEventID();

function getTask(id: TaskID) { ... }
getTask(eventID); // ❌ Compile error! TypeScript catches it
getTask(taskID);  // ✅ Works
```

**Runtime:** Still just strings
**Compile-time:** Type-safe, prevents entire classes of bugs

---

## Storage Schema

### IndexedDB (Web)

```typescript
// Database: "OrbitStore"
// Object Stores:

// 1. "events" - All events
{
  keyPath: "id",
  indexes: [
    { name: "taskID", keyPath: "taskID" },
    { name: "timestamp", keyPath: "timestampMillis" },
    { name: "type", keyPath: "type" },
  ]
}

// 2. "metadata" - User settings, sync state
{
  keyPath: "key",
}

// 3. "attachments" - File attachments
{
  keyPath: "id",
}
```

**Query examples:**
```typescript
// Get all events for a task
const events = await db
  .transaction("events")
  .objectStore("events")
  .index("taskID")
  .getAll(taskID);

// Get events by type
const repetitions = await db
  .transaction("events")
  .objectStore("events")
  .index("type")
  .getAll("TaskRepetition");
```

### SQLite (Mobile)

```sql
-- events table
CREATE TABLE events (
  id TEXT PRIMARY KEY,
  type TEXT NOT NULL,
  timestampMillis INTEGER NOT NULL,
  taskID TEXT,
  data TEXT NOT NULL -- JSON blob
);

CREATE INDEX idx_events_taskID ON events(taskID);
CREATE INDEX idx_events_type ON events(type);
CREATE INDEX idx_events_timestamp ON events(timestampMillis);

-- metadata table
CREATE TABLE metadata (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

-- attachments table
CREATE TABLE attachments (
  id TEXT PRIMARY KEY,
  data BLOB NOT NULL
);
```

### Firestore (Backend)

```
users/{userID}/
  ├── events/{eventID}
  │   ├── id: string
  │   ├── type: string
  │   ├── timestampMillis: number
  │   ├── taskID: string
  │   └── ...event-specific fields
  │
  ├── metadata/
  │   └── {key}: value
  │
  └── attachments/{attachmentID}
      ├── id: string
      └── data: bytes
```

**Security rules:**
```javascript
// Users can only access their own data
match /users/{userID} {
  allow read, write: if request.auth.uid == userID;
}
```

---

## Computed Structures

### Review Queue

**Not stored - computed from events!**

```typescript
interface ReviewQueue {
  dueTasks: Task[];
  overdueCount: number;
  upcomingCount: number;
}

function computeReviewQueue(events: Event[]): ReviewQueue {
  // 1. Compute current state of all tasks
  const tasks = computeTasksFromEvents(events);

  // 2. Filter to due tasks
  const now = Date.now();
  const dueTasks = tasks.filter(task => {
    return Object.values(task.componentStates).some(
      state => state.dueTimestampMillis <= now
    );
  });

  // 3. Sort by due date (oldest first)
  dueTasks.sort((a, b) => {
    const aDue = Math.min(...Object.values(a.componentStates)
      .map(s => s.dueTimestampMillis));
    const bDue = Math.min(...Object.values(b.componentStates)
      .map(s => s.dueTimestampMillis));
    return aDue - bDue;
  });

  return { dueTasks, overdueCount: ..., upcomingCount: ... };
}
```

### User Stats

**Also computed from events:**

```typescript
interface UserStats {
  totalReviews: number;
  successRate: number;
  streak: number; // Days in a row
  tasksLearned: number;
}

function computeStats(events: Event[]): UserStats {
  const reviews = events.filter(e => e.type === "TaskRepetition");

  return {
    totalReviews: reviews.length,
    successRate: reviews.filter(e => e.outcome === "remembered").length / reviews.length,
    streak: calculateStreak(reviews),
    tasksLearned: new Set(reviews.map(e => e.taskID)).size,
  };
}
```

---

## Provenance - Where Tasks Come From

```typescript
interface TaskProvenance {
  // Source URL (if from web)
  url?: string;

  // Title of source
  title?: string;

  // Source type
  sourceType?: "markdown" | "web-component" | "api" | "manual";

  // Original file path (if from markdown)
  filePath?: string;

  // Timestamp when ingested
  ingestTimestampMillis: number;

  // Any other metadata
  metadata?: Record<string, string>;
}
```

**Example:**
```typescript
const provenance: TaskProvenance = {
  url: "https://quantum.country/qc",
  title: "Quantum Country - Part 1",
  sourceType: "web-component",
  ingestTimestampMillis: Date.now(),
};
```

**Use cases:**
- Show where task came from
- Group tasks by source
- Re-sync from source
- Attribution/credits

---

## Attachments

```typescript
interface AttachmentReference {
  id: AttachmentID;
  mimeType: string; // "image/png", "audio/mp3", etc.
  url?: string; // If hosted externally
}

interface TaskContentField {
  text: string;
  attachments: AttachmentReference[];
}
```

**Example with image:**
```typescript
const spec: TaskSpec = {
  type: "qa",
  content: {
    body: {
      text: "What molecule is shown here?",
      attachments: [{
        id: "img123" as AttachmentID,
        mimeType: "image/png",
        url: "https://storage.example.com/caffeine.png",
      }],
    },
    answer: {
      text: "Caffeine",
      attachments: [],
    },
  },
};
```

---

## Type Relationships

```
Task
  ├── TaskSpec
  │   └── TaskContent (QA or Cloze)
  │       └── TaskContentField
  │           └── AttachmentReference
  ├── TaskComponentStates
  │   └── TaskComponentState (one per component)
  ├── TaskProvenance
  └── metadata (key-value)

Event (union type)
  ├── TaskIngestedEvent
  ├── TaskRepetitionEvent
  ├── TaskRescheduledEvent
  ├── TaskUpdatedEvent
  └── TaskDeletedEvent
```

---

## Key Takeaways

**1. Events are source of truth**
- All changes are events
- Current state = reduce(events)
- Events never deleted, only appended

**2. Tasks are derived**
- Computed from events
- Not stored directly in primary storage
- Can be reconstructed at any time

**3. Components enable flexible scheduling**
- Cloze tasks have multiple components
- Each component scheduled independently
- More granular than whole-task scheduling

**4. Type safety everywhere**
- Branded types prevent ID mix-ups
- Discriminated unions for events
- TypeScript catches errors at compile time

**5. Platform-agnostic**
- Same data model
- Different storage implementations
- Consistent behavior everywhere

---

## Schema Evolution

**Adding new event types:**

```typescript
// 1. Define new event
interface TaskTaggedEvent extends EventBase<EventType.TaskTagged> {
  taskID: TaskID;
  tag: string;
}

// 2. Add to enum
enum EventType {
  // ... existing
  TaskTagged = "taskTagged",
}

// 3. Add to union
type Event = ... | TaskTaggedEvent;

// 4. Handle in reducer
case EventType.TaskTagged:
  return { ...state, tags: [...state.tags, event.tag] };
```

**No database migrations needed!** Just start writing new events. Old events still work.

---

## Next Steps

- **See it in action:** [CODE_TOURS.md](./CODE_TOURS.md)
- **Understand the flow:** [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md)
- **Storage details:** [STORAGE_SYSTEMS.md](./STORAGE_SYSTEMS.md)

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
