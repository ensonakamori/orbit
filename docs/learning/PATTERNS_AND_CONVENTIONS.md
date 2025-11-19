# Orbit Patterns and Conventions

**📅 Updated:** November 19, 2025
**🎯 Goal:** Understand code patterns used throughout Orbit
**✅ Status:** Current best practices (Nov 2025)

---

## TypeScript Patterns

### Branded Types for Type Safety

**Pattern:**
```typescript
// Instead of: type TaskID = string;
export type TaskID = string & { __taskIDOpaqueType: never };
```

**Why:** Prevents accidentally using a raw string as a TaskID
**Where:** [`packages/core/src/entities/task.ts`](../../packages/core/src/entities/task.ts)

### Readonly Types

```typescript
interface Task {
  readonly id: TaskID;
  readonly spec: Readonly<TaskSpec>;
}
```

**Why:** Immutability for event-sourced entities
**Convention:** Use `readonly` for properties that shouldn't change

### Discriminated Unions for Events

```typescript
type Event =
  | { type: "TaskIngested"; taskID: TaskID; spec: TaskSpec }
  | { type: "TaskReviewed"; taskID: TaskID; outcome: ReviewOutcome }
  | { type: "TaskDeleted"; taskID: TaskID };

function handleEvent(event: Event) {
  switch (event.type) {
    case "TaskIngested":
      // TypeScript knows event.spec exists here!
      break;
    case "TaskReviewed":
      // TypeScript knows event.outcome exists here!
      break;
  }
}
```

**Why:** Type-safe event handling
**Where:** [`packages/core/src/event.ts`](../../packages/core/src/event.ts)

---

## Event Sourcing Patterns

### Event Naming: Past Tense

✅ **Correct:**
```typescript
type TaskIngestedEvent = { type: "TaskIngested"; ... };
type TaskReviewedEvent = { type: "TaskReviewed"; ... };
```

❌ **Incorrect:**
```typescript
type IngestTaskEvent = { type: "IngestTask"; ... };  // Sounds like a command
type ReviewTaskEvent = { type: "ReviewTask"; ... };  // Not past tense
```

**Rule:** Events are facts (past tense), not commands (imperative)

### Event Reducer Pattern

```typescript
function eventReducer(
  state: TaskComponentState,
  event: Event
): TaskComponentState {
  switch (event.type) {
    case "TaskReviewed":
      return {
        ...state,
        lastRepetitionTimestampMillis: event.timestampMillis,
        intervalMillis: calculateNewInterval(state, event.outcome),
      };
    // ... other cases
    default:
      return state;  // Unknown events don't change state
  }
}
```

**Where:** [`packages/core/src/eventReducer.ts`](../../packages/core/src/eventReducer.ts)
**Rule:** Pure function (state + event → new state)

---

## React/React Native Patterns

### Function Components with Hooks (✅ Current)

```typescript
// ✅ Modern (Nov 2025) - Use this!
export function TaskCard({ task }: { task: Task }) {
  const [isFlipped, setIsFlipped] = useState(false);

  return (
    <Card onPress={() => setIsFlipped(!isFlipped)}>
      {isFlipped ? task.spec.answer : task.spec.question}
    </Card>
  );
}
```

```typescript
// ❌ Outdated - Class components deprecated
class TaskCard extends React.Component {
  // Don't write new components like this!
}
```

### Platform-Specific Components

```typescript
// Button.tsx
import { View } from "react-native";

export function Button({ onPress, children }) {
  return <View onPress={onPress}>{children}</View>;
}
```

```typescript
// Button.web.tsx (web override)
export function Button({ onPress, children }) {
  return <button onClick={onPress}>{children}</button>;
}
```

**Rule:** `.tsx` for shared, `.web.tsx` for web-only, `.native.tsx` for mobile-only

### Custom Hooks

```typescript
function useTaskState(taskID: TaskID) {
  const [task, setTask] = useState<Task | null>(null);

  useEffect(() => {
    const unsubscribe = store.subscribeToTask(taskID, setTask);
    return unsubscribe;
  }, [taskID]);

  return task;
}
```

**Convention:** Start with `use`, return state/actions

---

