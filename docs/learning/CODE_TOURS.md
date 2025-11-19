# Orbit Code Tours

**⏱️ Time:** 1-2 hours total
**🎯 Goal:** Understand Orbit by following real code paths
**📅 Updated:** November 19, 2025

---

## How to Use These Tours

1. **Open the codebase** in your editor (VS Code recommended)
2. **Follow the links** - Click to jump to exact line numbers
3. **Read the code** at each stop
4. **Understand the flow** before moving to next step

💡 **Tip:** Keep this document open in your browser while exploring code in your editor.

---

## Tour 1: User Reviews a Task (Complete Flow)

**Scenario:** User opens the app and reviews a task. Let's follow the data from button press to storage.

**Time:** ~25 minutes

### Stop 1: Review Session UI

**Start:** [`packages/app/src/reviewSession/ReviewArea.tsx:1-50`](../../packages/app/src/reviewSession/ReviewArea.tsx#L1-L50)

**What you'll see:**
- React Native component rendering the review interface
- "I remember" and "I don't remember" buttons
- Current task display

**Key concept:** This is a standard React component using hooks.

### Stop 2: User Presses "Remember" Button

**Go to:** [`packages/app/src/reviewSessionManager.ts:100-150`](../../packages/app/src/reviewSessionManager.ts#L100-L150)

**What happens:**
- `onReviewOutcome("remembered")` called
- Creates a `TaskRepetitionEvent`
- Calculates next review time using scheduler

**Key code to find:**
```typescript
const event: TaskRepetitionEvent = {
  type: "TaskRepetition",
  taskID: task.id,
  outcome: "remembered",
  timestampMillis: Date.now()
};
```

### Stop 3: Spaced Repetition Scheduler

**Go to:** [`packages/core/src/schedulers/spacedRepetitionScheduler.ts:1-100`](../../packages/core/src/schedulers/spacedRepetitionScheduler.ts#L1-L100)

**What you'll see:**
- Mathematical calculation of next interval
- Exponential backoff for successful reviews
- Reset logic for forgotten items

**Key concept:** This is pure math - no UI, no storage, just algorithm.

### Stop 4: Event Creation and Validation

**Go to:** [`packages/core/src/event.ts:50-100`](../../packages/core/src/event.ts#L50-L100)

**What you'll see:**
- Event type definitions
- Discriminated union of all possible events
- TypeScript ensuring type safety

**Key pattern:** Events are immutable facts (past tense names).

### Stop 5: Event Reducer Updates State

**Go to:** [`packages/core/src/eventReducer.ts:50-100`](../../packages/core/src/eventReducer.ts#L50-L100)

**What happens:**
- Event + current state → new state
- Pure function (no side effects)
- Updates `lastRepetitionTimestampMillis` and `intervalMillis`

**Key concept:** Event sourcing - state is computed from events.

### Stop 6: Storing the Event

**Go to:** [`packages/store-web/src/indexedDBEventStore.ts:1-50`](../../packages/store-web/src/indexedDBEventStore.ts#L1-L50) (web)
**Or:** [`packages/store-fs/src/fileSystemEventStore.ts:1-50`](../../packages/store-fs/src/fileSystemEventStore.ts#L1-L50) (mobile)

**What happens:**
- Event appended to storage
- IndexedDB (web) or file system (mobile)
- Async operation with error handling

**Key concept:** Platform-specific storage implementations behind common interface.

### Stop 7: UI Updates

**Back to:** [`packages/app/src/reviewSession/ReviewArea.tsx`](../../packages/app/src/reviewSession/ReviewArea.tsx)

**What happens:**
- Component re-renders with updated state
- Next task appears
- Review count updates

**Complete!** You've followed a user interaction from UI → logic → storage → UI.

---

## Tour 2: Markdown Ingestion Pipeline

**Scenario:** Author creates markdown file with Orbit prompts. How does it become tasks?

**Time:** ~20 minutes

### Stop 1: Markdown File Format

**See example:** [`packages/sample-data/quantumCountrySamples/`](../../packages/sample-data/quantumCountrySamples/)

**Example:**
```markdown
Q. What is a qubit?
A. A quantum bit that can be in superposition.

{A quantum computer} uses {qubits} to perform computations.
```

**Key concept:** Simple syntax for Q&A and cloze deletions.

### Stop 2: Markdown Parser

**Go to:** [`packages/interpreter/src/interpreters/markdown/markdown.ts:1-50`](../../packages/interpreter/src/interpreters/markdown/markdown.ts#L1-L50)

**What happens:**
- Markdown parsed into AST (Abstract Syntax Tree)
- Custom remark plugins process special syntax
- Identifies Q&A pairs and cloze deletions

### Stop 3: Q&A Plugin

**Go to:** [`packages/interpreter/src/interpreters/markdown/plugins/qaPromptPlugin.ts:1-100`](../../packages/interpreter/src/interpreters/markdown/plugins/qaPromptPlugin.ts#L1-L100)

**What you'll see:**
- Regex matching "Q. ... A. ..." pattern
- Extraction of question and answer text
- Creation of task spec

### Stop 4: Cloze Plugin

**Go to:** [`packages/interpreter/src/interpreters/markdown/plugins/clozePromptPlugin.ts:1-100`](../../packages/interpreter/src/interpreters/markdown/plugins/clozePromptPlugin.ts#L1-L100)

**What you'll see:**
- Detection of `{curly brace}` cloze deletions
- Splitting text into components
- Creating multiple task components for multi-cloze

### Stop 5: Task Creation

**Go to:** [`packages/core/src/entities/task.ts:50-100`](../../packages/core/src/entities/task.ts#L50-L100)

**What happens:**
- Parsed content → Task entity
- Generate unique TaskID
- Set initial scheduling state
- Add provenance (source URL/file)

### Stop 6: Ingestion Event

**Go to:** [`packages/core/src/event.ts`](../../packages/core/src/event.ts) (search for `TaskIngestedEvent`)

**What happens:**
- `TaskIngestedEvent` created
- Event includes full task spec
- Appended to event store

**Complete!** Markdown → Tasks in storage.

---

## Tour 3: Web Component Embedding

**Scenario:** Author embeds `<orbit-prompt>` on their website. How does it work?

**Time:** ~15 minutes

### Stop 1: Web Component Entry

**Go to:** [`packages/web-component/src/index.ts`](../../packages/web-component/src/index.ts)

**What you'll see:**
- Custom element registration
- Web Components API usage
- Bundle entry point

### Stop 2: Prompt Rendering

**Go to:** [`packages/embedded-support/src/`](../../packages/embedded-support/src/)

**What happens:**
- Shared code between web component and app
- Task rendering logic
- Review interface (compact for embedding)

### Stop 3: State Management

**Follow the code:**
- Embedded tasks stored in browser localStorage
- No backend sync (privacy-preserving)
- Review schedules maintained locally

**Complete!** Now you understand how Orbit embeds in external websites.

---

## Tour 4: Backend Sync

**Scenario:** Mobile app syncs events to Firebase. How does sync work?

**Time:** ~20 minutes

### Stop 1: Sync Trigger

**Go to:** [`packages/sync/src/`](../../packages/sync/src/)

**What triggers sync:**
- Network connectivity restored
- User manually triggers
- Periodic background sync

### Stop 2: Event Upload

**Go to:** [`packages/api-client/src/orbitAPIClient.ts:50-100`](../../packages/api-client/src/orbitAPIClient.ts#L50-L100)

**What happens:**
- Collect unsynced events from local store
- Batch upload to backend API
- Handle auth tokens

### Stop 3: Backend Receives Events

**Go to:** [`packages/backend/src/api/endpoints/`](../../packages/backend/src/api/endpoints/)

**What happens:**
- Firebase Function receives POST request
- Validates authentication
- Stores events in Firestore

### Stop 4: Conflict Resolution

**Key concept:**
- Last-write-wins by timestamp
- No complex CRDTs needed (events are immutable)
- Duplicate events idempotent

**Complete!** Events now in cloud, accessible from other devices.

---

## Mini Tours (Quick Explorations)

### How Task Scheduling Works

1. [`packages/core/src/reviewQueue.ts`](../../packages/core/src/reviewQueue.ts) - Queue logic
2. [`packages/core/src/schedulers/spacedRepetitionScheduler.ts`](../../packages/core/src/schedulers/spacedRepetitionScheduler.ts) - SRS math
3. Check: `calculateNextDueDate()` function

**Time:** ~10 minutes

### How Authentication Works

1. [`packages/app/src/authentication/`](../../packages/app/src/authentication/) - Auth UI
2. [`packages/backend/src/api/`](../../packages/backend/src/api/) - Backend auth check
3. Firebase Authentication used under the hood

**Time:** ~10 minutes

### How Storage Abstraction Works

1. [`packages/store-shared/src/`](../../packages/store-shared/src/) - Interfaces
2. [`packages/store-fs/src/`](../../packages/store-fs/src/) - File implementation
3. [`packages/store-web/src/`](../../packages/store-web/src/) - Web implementation

**Time:** ~10 minutes

---

## Your Own Tour

**Exercise:** Trace a feature you're interested in!

**Template:**
1. **Start:** Where does the user interact? (UI component)
2. **Follow:** What functions get called? (business logic)
3. **Store:** Where does data get saved? (storage layer)
4. **Display:** How does UI update? (state management)

**Try these:**
- User deletes a task
- User edits a task
- Email notification sent
- Anki deck imported

---

## Tips for Code Exploration

**Use your editor's features:**
- "Go to Definition" (F12 in VS Code)
- "Find All References" (Shift+F12)
- "Go to Symbol" (Cmd+Shift+O / Ctrl+Shift+O)

**Add console.logs:**
```typescript
console.log("Review outcome:", outcome);
console.log("New interval:", newInterval);
```

**Use the debugger:**
- Set breakpoints in browser DevTools
- Step through code execution
- Inspect variables

**Read tests:**
- Tests show how code is meant to be used
- Look in `*.test.ts` files
- Example usage without running the app

---

## Next Steps

After completing these tours:

1. **Try [EXERCISES.md](./EXERCISES.md)** - Build something hands-on
2. **Read [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md)** - Learn code standards
3. **Make your first contribution:** [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
