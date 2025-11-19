# Data Flow in Orbit - Following the Journey

**⏱️ Time:** 30 minutes
**🎯 Goal:** Understand how data moves through the entire system
**📅 Updated:** November 19, 2025

---

## Introduction

Ever wondered what happens when you tap "I remember" on a flashcard? Let's follow the data on its complete journey through Orbit's architecture.

🧠 **Mental Model:** Think of data flow like water flowing through pipes - it starts at the source (user input), flows through various processors (business logic), and ends at the destination (storage/UI).

---

## The Complete Flow: User Reviews a Task

### Visual Overview

```
USER TAPS BUTTON
     ↓
UI Component (React Native)
     ↓
Event Created (TypeScript object)
     ↓
Scheduler Calculates (Pure function)
     ↓
Event Reducer Computes State (Pure function)
     ↓
Event Store Saves (Async operation)
     ↓
Storage Layer (Platform-specific)
     ├→ IndexedDB (Web)
     ├→ SQLite (Mobile)
     └→ Firestore (Cloud)
     ↓
Sync to Backend (If online)
     ↓
UI Updates (React state)
     ↓
USER SEES NEXT TASK
```

---

## Step-by-Step Breakdown

### Step 1: User Interaction (UI Layer)

**File:** [`packages/app/src/reviewSession/ReviewArea.tsx`](../../packages/app/src/reviewSession/ReviewArea.tsx)

```typescript
// User taps "I remember" button
<Pressable onPress={() => handleReviewOutcome("remembered")}>
  <Text>I Remember</Text>
</Pressable>
```

**What happens:**
- Touch event captured by React Native
- `onPress` handler called
- Passes outcome ("remembered" or "forgotten") up

### Step 2: Review Session Manager (Business Logic)

**File:** [`packages/app/src/reviewSessionManager.ts`](../../packages/app/src/reviewSessionManager.ts)

```typescript
function handleReviewOutcome(outcome: ReviewOutcome) {
  // Get current task
  const task = getCurrentTask();

  // Create event (fact of what happened)
  const event: TaskRepetitionEvent = {
    type: "TaskRepetition",
    id: generateEventID(),
    timestampMillis: Date.now(),
    taskID: task.id,
    componentID: "main",
    outcome: outcome, // "remembered" or "forgotten"
  };

  // Pass to store
  await eventStore.ingestEvents([event]);
}
```

**Key insight:** We don't modify the task directly. We create an **immutable event** describing what happened.

### Step 3: Scheduler Calculation (Domain Logic)

**File:** [`packages/core/src/schedulers/spacedRepetitionScheduler.ts`](../../packages/core/src/schedulers/spacedRepetitionScheduler.ts)

```typescript
class SpacedRepetitionScheduler {
  calculateNextInterval(
    currentInterval: number,
    outcome: ReviewOutcome
  ): number {
    if (outcome === "forgotten") {
      return 600000; // Reset to 10 minutes
    }

    // Double the interval on success
    return Math.min(
      currentInterval * 2,
      MAX_INTERVAL // Cap at ~1 year
    );
  }
}
```

**Key insight:** Pure function - same inputs always produce same output. No side effects.

### Step 4: Event Reducer (State Computation)

**File:** [`packages/core/src/eventReducer.ts`](../../packages/core/src/eventReducer.ts)

```typescript
function eventReducer(
  state: TaskComponentState,
  event: Event
): TaskComponentState {
  switch (event.type) {
    case "TaskRepetition":
      const newInterval = scheduler.calculateNextInterval(
        state.intervalMillis,
        event.outcome
      );

      return {
        ...state,
        lastRepetitionTimestampMillis: event.timestampMillis,
        intervalMillis: newInterval,
        dueTimestampMillis: event.timestampMillis + newInterval,
      };

    // ... other event types
  }
}
```

**Key insight:** Event + Old State → New State. Pure function, deterministic.

### Step 5: Event Store (Storage Abstraction)

**Interface:** [`packages/store-shared/src/eventStore.ts`](../../packages/store-shared/src/eventStore.ts)

```typescript
interface EventStore {
  ingestEvents(events: Event[]): Promise<void>;
  listEvents(query: EventQuery): Promise<Event[]>;
}
```

**Implementation routes to platform-specific storage:**

```typescript
// Web: IndexedDB
class IndexedDBEventStore implements EventStore {
  async ingestEvents(events: Event[]) {
    const db = await this.getDB();
    const tx = db.transaction("events", "readwrite");
    for (const event of events) {
      await tx.store.add(event);
    }
    await tx.done;
  }
}

// Mobile: SQLite
class FileSystemEventStore implements EventStore {
  async ingestEvents(events: Event[]) {
    const file = await this.getEventsFile();
    const existing = await file.readAsJSON();
    await file.write(JSON.stringify([...existing, ...events]));
  }
}
```