## File Organization

### Package Structure

```
packages/my-package/
├── src/
│   ├── index.ts           # Public API exports
│   ├── types.ts           # Type definitions
│   ├── components/        # React components
│   ├── util/              # Utility functions
│   └── __tests__/         # Integration tests
├── dist/                  # Build output (gitignored)
├── package.json
└── tsconfig.json
```

### File Naming

- **Components:** `PascalCase.tsx` (e.g., `TaskCard.tsx`)
- **Utilities:** `camelCase.ts` (e.g., `generateID.ts`)
- **Types:** `camelCase.ts` or in `types.ts`
- **Tests:** `*.test.ts` or `__tests__/`

### Import/Export Pattern

```typescript
// index.ts - public API
export { Task, TaskID } from "./entities/task";
export { Event } from "./event";
export * from "./schedulers";

// Internal files use relative imports
import { Task } from "./entities/task";

// Other packages use package name
import { Task } from "@withorbit/core";
```

**Rule:** Export from `index.ts` for public API, use relative imports internally

---

## Error Handling

### Throwing Errors

```typescript
function getTask(id: TaskID): Task {
  const task = store.findTask(id);

  if (!task) {
    throw new Error(`Task not found: ${id}`);
  }

  return task;
}
```

**Convention:** Throw for programmer errors, return null/undefined for expected missing data

### Async Error Handling

```typescript
async function syncTasks() {
  try {
    await api.uploadEvents(events);
  } catch (error) {
    console.error("Sync failed:", error);
    // Queue for retry
    await queueForRetry(events);
  }
}
```

**Rule:** Always handle errors in async functions

---

## Testing Patterns

### Test Structure

```typescript
describe("TaskScheduler", () => {
  describe("calculateInterval", () => {
    it("doubles interval on successful review", () => {
      // Arrange
      const task = createTestTask({ intervalMillis: 86400000 }); // 1 day

      // Act
      const newInterval = scheduler.calculateInterval(task, "remembered");

      // Assert
      expect(newInterval).toBe(172800000); // 2 days
    });

    it("resets interval on failed review", () => {
      const task = createTestTask({ intervalMillis: 86400000 });
      const newInterval = scheduler.calculateInterval(task, "forgotten");
      expect(newInterval).toBe(600000); // 10 minutes
    });
  });
});
```

**Pattern:** Arrange-Act-Assert (AAA)
**Convention:** Use descriptive test names (behavior, not implementation)

### Mock Factories

```typescript
function createTestTask(overrides?: Partial<Task>): Task {
  return {
    id: generateTaskID(),
    spec: { question: "Test?", answer: "Answer" },
    componentStates: { main: createTestComponentState() },
    provenance: null,
    isDeleted: false,
    metadata: {},
    ...overrides,
  };
}
```

**Convention:** `createTest*` functions for test data

---

## API Design

### Consistent Function Signatures

```typescript
// ✅ Good: Options object for >3 parameters
function createTask(options: {
  question: string;
  answer: string;
  provenance?: TaskProvenance;
  metadata?: Record<string, string>;
}): Task {
  // ...
}

// ❌ Avoid: Too many positional parameters
function createTask(
  question: string,
  answer: string,
  provenance?: TaskProvenance,
  metadata?: Record<string, string>
): Task {
  // Hard to read at call site!
}
```

### Async/Await Over Promises

```typescript
// ✅ Preferred
async function loadTasks(): Promise<Task[]> {
  const events = await eventStore.listEvents();
  return computeTasksFromEvents(events);
}

// ❌ Avoid
function loadTasks(): Promise<Task[]> {
  return eventStore.listEvents().then((events) => {
    return computeTasksFromEvents(events);
  });
}
```

---

## Comments and Documentation

### JSDoc for Public APIs

```typescript
/**
 * Calculates the next review interval using spaced repetition.
 *
 * The algorithm uses exponential backoff for successful reviews
 * and resets to minimum interval for forgotten items.
 *
 * @param task - The task being reviewed
 * @param outcome - Whether user remembered or forgot
 * @returns Next review interval in milliseconds
 *
 * @example
 * const interval = calculateInterval(task, "remembered");
 * // Returns doubled interval (e.g., 1 day → 2 days)
 */
export function calculateInterval(
  task: Task,
  outcome: ReviewOutcome
): number {
  // Implementation...
}
```

