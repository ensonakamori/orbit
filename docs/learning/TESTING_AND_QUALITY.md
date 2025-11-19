# Testing, Debugging, and Quality Assurance

**⏱️ Time:** 1 hour (reference guide)
**🎯 Goal:** Master testing and debugging in Orbit
**📅 Updated:** November 19, 2025

---

## Table of Contents

1. [Testing Philosophy](#testing-philosophy)
2. [Unit Testing](#unit-testing)
3. [Integration Testing](#integration-testing)
4. [React Native Testing](#react-native-testing)
5. [Debugging Techniques](#debugging-techniques)
6. [Security Best Practices](#security-best-practices)
7. [Code Quality](#code-quality)

---

## Testing Philosophy

### Why We Test

```typescript
// Without tests:
function calculateInterval(interval: number, outcome: string) {
  return outcome === "remembered" ? interval * 2 : 600000;
}

// Ship it! 🚢
// User finds bug: typo "remebered" works differently
// Rollback, fix, redeploy...

// With tests:
test("doubles interval on 'remembered'", () => {
  expect(calculateInterval(86400000, "remembered")).toBe(172800000);
});

test("resets on 'forgotten'", () => {
  expect(calculateInterval(86400000, "forgotten")).toBe(600000);
});

// Try to change "remembered" → "remebered"
// Tests fail immediately ❌
// Fix before shipping ✅
```

🎯 **Remember:** Tests are your safety net. They catch bugs before users do.

### Testing Pyramid

```
        ╱╲
       ╱  ╲   E2E Tests (Few)
      ╱    ╲  - Full user flows
     ╱──────╲  - Slow, brittle
    ╱        ╲
   ╱          ╲ Integration Tests (Some)
  ╱            ╲ - Module interactions
 ╱──────────────╲ - Medium speed
╱                ╲
╱──────────────────╲ Unit Tests (Many)
────────────────────  - Fast, focused
                      - Test one thing
```

**Orbit's approach:**
- **70% unit tests** - Core logic, schedulers, reducers
- **25% integration tests** - Event store, API client
- **5% manual testing** - Full app flows (E2E planned)

---

## Unit Testing

### Test Structure (AAA Pattern)

```typescript
describe("SpacedRepetitionScheduler", () => {
  // Group related tests
  describe("calculateInterval", () => {
    // One test per behavior
    it("doubles interval when user remembers", () => {
      // Arrange - Set up test data
      const scheduler = new SpacedRepetitionScheduler();
      const currentInterval = 86400000; // 1 day

      // Act - Execute the code
      const newInterval = scheduler.calculateInterval(
        currentInterval,
        "remembered"
      );

      // Assert - Verify the result
      expect(newInterval).toBe(172800000); // 2 days
    });

    it("resets to minimum when user forgets", () => {
      const scheduler = new SpacedRepetitionScheduler();
      const currentInterval = 86400000;

      const newInterval = scheduler.calculateInterval(
        currentInterval,
        "forgotten"
      );

      expect(newInterval).toBe(600000); // 10 minutes
    });
  });
});
```

**File:** [`packages/core/src/__tests__/scheduler.test.ts`](../../packages/core/src/__tests__/)

### Test Data Factories

**Problem:** Creating test data is repetitive

```typescript
// ❌ Repetitive
const task1 = {
  id: "abc" as TaskID,
  spec: { type: "qa", content: {...} },
  componentStates: { main: {...} },
  provenance: null,
  isDeleted: false,
  metadata: {},
};

const task2 = {
  id: "def" as TaskID,
  spec: { type: "qa", content: {...} },
  componentStates: { main: {...} },
  provenance: null,
  isDeleted: false,
  metadata: {},
};
```

**Solution:** Factory functions

```typescript
// ✅ Reusable factory
function createTestTask(overrides?: Partial<Task>): Task {
  return {
    id: generateTaskID(),
    spec: {
      type: "qa",
      content: {
        body: { text: "Test question?", attachments: [] },
        answer: { text: "Test answer", attachments: [] },
      },
    },
    componentStates: {
      main: createTestComponentState(),
    },
    provenance: null,
    isDeleted: false,
    metadata: {},
    ...overrides, // Override any fields
  };
}

// Usage
const task = createTestTask({ isDeleted: true });
const task2 = createTestTask({
  spec: { type: "cloze", content: {...} }
});
```

### Testing Async Code

```typescript
test("loads events from store", async () => {
  // Arrange
  const mockStore = createMockEventStore();
  const expectedEvents = [createTestEvent(), createTestEvent()];
  mockStore.listEvents.mockResolvedValue(expectedEvents);

  // Act
  const events = await loadUserEvents(mockStore);

  // Assert
  expect(events).toEqual(expectedEvents);
  expect(mockStore.listEvents).toHaveBeenCalledTimes(1);
});
```

### Testing Error Handling

```typescript
test("throws error when task not found", () => {
  const store = createEmptyStore();

  expect(() => {
    getTask(store, "nonexistent" as TaskID);
  }).toThrow("Task not found");
});

test("handles network errors gracefully", async () => {
  const apiClient = createMockAPIClient();
  apiClient.uploadEvents.mockRejectedValue(new Error("Network error"));

  // Should not throw - should queue for retry
  await expect(syncEvents(apiClient, events)).resolves.not.toThrow();

  // Should have queued events for retry
  const queued = await getQueuedEvents();
  expect(queued).toHaveLength(events.length);
});
```

### Testing Edge Cases

```typescript
describe("edge cases", () => {
  it("handles zero interval", () => {
    const result = calculateInterval(0, "remembered");
    expect(result).toBeGreaterThan(0); // Should have minimum
  });

  it("handles negative interval (shouldn't happen, but...)", () => {
    const result = calculateInterval(-1000, "remembered");
    expect(result).toBeGreaterThan(0);
  });

  it("handles very large interval", () => {
    const yearInMs = 365 * 24 * 60 * 60 * 1000;
    const result = calculateInterval(yearInMs, "remembered");
    expect(result).toBeLessThanOrEqual(MAX_INTERVAL); // Capped
  });

  it("handles empty string outcome", () => {
    expect(() => {
      calculateInterval(86400000, "" as ReviewOutcome);
    }).toThrow();
  });
});
```

### Running Tests

```bash
# All tests
bun run test

# Specific package
cd packages/core
bun test

# Specific file
bun test scheduler.test.ts

# Watch mode (re-run on save)
bun test --watch

# Coverage report
bun test --coverage
```

---

## Integration Testing

### Testing Event Store

```typescript
// packages/store-web/__tests__/indexedDBEventStore.test.ts
describe("IndexedDBEventStore", () => {
  let store: IndexedDBEventStore;

  beforeEach(async () => {
    // Fresh database for each test
    store = await IndexedDBEventStore.create("test-db");
  });

  afterEach(async () => {
    // Clean up
    await store.close();
    await deleteDatabase("test-db");
  });

  test("stores and retrieves events", async () => {
    // Arrange
    const event = createTestEvent();

    // Act
    await store.ingestEvents([event]);
    const retrieved = await store.listEvents({});

    // Assert
    expect(retrieved).toHaveLength(1);
    expect(retrieved[0]).toMatchObject(event);
  });

  test("filters events by task ID", async () => {
    const taskID = "task1" as TaskID;
    const event1 = createTestEvent({ taskID });
    const event2 = createTestEvent({ taskID: "task2" as TaskID });

    await store.ingestEvents([event1, event2]);

    const filtered = await store.listEvents({ taskID });

    expect(filtered).toHaveLength(1);
    expect(filtered[0].taskID).toBe(taskID);
  });
});
```

### Testing Firebase Functions

**Using Firebase Emulators:**

```typescript
// packages/backend/__tests__/syncFunction.test.ts
import { initializeTestEnvironment } from "@firebase/rules-unit-testing";

describe("sync function", () => {
  let testEnv;

  beforeAll(async () => {
    testEnv = await initializeTestEnvironment({
      projectId: "test-project",
      firestore: {
        host: "localhost",
        port: 8080,
      },
    });
  });

  afterAll(async () => {
    await testEnv.cleanup();
  });

  test("stores events for authenticated user", async () => {
    const user = testEnv.authenticatedContext("user123");
    const db = user.firestore();

    const events = [createTestEvent()];
    await syncEvents(user, events);

    const snapshot = await db.collection("users/user123/events").get();
    expect(snapshot.size).toBe(1);
  });

  test("rejects unauthenticated requests", async () => {
    const context = testEnv.unauthenticatedContext();

    await expect(
      syncEvents(context, [createTestEvent()])
    ).rejects.toThrow("Unauthorized");
  });
});
```

---

## React Native Testing

### Component Testing

```typescript
import { render, fireEvent } from "@testing-library/react-native";
import { Button } from "../Button";

test("calls onPress when tapped", () => {
  // Arrange
  const handlePress = jest.fn();
  const { getByText } = render(
    <Button onPress={handlePress}>Click Me</Button>
  );

  // Act
  fireEvent.press(getByText("Click Me"));

  // Assert
  expect(handlePress).toHaveBeenCalledTimes(1);
});

test("renders children correctly", () => {
  const { getByText } = render(
    <Button onPress={() => {}}>Hello World</Button>
  );

  expect(getByText("Hello World")).toBeTruthy();
});

test("applies pressed style when pressed", () => {
  const { getByText } = render(
    <Button onPress={() => {}}>Press</Button>
  );

  const button = getByText("Press").parent;

  // Initial state
  expect(button).toHaveStyle({ opacity: 1 });

  // Press down
  fireEvent(button, "pressIn");
  expect(button).toHaveStyle({ opacity: 0.7 });

  // Release
  fireEvent(button, "pressOut");
  expect(button).toHaveStyle({ opacity: 1 });
});
```

### Hook Testing

```typescript
import { renderHook, act } from "@testing-library/react-hooks";
import { useTaskState } from "../useTaskState";

test("loads task state", async () => {
  const taskID = "task1" as TaskID;
  const mockStore = createMockStore();

  const { result, waitForNextUpdate } = renderHook(
    () => useTaskState(taskID),
    {
      wrapper: ({ children }) => (
        <StoreProvider store={mockStore}>
          {children}
        </StoreProvider>
      ),
    }
  );

  // Initially loading
  expect(result.current.loading).toBe(true);
  expect(result.current.task).toBeNull();

  // Wait for async load
  await waitForNextUpdate();

  // Now loaded
  expect(result.current.loading).toBe(false);
  expect(result.current.task).not.toBeNull();
});

test("updates when task changes", async () => {
  const { result, rerender } = renderHook(
    ({ id }) => useTaskState(id),
    { initialProps: { id: "task1" as TaskID } }
  );

  await act(async () => {
    rerender({ id: "task2" as TaskID });
  });

  expect(result.current.task?.id).toBe("task2");
});
```

---

## Debugging Techniques

### Console Debugging

**Strategic logging:**

```typescript
function handleReviewOutcome(outcome: ReviewOutcome) {
  console.log("1. Starting review:", { outcome });

  const task = getCurrentTask();
  console.log("2. Current task:", task);

  const event = createEvent(task, outcome);
  console.log("3. Created event:", event);

  const newState = eventReducer(task.componentStates.main, event);
  console.log("4. New state:", newState);

  await store.ingestEvents([event]);
  console.log("5. Event stored successfully");
}
```

**Conditional logging:**

```typescript
const DEBUG = process.env.NODE_ENV === "development";

function debug(...args: any[]) {
  if (DEBUG) {
    console.log("[DEBUG]", ...args);
  }
}

// Usage
debug("Task state:", task);
debug("Calculated interval:", interval);
```

### React Native Debugger

**Method 1: Chrome DevTools**

```bash
cd packages/app
bun start
# Press 'j' to open debugger
```

**In debugger:**
1. Open Sources tab
2. Find your file
3. Set breakpoints (click line number)
4. Interact with app
5. Execution pauses at breakpoint
6. Inspect variables, step through code

**Method 2: React DevTools**

```bash
# Install React DevTools extension in Chrome
# Automatically connects when you open debugger
```

**Features:**
- Component tree
- Props and state inspection
- Performance profiler
- Hooks inspector

### Firebase Emulator Debugging

```bash
cd packages/backend
bun run dev

# Visit http://localhost:4000
# - Firestore tab: View/edit database
# - Functions tab: See logs
# - Auth tab: Manage test users
```

**Function logs:**

```typescript
export const myFunction = functions.https.onRequest((req, res) => {
  // Logs appear in emulator UI and terminal
  console.log("Request received:", req.body);
  console.error("Something went wrong:", error);

  res.json({ success: true });
});
```

### TypeScript Debugging

**Type errors:**

```bash
# See all type errors
bun run build

# Or use TypeScript directly
cd packages/core
npx tsc --noEmit
```

**Understanding errors:**

```typescript
// Error: Type 'string' is not assignable to type 'TaskID'
const taskID: TaskID = "abc123"; // ❌

// Fix: Cast to branded type
const taskID: TaskID = "abc123" as TaskID; // ✅

// Or use generator
const taskID = generateTaskID(); // ✅ Already typed correctly
```

### Network Debugging

**Browser DevTools:**
1. Open Network tab
2. Filter by Fetch/XHR
3. Click request to see details
4. Check Headers, Payload, Response

**React Native:**
1. Open React Native Debugger
2. Network tab shows all requests
3. See request/response details

**Mock responses for testing:**

```typescript
global.fetch = jest.fn((url) => {
  if (url.includes("/sync")) {
    return Promise.resolve({
      ok: true,
      json: () => Promise.resolve({ success: true }),
    });
  }
  return Promise.reject(new Error("Not found"));
});
```

### Performance Profiling

**React Profiler:**

```tsx
import { Profiler } from "react";

function App() {
  return (
    <Profiler id="App" onRender={onRenderCallback}>
      <YourComponents />
    </Profiler>
  );
}

function onRenderCallback(
  id, // "App"
  phase, // "mount" or "update"
  actualDuration, // Time spent rendering
  baseDuration, // Estimated time without memoization
  startTime,
  commitTime,
  interactions // Set of interactions (experimental)
) {
  console.log(`${id} took ${actualDuration}ms to render`);
}
```

**React DevTools Profiler:**
1. Open React DevTools
2. Click "Profiler" tab
3. Click record button
4. Interact with app
5. Stop recording
6. See flame chart of component renders

---

## Security Best Practices

### Input Validation

**Always validate external input:**

```typescript
import Ajv from "ajv";

const ajv = new Ajv();

const taskSchema = {
  type: "object",
  properties: {
    question: { type: "string", minLength: 1, maxLength: 5000 },
    answer: { type: "string", minLength: 1, maxLength: 5000 },
  },
  required: ["question", "answer"],
};

const validate = ajv.compile(taskSchema);

function createTask(data: unknown): Task {
  if (!validate(data)) {
    throw new Error(`Invalid task data: ${ajv.errorsText(validate.errors)}`);
  }

  // Now safe to use data
  return buildTask(data as { question: string; answer: string });
}
```

### Authentication

**Verify auth tokens:**

```typescript
// Backend
export const protectedFunction = functions.https.onRequest(async (req, res) => {
  // Verify authentication
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith("Bearer ")) {
    return res.status(401).json({ error: "Unauthorized" });
  }

  try {
    const token = authHeader.substring(7);
    const decodedToken = await admin.auth().verifyIdToken(token);
    const uid = decodedToken.uid;

    // Now we know who the user is
    // ... process request
  } catch (error) {
    return res.status(401).json({ error: "Invalid token" });
  }
});
```

### Secrets Management

**Never commit secrets:**

```typescript
// ❌ BAD - secrets in code
const API_KEY = "sk_live_abc123xyz";

// ✅ GOOD - use environment variables
const API_KEY = process.env.API_KEY;

// ✅ BETTER - Firebase secrets (for Cloud Functions)
import { defineSecret } from "firebase-functions/params";
const apiKey = defineSecret("API_KEY");

export const myFunction = functions.https.onRequest(
  { secrets: [apiKey] },
  (req, res) => {
    const key = apiKey.value();
    // Use key safely
  }
);
```

**.gitignore:**
```
.env
.env.local
.env.*.local
credentials.json
secrets/
```

### XSS Prevention

**React Native is safe by default** (no innerHTML), but be careful with:

```typescript
// ❌ Dangerous if using web views
<WebView
  source={{ html: `<div>${userInput}</div>` }}
/>

// ✅ Sanitize user input
import DOMPurify from "isomorphic-dompurify";

const clean = DOMPurify.sanitize(userInput);
<WebView
  source={{ html: `<div>${clean}</div>` }}
/>
```

### Data Access Control

**Firestore security rules:**

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only access their own data
    match /users/{userID} {
      allow read, write: if request.auth.uid == userID;
    }

    // Events must belong to the user
    match /users/{userID}/events/{eventID} {
      allow read, write: if request.auth.uid == userID;
    }
  }
}
```

---

## Code Quality

### Linting

```bash
# Check code style
bun run lint

# Auto-fix issues
bun run lint:fix
```

**ESLint configuration:** [`packages/.eslintrc.js`](../../packages/.eslintrc.js)

**Common rules:**
- No unused variables
- Consistent indentation
- No console.log in production
- TypeScript strict mode

### Code Formatting

```bash
# Format all files
npx prettier --write "packages/**/*.{ts,tsx,js,jsx,json,md}"
```

**Prettier config:** [`packages/.prettierrc.js`](../../packages/.prettierrc.js)

### Pre-commit Hooks (Optional)

```bash
# Install husky
bun add -D husky lint-staged

# Configure
npx husky init
```

**.husky/pre-commit:**
```bash
#!/bin/sh
bun run lint
bun run test
```

### Code Reviews

**Before submitting PR:**
- [ ] All tests pass
- [ ] Linter passes
- [ ] TypeScript compiles
- [ ] Added tests for new functionality
- [ ] Updated documentation
- [ ] No console.logs left
- [ ] No commented-out code

---

## Testing Checklist

**For new features:**
- [ ] Unit tests for business logic
- [ ] Integration tests for data flow
- [ ] Component tests for UI
- [ ] Edge cases covered
- [ ] Error handling tested
- [ ] Async operations tested

**For bug fixes:**
- [ ] Test reproduces the bug
- [ ] Test passes after fix
- [ ] Related functionality still works
- [ ] No regressions

---

## Common Testing Mistakes

**1. Testing implementation details**
```typescript
// ❌ Bad - tests internal state
test("sets loading to true", () => {
  component.setState({ loading: true });
  expect(component.state.loading).toBe(true);
});

// ✅ Good - tests behavior
test("shows loading spinner while fetching", () => {
  const { getByTestId } = render(<Component />);
  expect(getByTestId("loading-spinner")).toBeTruthy();
});
```

**2. Not cleaning up**
```typescript
// ❌ Bad - state leaks between tests
let mockStore;
beforeAll(() => {
  mockStore = createMockStore();
});

// ✅ Good - fresh state each test
beforeEach(() => {
  mockStore = createMockStore();
});
```

**3. Not testing error cases**
```typescript
// ❌ Incomplete - only tests happy path
test("loads data", async () => {
  const data = await loadData();
  expect(data).toBeTruthy();
});

// ✅ Complete - tests both paths
test("loads data successfully", async () => {
  const data = await loadData();
  expect(data).toBeTruthy();
});

test("handles errors gracefully", async () => {
  mockAPI.loadData.mockRejectedValue(new Error("Network error"));
  await expect(loadData()).rejects.toThrow("Network error");
});
```

---

## Resources

**Testing:**
- Jest docs: https://jestjs.io/
- React Testing Library: https://testing-library.com/react
- React Native Testing Library: https://callstack.github.io/react-native-testing-library/

**Debugging:**
- React DevTools: https://react.dev/learn/react-developer-tools
- Chrome DevTools: https://developer.chrome.com/docs/devtools/
- Firebase Emulator: https://firebase.google.com/docs/emulator-suite

**Security:**
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- Firebase Security Rules: https://firebase.google.com/docs/rules

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Remember:** Good tests let you refactor fearlessly. Good debugging skills save hours.