### Step 6: Sync to Backend (Network Layer)

**File:** [`packages/sync/src/syncManager.ts`](../../packages/sync/src/)

```typescript
class SyncManager {
  async sync() {
    // Get unsynced events
    const events = await localStore.listEvents({ synced: false });

    if (events.length === 0) return;

    // Upload to backend
    await apiClient.uploadEvents(events);

    // Mark as synced
    await localStore.markEventsSynced(events.map(e => e.id));
  }
}
```

**What happens:**
1. Collect unsynced events from local storage
2. POST to Firebase Cloud Function
3. Backend saves to Firestore
4. Mark events as synced locally
5. Other devices can now pull changes

### Step 7: Backend Processing (Cloud)

**File:** [`packages/backend/src/firebaseFunctions/sync.ts`](../../packages/backend/src/firebaseFunctions/)

```typescript
export const syncEvents = functions.https.onRequest(async (req, res) => {
  // Verify authentication
  const user = await verifyAuth(req);

  // Get events from request
  const events: Event[] = req.body.events;

  // Store in Firestore
  const batch = db.batch();
  events.forEach(event => {
    const ref = db.collection("events").doc(event.id);
    batch.set(ref, {
      ...event,
      userID: user.uid,
      syncedAt: admin.firestore.FieldValue.serverTimestamp(),
    });
  });

  await batch.commit();

  // Trigger analytics (async, non-blocking)
  await logAnalytics(events);

  res.json({ success: true, eventCount: events.length });
});
```

### Step 8: UI Update (React State)

**Back to UI:**

```typescript
// After event ingestion, UI re-renders
function ReviewArea() {
  const [currentTask, setCurrentTask] = useState<Task | null>(null);

  useEffect(() => {
    // Load next due task
    const loadNext = async () => {
      const queue = await reviewQueue.getDueTasks();
      setCurrentTask(queue[0] || null);
    };

    loadNext();
  }, [/* re-run after review */]);

  if (!currentTask) {
    return <Text>All done! 🎉</Text>;
  }

  return (
    <View>
      <Text>{currentTask.spec.question}</Text>
      <Button onPress={() => handleReview("remembered")}>
        I Remember
      </Button>
    </View>
  );
}
```

**Complete!** User sees the next task.

---

## Data Flow Patterns

### Pattern 1: Unidirectional Data Flow

```
User Action → Event → State → UI
     ↑                          ↓
     └──────────────────────────┘
```

**Like Redux, but with events instead of actions.**

🌉 **Bridge from React:** If you know Redux, you already understand this! Events are actions, the reducer computes state, UI subscribes to state.

### Pattern 2: Event Sourcing

```
Traditional:
  State → Update → New State (history lost)

Event Sourcing:
  Events → Reduce → Current State (history preserved)
```

**Every state change is an event. Current state is computed by reducing all events.**

### Pattern 3: CQRS (Command Query Responsibility Segregation)

```
Write Side (Commands):          Read Side (Queries):
  Create event                    Get due tasks
  Append to store                 Compute from events
  (Simple, append-only)           (Optimized for reading)
```

**Separate how we write data from how we read it.**

---

## Key Data Structures

### Event

```typescript
interface TaskRepetitionEvent {
  type: "TaskRepetition";
  id: EventID;
  timestampMillis: number;
  taskID: TaskID;
  componentID: TaskComponentID;
  outcome: ReviewOutcome;
}
```

**Purpose:** Immutable fact of what happened

### Task

```typescript
interface Task {
  id: TaskID;
  spec: TaskSpec; // Question, answer, etc.
  componentStates: TaskComponentStates; // Scheduling state
  provenance: TaskProvenance | null; // Where it came from
  isDeleted: boolean;
  metadata: Record<string, string>;
}
```

**Purpose:** Current state of a reviewable item

### TaskComponentState

```typescript
interface TaskComponentState {
  createdAtTimestampMillis: number;
  lastRepetitionTimestampMillis: number | null;
  intervalMillis: number;
  dueTimestampMillis: number;
}
```

**Purpose:** Scheduling state for one component (e.g., one cloze deletion)

---

## Platform-Specific Flows

### Web Flow

```
User in Browser
     ↓
React Component
     ↓
Event Created
     ↓
IndexedDB (local storage)
     ↓
Fetch API (sync to backend)
     ↓
Firebase Cloud Function
     ↓
Firestore (cloud database)
```

### Mobile Flow

```
User on iPhone/Android
     ↓
React Native Component
     ↓
Event Created
     ↓
SQLite (local database)
     ↓
React Native Fetch (sync to backend)
     ↓
Firebase Cloud Function
     ↓
Firestore (cloud database)
```