**Rule:** JSDoc for exported functions, inline comments for complex logic only

### Code Comments

```typescript
// ✅ Good: Explain WHY
// Use ceil instead of round to ensure minimum 1-day intervals
const days = Math.ceil(intervalMs / MS_PER_DAY);

// ❌ Unnecessary: Explains WHAT (code already shows this)
// Divide intervalMs by MS_PER_DAY
const days = intervalMs / MS_PER_DAY;
```

---

## Git Conventions

### Commit Messages

**Format:**
```
type(scope): brief description

Longer explanation if needed.

Fixes #123
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `refactor:` Code restructuring
- `test:` Adding tests
- `chore:` Build/tooling changes

**Examples:**
```
feat(scheduler): add configurable interval multiplier

Allow users to customize how aggressively intervals grow.
Default remains 2x multiplier.

fix(ui): correct button tap area on iOS

Buttons were not responding to taps in bottom 10px on iOS
due to safe area insets. Adjusted padding to fix.

Fixes #234
```

---

## Naming Conventions

### Variables and Functions

```typescript
// camelCase for variables and functions
const taskCount = 10;
function calculateInterval() {}

// PascalCase for components and classes
class EventStore {}
function TaskCard() {}

// SCREAMING_SNAKE_CASE for constants
const MS_PER_DAY = 86400000;
const DEFAULT_INTERVAL = 600000;
```

### Interfaces vs Types

```typescript
// Use 'interface' for object shapes that might be extended
export interface Task {
  id: TaskID;
  spec: TaskSpec;
}

// Use 'type' for unions, intersections, and complex types
export type Event = TaskIngestedEvent | TaskReviewedEvent | TaskDeletedEvent;
export type TaskID = string & { __taskIDOpaqueType: never };
```

---

## Performance Patterns

### Memoization

```typescript
import { useMemo } from "react";

function TaskList({ tasks }: { tasks: Task[] }) {
  // Expensive calculation - only recompute when tasks change
  const sortedTasks = useMemo(
    () => tasks.sort((a, b) => a.dueTimestampMillis - b.dueTimestampMillis),
    [tasks]
  );

  return <>{/* render sortedTasks */}</>;
}
```

### Avoiding Re-renders

```typescript
import { memo } from "react";

// Prevents re-render if props haven't changed
export const TaskCard = memo(function TaskCard({ task }: { task: Task }) {
  return <Card>{task.spec.question}</Card>;
});
```

---

## Security Patterns

### Environment Variables

```typescript
// ✅ Correct: Prefix with EXPO_PUBLIC_ for client-side
const API_URL = process.env.EXPO_PUBLIC_API_URL;

// ❌ Wrong: Not available in client without prefix
const SECRET = process.env.SECRET_KEY;  // Will be undefined!
```

### Validation

```typescript
import Ajv from "ajv";

// Validate external data (API responses, user input)
const schema = {
  type: "object",
  properties: {
    question: { type: "string", minLength: 1 },
    answer: { type: "string", minLength: 1 },
  },
  required: ["question", "answer"],
};

const validate = ajv.compile(schema);

if (!validate(data)) {
  throw new Error(`Invalid task data: ${ajv.errorsText(validate.errors)}`);
}
```

**Rule:** Validate all external input (user, API, file)

---

## Quick Reference

**TypeScript:**
- Branded types for IDs
- Discriminated unions for events
- Readonly for immutability

**Events:**
- Past tense names ("TaskReviewed")
- Pure reducer functions
- Event sourcing for all state changes

**React:**
- Function components + hooks
- `.web.tsx` / `.native.tsx` for platform-specific
- Custom hooks start with `use`

**Files:**
- PascalCase for components
- camelCase for utilities
- Public API in `index.ts`

**Tests:**
- AAA pattern (Arrange-Act-Assert)
- `createTest*` factory functions
- Descriptive test names

**Commits:**
- `type(scope): description` format
- Past tense for what changed
- Reference issues with `Fixes #123`

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
