# Orbit Developer Guide

**📅 Updated:** November 19, 2025
**🎯 Comprehensive reference for common development tasks**

---

## Table of Contents

1. [Data Flow](#data-flow)
2. [How-To Guides](#how-to-guides)
3. [React Native for React Developers](#react-native-for-react-developers)
4. [Testing](#testing)
5. [Debugging](#debugging)

---

## Data Flow

### User Review Flow

```
User taps "Remember"
    ↓
ReviewSession component (UI)
    ↓
ReviewSessionManager (business logic)
    ↓
SpacedRepetitionScheduler (calculate next interval)
    ↓
Create TaskRepetitionEvent
    ↓
EventReducer (event → new state)
    ↓
EventStore.ingestEvents([event])
    ↓
Platform Storage (IndexedDB/SQLite/Firestore)
    ↓
Sync to backend (if online)
    ↓
Update UI with next task
```

### Event Sourcing Flow

**Core principle:** All state changes are events. Current state is computed by reducing all events.

```typescript
// Events are facts
const events = [
  { type: "TaskIngested", taskID: "abc", spec: {...} },
  { type: "TaskReviewed", taskID: "abc", outcome: "remembered" },
  { type: "TaskReviewed", taskID: "abc", outcome: "forgotten" }
];

// State is computed
const currentState = events.reduce(eventReducer, initialState);
```

**Key files:**
- Events: [`packages/core/src/event.ts`](../../packages/core/src/event.ts)
- Reducer: [`packages/core/src/eventReducer.ts`](../../packages/core/src/eventReducer.ts)
- Stores: [`packages/store-*/`](../../packages/)

---

## How-To Guides

### Add a New Screen (React Native + Expo Router)

**1. Create the screen file:**
```bash
# Create in app directory (Expo Router uses file-based routing)
touch packages/app/src/app/my-new-screen.tsx
```

**2. Implement the component:**
```typescript
// packages/app/src/app/my-new-screen.tsx
import { View, Text } from "react-native";
import { useLocalSearchParams } from "expo-router";

export default function MyNewScreen() {
  const { id } = useLocalSearchParams();

  return (
    <View>
      <Text>My New Screen (ID: {id})</Text>
    </View>
  );
}
```

**3. Link to it:**
```typescript
import { Link } from "expo-router";

<Link href="/my-new-screen?id=123">Go to new screen</Link>
```

**File-based routing:**
- `app/index.tsx` → `/`
- `app/settings.tsx` → `/settings`
- `app/task/[id].tsx` → `/task/123` (dynamic)

### Add a New Event Type

**1. Define the event:**
```typescript
// packages/core/src/event.ts

export interface MyNewEvent extends EventBase<EventType.MyNew> {
  taskID: TaskID;
  someData: string;
}

export enum EventType {
  // ... existing
  MyNew = "myNew",
}

export type Event =
  | TaskIngestedEvent
  | MyNewEvent  // Add here
  | ...
```

**2. Handle in reducer:**
```typescript
// packages/core/src/eventReducer.ts

case EventType.MyNew:
  return {
    ...state,
    // Update state based on event
  };
```

**3. Create the event:**
```typescript
const event: MyNewEvent = {
  type: EventType.MyNew,
  id: generateEventID(),
  timestampMillis: Date.now(),
  taskID: task.id,
  someData: "value"
};

await eventStore.ingestEvents([event]);
```

### Add a Firebase Cloud Function

**1. Create function file:**
```typescript
// packages/backend/src/firebaseFunctions/myFunction.ts
import * as functions from "firebase-functions";

export const myFunction = functions.https.onRequest(async (req, res) => {
  try {
    // Your logic here
    const result = await doSomething();

    res.status(200).json({ success: true, result });
  } catch (error) {
    console.error("Error in myFunction:", error);
    res.status(500).json({ error: error.message });
  }
});
```

**2. Export from index:**
```typescript
// packages/backend/src/index.ts
export { myFunction } from "./firebaseFunctions/myFunction";
```

**3. Deploy:**
```bash
cd packages/backend
bun run deploy
```

**4. Test locally:**
```bash
bun run dev  # Start emulators
# Visit http://localhost:5001/your-project/us-central1/myFunction
```

### Add a UI Component

**1. Create component:**
```typescript
// packages/ui/src/components/MyComponent.tsx
import { View, Text, StyleSheet } from "react-native";

export function MyComponent({ title }: { title: string }) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>{title}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 16,
    backgroundColor: "#f5f5f5",
  },
  title: {
    fontSize: 18,
    fontWeight: "bold",
  },
});
```

**2. Add Storybook story (optional):**
```typescript
// packages/ui/src/components/MyComponent.stories.tsx
import { MyComponent } from "./MyComponent";

export default {
  title: "Components/MyComponent",
  component: MyComponent,
};

export const Default = () => <MyComponent title="Hello" />;
export const LongTitle = () => <MyComponent title="Very Long Title Here" />;
```

**3. Export from ui package:**
```typescript
// packages/ui/src/index.ts
export { MyComponent } from "./components/MyComponent";
```

**4. Use in app:**
```typescript
import { MyComponent } from "@withorbit/ui";

<MyComponent title="Welcome" />
```

---

## React Native for React Developers

### Key Differences

| React Web | React Native |
|-----------|-------------|
| `<div>` | `<View>` |
| `<span>`, `<p>` | `<Text>` |
| `<input>` | `<TextInput>` |
| `<button>` | `<Button>` or `<Pressable>` |
| `onClick` | `onPress` |
| CSS files | `StyleSheet.create()` |
| `className` | `style` prop |

### Styling

**React Web:**
```jsx
<div className="container">
  <p className="title">Hello</p>
</div>

// styles.css
.container { padding: 20px; }
.title { font-size: 18px; }
```

**React Native:**
```jsx
<View style={styles.container}>
  <Text style={styles.title}>Hello</Text>
</View>

const styles = StyleSheet.create({
  container: { padding: 20 },
  title: { fontSize: 18 }
});
```

**No CSS!** Everything in JavaScript objects.

### Flexbox by Default

```typescript
// All Views use flexbox by default
<View style={{ flexDirection: 'row', justifyContent: 'space-between' }}>
  <Text>Left</Text>
  <Text>Right</Text>
</View>
```

**Main differences:**
- `flexDirection: 'column'` is default (not 'row')
- No CSS Grid
- No floats or positioning (mostly)

### Platform-Specific Code

**Method 1: Platform module**
```typescript
import { Platform } from 'react-native';

const styles = StyleSheet.create({
  container: {
    padding: Platform.OS === 'ios' ? 20 : 16,
  }
});
```

**Method 2: Platform-specific files**
```
Button.tsx          # Shared
Button.ios.tsx      # iOS only
Button.android.tsx  # Android only
Button.web.tsx      # Web only
Button.native.tsx   # iOS + Android (not web)
```

### Navigation

**React web:**
```jsx
import { Link } from 'react-router-dom';
<Link to="/settings">Settings</Link>
```

**React Native (Expo Router):**
```jsx
import { Link } from 'expo-router';
<Link href="/settings">Settings</Link>
```

Very similar! Expo Router is inspired by Next.js.

### Images

```typescript
// Local images
import logo from './assets/logo.png';
<Image source={logo} style={{ width: 100, height: 100 }} />

// Remote images
<Image
  source={{ uri: 'https://example.com/image.png' }}
  style={{ width: 100, height: 100 }}
/>
```

**Note:** Must specify width and height (no auto-sizing).

### ScrollView

```typescript
import { ScrollView } from 'react-native';

<ScrollView>
  {/* Content here - can be taller than screen */}
</ScrollView>
```

**No automatic scrolling!** Wrap long content in `<ScrollView>`.

### SafeAreaView (Mobile)

```typescript
import { SafeAreaView } from 'react-native';

<SafeAreaView>
  {/* Content avoids notches and status bar */}
</SafeAreaView>
```

**Always wrap root content on mobile!**

---

## Testing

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

# Single file
bun test scheduler.test.ts
```

### Writing Tests

**Unit test structure:**
```typescript
import { describe, it, expect } from '@jest/globals';

describe('calculateInterval', () => {
  it('doubles interval on success', () => {
    // Arrange
    const interval = 86400000; // 1 day

    // Act
    const result = calculateInterval(interval, 'remembered');

    // Assert
    expect(result).toBe(172800000); // 2 days
  });

  it('resets interval on failure', () => {
    const interval = 86400000;
    const result = calculateInterval(interval, 'forgotten');
    expect(result).toBe(600000); // 10 minutes
  });
});
```

### Mocking

**Mock a module:**
```typescript
jest.mock('@withorbit/api-client', () => ({
  OrbitAPIClient: jest.fn(() => ({
    uploadEvents: jest.fn().mockResolvedValue({ success: true }),
  })),
}));
```

**Mock Firebase:**
```typescript
jest.mock('firebase-admin', () => ({
  firestore: () => ({
    collection: jest.fn(),
    // ...
  }),
}));
```

### React Native Testing

```typescript
import { render, fireEvent } from '@testing-library/react-native';

test('button press calls handler', () => {
  const handlePress = jest.fn();

  const { getByText } = render(
    <Button onPress={handlePress}>Click me</Button>
  );

  fireEvent.press(getByText('Click me'));

  expect(handlePress).toHaveBeenCalledTimes(1);
});
```

---

## Debugging

### React Native Debugger

**Method 1: Expo Dev Tools**
```bash
cd packages/app
bun start
# Press 'j' to open debugger
```

Opens Chrome DevTools - set breakpoints, inspect state.

**Method 2: Console Logs**
```typescript
console.log('Task:', task);
console.log('Interval:', newInterval);
```

Appears in terminal where you ran `bun start`.

**Method 3: React Native Debugger App**
Download: https://github.com/jhen0409/react-native-debugger

Combines Chrome DevTools + React DevTools + Redux DevTools.

### Backend Debugging

**Firebase emulator:**
```bash
cd packages/backend
bun run dev
```

Visit http://localhost:4000 for Firebase emulator UI:
- View Firestore data
- See function logs
- Trigger functions manually

**Console logs:**
```typescript
export const myFunction = functions.https.onRequest((req, res) => {
  console.log('Request body:', req.body);  // Shows in terminal
  // ...
});
```

### TypeScript Errors

**"Cannot find module '@withorbit/core'"**

**Fix:**
```bash
bun run build  # Build all packages
```

**"Type 'X' is not assignable to type 'Y'"**

**Debug:**
1. Hover over the variable in VS Code - see what type TS inferred
2. Check the expected type
3. Add explicit type annotation to see where mismatch is
4. Use `as` cast if you're sure it's correct

**Example:**
```typescript
const taskID = "abc123";  // Type: string
// Error: string not assignable to TaskID

// Fix:
const taskID = "abc123" as TaskID;  // Type: TaskID
// Or:
const taskID: TaskID = "abc123" as TaskID;
```

### Network Debugging

**Inspect API calls:**

**Web:**
- Open browser DevTools
- Network tab
- Filter by XHR/Fetch

**React Native:**
- Use React Native Debugger
- Network tab shows all requests

**Mock API responses:**
```typescript
// For testing
global.fetch = jest.fn(() =>
  Promise.resolve({
    json: () => Promise.resolve({ success: true }),
  })
);
```

### Performance Profiling

**React DevTools Profiler:**
1. Install React DevTools browser extension
2. Open React tab in DevTools
3. Click "Profiler" tab
4. Record interaction
5. See which components re-render

**React Native:**
- Use "Performance Monitor" in Expo dev menu
- Shows FPS, JS thread usage, memory

**Bundle size analysis:**
```bash
cd packages/app
bun run analyze:web
```

Opens source map explorer showing what's in your bundle.

---

## Quick Reference

### Common Commands

```bash
# Setup
bun install
bun run build

# Development
bun run watch                    # Watch all packages
cd packages/app && bun start     # Start mobile app
cd packages/backend && bun run dev  # Start backend emulators
cd packages/ui && bun run storybook  # Start Storybook

# Testing
bun run test                     # All tests
bun test --watch                 # Watch mode
bun run test:unit                # Unit tests only

# Code Quality
bun run lint                     # Check code style
bun run lint:fix                 # Auto-fix issues
bun run checkall                 # Build + lint + test

# Deployment
cd packages/backend && bun run deploy  # Deploy functions
```

### Important File Locations

```
packages/core/src/entities/task.ts           # Task types
packages/core/src/event.ts                   # Event types
packages/core/src/eventReducer.ts            # Event → state
packages/core/src/schedulers/                # Scheduling algorithms
packages/ui/src/components/                  # UI components
packages/app/src/app/                        # App screens (Expo Router)
packages/backend/src/firebaseFunctions/      # Cloud Functions
```

### Getting Unstuck

1. **Build errors:** `bun run build` to see TypeScript errors
2. **Runtime errors:** Check console logs
3. **Test failures:** Read the error message carefully
4. **Network issues:** Check Firebase emulators are running
5. **Weird behavior:** Try `bun start --clear` to clear cache

**Still stuck?** See [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md) (if exists) or [FAQ.md](./FAQ.md)

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Purpose:** Quick reference for common development tasks