**Same logic, different storage!** That's the power of the repository pattern.

---

## Offline-First Architecture

### How Offline Works

```
1. User reviews task (offline)
     ↓
2. Event saved to local store ✅
     ↓
3. Sync attempt fails (no network) ❌
     ↓
4. Event marked as "unsynced"
     ↓
5. User continues reviewing (all local) ✅
     ↓
6. Network restored ✅
     ↓
7. Sync manager runs
     ↓
8. All unsynced events uploaded ✅
     ↓
9. Marked as synced
```

**Key insight:** The app works perfectly offline. Sync happens when possible, but isn't required for functionality.

### Conflict Resolution

**Scenario:** User reviews on phone (offline), then on laptop (offline), then both sync.

**Solution:** Last-write-wins by timestamp

```typescript
// Events are immutable and timestamped
const event1 = { id: "a", timestamp: 1000, ... };
const event2 = { id: "b", timestamp: 1001, ... };

// Backend accepts both (they're different events)
// State is computed by reducing events in order
// No conflicts! Events are facts, not updates.
```

💡 **Aha Moment:** Event sourcing makes conflict resolution trivial. Events don't conflict - they're just facts that happened at different times!

---

## Performance Considerations

### Lazy Loading

```typescript
// Don't load all events at once
const events = await store.listEvents({
  taskID: task.id, // Filter to this task
  limit: 100, // Pagination
  after: lastEventID, // Cursor-based
});
```

### Caching

```typescript
// Cache computed state
const stateCache = new Map<TaskID, TaskComponentState>();

function getTaskState(taskID: TaskID): TaskComponentState {
  if (stateCache.has(taskID)) {
    return stateCache.get(taskID)!;
  }

  const events = store.listEvents({ taskID });
  const state = events.reduce(eventReducer, initialState);

  stateCache.set(taskID, state);
  return state;
}
```

### Batching

```typescript
// Batch events instead of one-by-one
const pendingEvents: Event[] = [];

function queueEvent(event: Event) {
  pendingEvents.push(event);

  // Flush after 100ms or 10 events
  if (pendingEvents.length >= 10) {
    flush();
  } else {
    setTimeout(flush, 100);
  }
}

async function flush() {
  if (pendingEvents.length === 0) return;

  await store.ingestEvents(pendingEvents);
  pendingEvents.length = 0;
}
```

---

## Debugging Data Flow

### Tools

**1. Console logs at each step:**
```typescript
console.log("1. User action:", outcome);
console.log("2. Event created:", event);
console.log("3. New state:", newState);
console.log("4. Stored:", success);
```

**2. React DevTools:**
- See component props and state
- Track re-renders

**3. Redux DevTools (if using):**
- Time-travel debugging
- Action history

**4. Network tab:**
- See sync requests
- Check payloads

### Common Issues

**Events not saving:**
- Check storage permissions
- Check for errors in store.ingestEvents
- Verify event structure matches schema

**UI not updating:**
- Check if state is actually changing
- Verify component is subscribed to changes
- Look for shouldComponentUpdate blocking

**Sync not working:**
- Check network connectivity
- Verify authentication
- Check backend logs

---

## Advanced: Real-time Updates

**Firestore supports real-time subscriptions:**

```typescript
// Subscribe to events for a task
db.collection("events")
  .where("taskID", "==", task.id)
  .onSnapshot((snapshot) => {
    snapshot.docChanges().forEach((change) => {
      if (change.type === "added") {
        const newEvent = change.doc.data() as Event;
        // Update local state
        updateState(newEvent);
      }
    });
  });
```

**Use case:** Multiple users collaborating on shared tasks (not currently used in Orbit, but possible!)

---

## Summary

**Data flow in Orbit:**

1. **User interacts** → UI captures intent
2. **Event created** → Immutable fact
3. **State computed** → Pure functions
4. **Event stored** → Platform-specific storage
5. **Sync to backend** → When online
6. **UI updates** → Shows new state

**Key principles:**
- ✅ **Unidirectional flow** - Data flows one direction
- ✅ **Immutable events** - Facts never change
- ✅ **Pure functions** - Deterministic, testable
- ✅ **Offline-first** - Works without network
- ✅ **Platform-agnostic logic** - Same code, different storage

---

## Next Steps

**Dive deeper:**
- [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md) - Overall system design
- [CODE_TOURS.md](./CODE_TOURS.md) - Follow actual code
- [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) - Data structures detail

**Try it:**
- Add console.logs to trace a review
- Modify the scheduler algorithm
- Add a new event type

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Understanding:** You now know how data flows through the entire Orbit system!
