# Orbit Tech Stack Guide - Master Every Technology

**⏱️ Time to read:** 1-2 hours (reference guide - read sections as needed)
**🎯 Goal:** Deep understanding of every technology in Orbit's stack
**📅 Updated:** November 19, 2025
**✅ Status:** Current best practices (verified Nov 2025)

---

## Introduction: From React Developer to Full-Stack Engineer

You know React. You're comfortable with hooks, components, and state management. **Now it's time to level up.**

This guide will take you from frontend-focused to full-stack proficient. We'll bridge from what you know (React, JavaScript) to what Orbit uses (React Native, TypeScript, Firebase, Event Sourcing, and more).

🎯 **Remember:** Every expert was once a beginner. These technologies might seem intimidating, but they're all just tools. And you're about to learn how to wield them.

---

## Table of Contents

1. [TypeScript - JavaScript with Superpowers](#typescript)
2. [React Native - React for Mobile](#react-native)
3. [Expo - React Native Made Easy](#expo)
4. [Bun - The Fast Runtime](#bun)
5. [Firebase - Backend as a Service](#firebase)
6. [Event Sourcing - A Different Way to Think](#event-sourcing)
7. [Monorepos - Code Organization at Scale](#monorepos)
8. [Testing with Jest](#testing-with-jest)

---

## TypeScript - JavaScript with Superpowers

**✅ CURRENT:** Project uses TypeScript 5.3.3 (latest is 5.9+ as of Nov 2025)

### Why TypeScript Matters

You've probably written this in JavaScript:

```javascript
function calculateInterval(interval, outcome) {
  if (outcome === "remembered") {
    return interval * 2;
  }
  return 600000; // 10 minutes
}

// Wait... what type is interval? Number? String?
// What are valid outcomes? Typo "remebered" wouldn't be caught!
```

With TypeScript:

```typescript
type ReviewOutcome = "remembered" | "forgotten";

function calculateInterval(
  interval: number,
  outcome: ReviewOutcome
): number {
  if (outcome === "remembered") {
    return interval * 2;
  }
  return 600000;
}

// ✅ TypeScript catches typos at compile time
// ✅ Editor autocompletes "remembered" | "forgotten"
// ✅ You can't pass a string as interval
```

🧠 **Mental Model:** TypeScript is like having a really smart pair programmer who catches mistakes before you run the code.

### Key TypeScript Patterns in Orbit

#### 1. Branded Types (Type-Safe IDs)

**Problem:** IDs are just strings, easy to mix up:

```typescript
// JavaScript - no safety
const taskID = "abc123";
const userID = "xyz789";

function getTask(id) { ... }
getTask(userID); // Oops! Wrong ID, but no error
```

**Solution:** Branded types

```typescript
// TypeScript - compile-time safety
export type TaskID = string & { __taskIDOpaqueType: never };
export type UserID = string & { __userIDOpaqueType: never };

function getTask(id: TaskID): Task { ... }

const taskID: TaskID = "abc123" as TaskID;
const userID: UserID = "xyz789" as UserID;

getTask(userID); // ❌ Compile error! TypeScript catches it
getTask(taskID); // ✅ Works
```

**Where used:** [`packages/core/src/entities/task.ts`](../../packages/core/src/entities/task.ts#L46)

💡 **Aha Moment:** It's a compile-time-only check. At runtime, it's still just a string. But it prevents entire classes of bugs!

#### 2. Discriminated Unions (Type-Safe Polymorphism)

**The pattern:**

```typescript
type Event =
  | { type: "TaskIngested"; taskID: TaskID; spec: TaskSpec }
  | { type: "TaskReviewed"; taskID: TaskID; outcome: ReviewOutcome }
  | { type: "TaskDeleted"; taskID: TaskID };

function handleEvent(event: Event) {
  switch (event.type) {
    case "TaskIngested":
      // TypeScript KNOWS event.spec exists here!
      console.log(event.spec);
      break;
    case "TaskReviewed":
      // TypeScript KNOWS event.outcome exists here!
      console.log(event.outcome);
      break;
    case "TaskDeleted":
      // TypeScript KNOWS only taskID exists
      break;
  }
}
```

🌉 **Bridge from React:** Like Redux actions with TypeScript! The `type` field discriminates which properties exist.

**Where used:** [`packages/core/src/event.ts`](../../packages/core/src/event.ts)

#### 3. Utility Types

**TypeScript has built-in helpers:**

```typescript
// Make all properties optional
type PartialTask = Partial<Task>;

// Make all properties required
type RequiredTask = Required<Task>;

// Pick specific properties
type TaskPreview = Pick<Task, "id" | "spec">;

// Omit specific properties
type TaskWithoutMetadata = Omit<Task, "metadata">;

// Extract keys as union type
type TaskKeys = keyof Task; // "id" | "spec" | "componentStates" | ...
```

**Real example in Orbit:**

```typescript
// Test factory accepts partial overrides
function createTestTask(overrides?: Partial<Task>): Task {
  return {
    id: generateTaskID(),
    spec: { question: "Test?", answer: "Answer" },
    componentStates: {},
    provenance: null,
    isDeleted: false,
    metadata: {},
    ...overrides, // Spread the overrides
  };
}

// Usage
const task = createTestTask({ isDeleted: true });
```

### TypeScript Best Practices

**1. Avoid `any` - Use `unknown` instead**

```typescript
// ❌ Bad - defeats the purpose of TypeScript
function parseJSON(str: string): any {
  return JSON.parse(str);
}

// ✅ Good - forces you to check the type
function parseJSON(str: string): unknown {
  return JSON.parse(str);
}

const result = parseJSON('{"name": "Orbit"}');
// result.name // ❌ Error: Object is of type 'unknown'

// Must check first
if (typeof result === "object" && result !== null && "name" in result) {
  console.log(result.name); // ✅ Now TypeScript knows it's safe
}
```

**2. Use type guards**

```typescript
function isTaskIngestedEvent(event: Event): event is TaskIngestedEvent {
  return event.type === "TaskIngested";
}

// Usage
if (isTaskIngestedEvent(event)) {
  // TypeScript knows event is TaskIngestedEvent here
  console.log(event.spec);
}
```

**3. Leverage inference (don't over-annotate)**

```typescript
// ❌ Unnecessary - TypeScript can infer
const count: number = 5;
const message: string = "hello";

// ✅ Let TypeScript infer
const count = 5; // inferred as number
const message = "hello"; // inferred as string

// ✅ Do annotate function returns (for clarity and error catching)
function getCount(): number {
  return 5;
}
```

### Learning Resources

- **Official Handbook:** https://www.typescriptlang.org/docs/handbook/intro.html
- **TypeScript Deep Dive:** https://basarat.gitbook.io/typescript/
- **Playground:** https://www.typescriptlang.org/play (experiment with types!)

---

## React Native - React for Mobile

**✅ CURRENT:** Project uses React Native 0.74.3 (latest is 0.81 as of Nov 2025)

### The Big Idea

**React Native = React + Native Mobile APIs**

You write React components. React Native renders them as *actual native UI components* (not a web view!).

```jsx
// This React Native code...
<View style={styles.container}>
  <Text>Hello Mobile!</Text>
</View>

// Becomes native Swift on iOS:
// UIView with UILabel

// And native Kotlin on Android:
// ViewGroup with TextView
```

🧠 **Mental Model:** React Native is like React, but instead of rendering to DOM (`<div>`, `<span>`), it renders to native mobile components (`UIView`, `TextView`).

### Key Differences from React Web

| React Web | React Native | Why Different |
|-----------|-------------|---------------|
| `<div>` | `<View>` | No HTML in mobile |
| `<span>`, `<p>` | `<Text>` | All text must be in `<Text>` |
| `<input>` | `<TextInput>` | Native keyboard handling |
| `onClick` | `onPress` | Touch events, not mouse |
| CSS files | `StyleSheet.create()` | No CSS in mobile |
| `className` | `style` prop | Inline styles only |
| `<img>` | `<Image>` | Native image handling |
| `window.fetch` | `fetch` (but might need polyfill) | Platform differences |

### Styling: From CSS to StyleSheet

**React Web (what you know):**

```css
/* styles.css */
.container {
  display: flex;
  flex-direction: column;
  padding: 20px;
  background-color: #f5f5f5;
}

.title {
  font-size: 24px;
  font-weight: bold;
  color: #333;
}
```

```jsx
<div className="container">
  <h1 className="title">Hello</h1>
</div>
```

**React Native (what Orbit uses):**

```typescript
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flexDirection: 'column', // Note: column is default!
    padding: 20,
    backgroundColor: '#f5f5f5',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#333',
  },
});
```

```jsx
<View style={styles.container}>
  <Text style={styles.title}>Hello</Text>
</View>
```

**Key differences:**

1. **No CSS files** - everything in JavaScript
2. **camelCase properties** - `backgroundColor` not `background-color`
3. **No units** - numbers are points (dp on Android, pt on iOS)
4. **Flexbox by default** - all Views use flexbox
5. **No cascade** - styles don't inherit (except Text in Text)

💡 **Aha Moment:** React Native styling is actually *simpler* than CSS once you get used to it. No cascade, no specificity issues, no `!important` hacks!

### Flexbox: The Default Layout

**Every View uses flexbox automatically:**

```jsx
// Column layout (default)
<View style={{ flexDirection: 'column' }}>
  <Text>First (top)</Text>
  <Text>Second</Text>
  <Text>Third (bottom)</Text>
</View>

// Row layout
<View style={{ flexDirection: 'row' }}>
  <Text>First (left)</Text>
  <Text>Second</Text>
  <Text>Third (right)</Text>
</View>

// Spacing
<View style={{
  flexDirection: 'row',
  justifyContent: 'space-between', // horizontal spacing
  alignItems: 'center' // vertical alignment
}}>
  <Text>Left</Text>
  <Text>Right</Text>
</View>
```

🎯 **Remember:** In React Native, **flexDirection defaults to 'column'** (vertical). In web CSS, it defaults to 'row' (horizontal).

### Platform-Specific Code

**Method 1: Platform module**

```typescript
import { Platform } from 'react-native';

const styles = StyleSheet.create({
  container: {
    paddingTop: Platform.OS === 'ios' ? 20 : 0,
    // iOS has status bar, Android handles it differently
  },
  shadow: Platform.select({
    ios: {
      shadowColor: '#000',
      shadowOffset: { width: 0, height: 2 },
      shadowOpacity: 0.25,
      shadowRadius: 3.84,
    },
    android: {
      elevation: 5,
    },
  }),
});
```

**Method 2: Platform-specific files**

```
Button.tsx         # Shared code
Button.ios.tsx     # iOS-specific implementation
Button.android.tsx # Android-specific
Button.web.tsx     # Web-specific (when using Expo for web)
```

React Native's bundler automatically picks the right file!

### Common Gotchas

**1. All text must be in `<Text>`**

```jsx
// ❌ This breaks in React Native
<View>
  Hello World
</View>

// ✅ Wrap in Text
<View>
  <Text>Hello World</Text>
</View>
```

**2. No automatic scrolling**

```jsx
// ❌ Content taller than screen gets cut off
<View>
  {/* Lots of content */}
</View>

// ✅ Wrap in ScrollView
<ScrollView>
  {/* Lots of content - now scrollable! */}
</ScrollView>
```

**3. SafeArea on mobile**

```jsx
// ❌ Content hidden behind notch/home indicator
<View>
  <Text>Header</Text>
</View>

// ✅ Use SafeAreaView
<SafeAreaView>
  <Text>Header</Text>
</SafeAreaView>
```

### Real Example from Orbit

**Review button component:**

```typescript
// packages/ui/src/components/Button.tsx
import { Pressable, Text, StyleSheet } from 'react-native';

export function Button({ onPress, title }: {
  onPress: () => void;
  title: string;
}) {
  return (
    <Pressable
      style={({ pressed }) => [
        styles.button,
        pressed && styles.buttonPressed
      ]}
      onPress={onPress}
    >
      <Text style={styles.buttonText}>{title}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    backgroundColor: '#007AFF',
    paddingVertical: 12,
    paddingHorizontal: 24,
    borderRadius: 8,
  },
  buttonPressed: {
    opacity: 0.7, // Visual feedback when pressed
  },
  buttonText: {
    color: '#FFFFFF',
    fontSize: 16,
    fontWeight: '600',
    textAlign: 'center',
  },
});
```

**Where used:** [`packages/ui/src/components/`](../../packages/ui/src/components/)

### Learning Resources

- **Official Docs:** https://reactnative.dev/docs/getting-started
- **Learn the Basics:** https://reactnative.dev/docs/tutorial
- **React Native for React Developers:** https://reactnative.dev/docs/intro-react-native-components

---

## Expo - React Native Made Easy

**✅ CURRENT:** Project uses Expo SDK 51 (latest is SDK 53 as of Nov 2025)

### What is Expo?

Think of Expo as **Create React App for React Native**.

**Without Expo:**
- Install Xcode (50GB)
- Install Android Studio (30GB)
- Configure build tools
- Manage native dependencies
- Build manually for each platform

**With Expo:**
- `bun start` and you're running on your phone in seconds
- Pre-built native modules (camera, notifications, etc.)
- Over-the-air updates (update app without app store!)
- Build in the cloud (no Xcode/Android Studio needed)

🧠 **Mental Model:** Expo is to React Native what Next.js is to React - a framework that handles all the complicated stuff so you can focus on building.

### Key Expo Features Used in Orbit

#### 1. Expo Router (File-Based Routing)

**Like Next.js, but for mobile!**

```
packages/app/src/app/
├── index.tsx           → / (home screen)
├── settings.tsx        → /settings
├── (tabs)/
│   ├── _layout.tsx     → Tab navigation
│   ├── index.tsx       → Home tab
│   └── review.tsx      → Review tab
└── task/
    └── [id].tsx        → /task/123 (dynamic route)
```

**Navigation is simple:**

```typescript
import { Link, router } from 'expo-router';

// Declarative navigation
<Link href="/settings">Go to Settings</Link>

// Programmatic navigation
router.push('/task/123');
router.back();
```

🌉 **Bridge from React Router:** It's almost identical! `Link` component, programmatic `router`, etc.

#### 2. Expo Modules (Pre-Built Native Features)

**Want to use device features?**

```typescript
// Camera
import { Camera } from 'expo-camera';
const [permission, requestPermission] = Camera.useCameraPermissions();

// Notifications
import * as Notifications from 'expo-notifications';
await Notifications.scheduleNotificationAsync({...});

// File System
import * as FileSystem from 'expo-file-system';
await FileSystem.writeAsStringAsync(uri, content);

// And 50+ more modules!
```

**No native code needed** - Expo handles it all!

#### 3. Over-the-Air Updates

**Push updates without app store:**

```bash
# Build and publish update
expo publish

# Users get update next time they open app!
# No app store approval needed (for JavaScript changes)
```

⚠️ **Limitation:** Only JavaScript/assets update. Native code changes still need full rebuild.

### Expo vs Pure React Native

**Use Expo if:**
- ✅ Rapid development
- ✅ Don't need custom native modules
- ✅ Want easy builds
- ✅ Need OTA updates

**Use Pure React Native if:**
- Need very specific native modules
- Need maximum control
- Have native developers on team

**Orbit's choice:** Expo! Rapid iteration, easy deployment, covers all needed features.

### Learning Resources

- **Expo Docs:** https://docs.expo.dev/
- **Expo Router:** https://docs.expo.dev/router/introduction/
- **Expo Modules:** https://docs.expo.dev/versions/latest/

---

## Bun - The Fast Runtime

**✅ CURRENT:** Project uses Bun 1.3.2 (latest as of Nov 2025)

### Why Bun?

**npm install:** "Installing dependencies... ☕ Time for coffee"
**bun install:** "Done. ⚡"

Bun is **3-5x faster** than npm because it's written in Zig (low-level language) instead of JavaScript.

### What Bun Replaces

Bun is an **all-in-one** tool:

```bash
# Instead of npm + node + webpack + jest
npm install     → bun install
node script.js  → bun run script.js
npm run build   → bun run build
npm test        → bun test
```

One tool to rule them all!

### Key Features

**1. Lightning-fast package manager:**
```bash
time npm install  # ~45 seconds
time bun install  # ~8 seconds (5.6x faster!)
```

**2. Built-in TypeScript support:**
```bash
# No build step needed!
bun run script.ts  # Runs TypeScript directly
```

**3. Built-in test runner:**
```bash
bun test  # Jest-compatible, but faster
```

**4. Built-in bundler:**
```bash
bun build ./src/index.ts --outdir ./dist
```

### Using Bun in Orbit

**Install dependencies:**
```bash
bun install
```

**Run scripts:**
```bash
bun run build    # Runs "build" script from package.json
bun run test     # Runs tests
bun start        # Start dev server
```

**Run files directly:**
```bash
bun run packages/backend/src/script.ts
```

### When Bun Isn't Used

**React Native/Expo** still uses Metro bundler (not Bun's bundler) because React Native has special requirements.

But Bun still handles:
- Installing dependencies
- Running scripts
- Testing (where Jest is used)

---

## Firebase - Backend as a Service

**✅ CURRENT:** Project uses Firebase Admin SDK 12.0.0 (latest is 13.6.0 as of Nov 2025)

### The Big Picture: What is Firebase?

You're a frontend developer. You can build beautiful UIs. But what about:
- User authentication?
- Storing data?
- Sending emails?
- Push notifications?
- File uploads?

**Traditional approach:** Build a backend server (Express, Django, etc.), set up databases, manage infrastructure, handle scaling...

**Firebase approach:** Google provides all of this as a service. You just call their APIs.

🧠 **Mental Model:** Firebase is like AWS but *much* simpler. It's pre-configured, integrated, and designed for app developers (not DevOps engineers).

### Firebase Services Used in Orbit

#### 1. Cloud Functions (The Backend)

**What you know (Express server):**

```javascript
// Traditional server
const express = require('express');
const app = express();

app.post('/api/sync', (req, res) => {
  // Handle sync
  res.json({ success: true });
});

app.listen(3000);
// Now you need: hosting, scaling, monitoring, etc.
```

**Firebase Cloud Functions:**

```typescript
// packages/backend/src/firebaseFunctions/sync.ts
import * as functions from 'firebase-functions';

export const sync = functions.https.onRequest((req, res) => {
  // Handle sync
  res.json({ success: true });
});

// That's it! Firebase handles:
// - Hosting (automatic)
// - Scaling (automatic)
// - HTTPS (automatic)
// - Monitoring (built-in)
```

**Deploy:**
```bash
firebase deploy --only functions
```

**Access:**
```
https://us-central1-your-project.cloudfunctions.net/sync
```

💡 **Aha Moment:** You write the function. Google runs it. You don't manage servers, ever.

#### 2. Firestore (The Database)

**What you know (MongoDB/PostgreSQL):**

```javascript
// Set up database, connection pools, etc.
const db = await MongoClient.connect(url);
const users = db.collection('users');

// Query
const user = await users.findOne({ id: '123' });

// Update
await users.updateOne({ id: '123' }, { $set: { name: 'Alice' } });
```

**Firestore:**

```typescript
import * as admin from 'firebase-admin';

const db = admin.firestore();

// Query
const user = await db.collection('users').doc('123').get();

// Update
await db.collection('users').doc('123').update({ name: 'Alice' });
```

**Key differences:**
- **NoSQL** (document-based, like MongoDB)
- **Real-time** (subscribe to changes!)
- **Offline support** (works without internet)
- **Security rules** (declarative permissions)

**Real-time example:**

```typescript
// Subscribe to changes
db.collection('tasks')
  .where('dueDate', '<', Date.now())
  .onSnapshot((snapshot) => {
    // Called immediately AND whenever data changes!
    const dueTasks = snapshot.docs.map(doc => doc.data());
    updateUI(dueTasks);
  });
```

#### 3. Authentication

**What you know:**

```javascript
// Implement login, password hashing, session management, etc.
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');

app.post('/login', async (req, res) => {
  const { email, password } = req.body;
  const user = await db.users.findOne({ email });

  if (!user || !await bcrypt.compare(password, user.passwordHash)) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  const token = jwt.sign({ userId: user.id }, SECRET);
  res.json({ token });
});

// Plus: password resets, email verification, OAuth, 2FA, etc.
```

**Firebase Authentication:**

```typescript
// Client-side (in app)
import { getAuth, signInWithEmailAndPassword } from 'firebase/auth';

const auth = getAuth();
const user = await signInWithEmailAndPassword(auth, email, password);
// Done! User is authenticated.

// Backend automatically gets user info
export const myFunction = functions.https.onRequest((req, res) => {
  const user = req.user; // Automatically provided if authenticated!
});
```

**Firebase handles:**
- Password hashing
- Email verification
- Password resets
- OAuth (Google, Apple, etc.)
- Session management
- Token refresh
- Security

💡 **Aha Moment:** You get enterprise-grade authentication with ~10 lines of code.

#### 4. Cloud Storage (File Uploads)

```typescript
import * as admin from 'firebase-admin';

const bucket = admin.storage().bucket();

// Upload
const file = bucket.file('uploads/image.jpg');
await file.save(buffer);

// Get download URL
const [url] = await file.getSignedUrl({ action: 'read', expires: '03-01-2030' });
```

### Firebase Pros and Cons

**✅ Pros:**
- **Extremely fast development** - No backend setup
- **Auto-scaling** - Handles millions of users automatically
- **Real-time by default** - Live updates built-in
- **Generous free tier** - Start free, pay as you grow
- **Security rules** - Declarative access control

**⚠️ Cons:**
- **Vendor lock-in** - Tied to Google
- **NoSQL only** - No complex SQL queries
- **Costs can escalate** - Read/write pricing adds up
- **Less control** - Can't optimize database queries as much

**When to use Firebase:**
- ✅ Need to build fast
- ✅ Don't have backend expertise
- ✅ Want built-in real-time features
- ✅ Don't need complex queries

**When NOT to use:**
- ❌ Need complex SQL queries
- ❌ Need maximum control
- ❌ Very cost-sensitive at scale
- ❌ Don't want vendor lock-in

### Learning Resources

- **Firebase Docs:** https://firebase.google.com/docs
- **Cloud Functions:** https://firebase.google.com/docs/functions
- **Firestore:** https://firebase.google.com/docs/firestore
- **Authentication:** https://firebase.google.com/docs/auth

---

## Event Sourcing - A Different Way to Think

**This is the most mind-bending concept in Orbit. Take your time with this section.**

### Traditional Approach (What You Know)

**CRUD - Create, Read, Update, Delete:**

```typescript
// Update user's score
user.score = user.score + 10;
await db.users.update(user.id, { score: user.score });

// Later...
user.score = user.score - 5;
await db.users.update(user.id, { score: user.score });

// Database only knows current state:
// { id: "123", score: 5 }

// We lost history:
// - What was the score before?
// - When did it change?
// - Why did it change?
```

### Event Sourcing (What Orbit Does)

**Store events (facts), not state:**

```typescript
// Instead of updating state, we append events:
const events = [
  { type: "UserScored", userId: "123", points: 10, timestamp: t1 },
  { type: "UserPenalized", userId: "123", points: 5, timestamp: t2 },
];

// Current state is computed from events:
const currentScore = events.reduce((score, event) => {
  if (event.type === "UserScored") return score + event.points;
  if (event.type === "UserPenalized") return score - event.points;
  return score;
}, 0);
// Result: 5

// But we also have full history!
// - Score was 10 at t1
// - Then became 5 at t2
// - We know exactly what happened
```

🧠 **Mental Model:** Event sourcing is like Git for data:
- **CRUD** = Only seeing current file contents
- **Event Sourcing** = Full commit history (`git log`)

### Real Example from Orbit

**User reviews a task:**

```typescript
// ❌ CRUD approach (what we DON'T do):
task.lastReviewed = Date.now();
task.interval = task.interval * 2;
task.reviewCount++;
await db.tasks.update(task.id, task);

// ✅ Event sourcing approach (what we DO):
const event: TaskRepetitionEvent = {
  type: "TaskRepetition",
  id: generateEventID(),
  timestampMillis: Date.now(),
  taskID: task.id,
  outcome: "remembered",
};

await eventStore.ingestEvents([event]);

// State is computed by the event reducer:
function eventReducer(state: TaskState, event: TaskRepetitionEvent) {
  return {
    ...state,
    lastRepetitionTimestampMillis: event.timestampMillis,
    intervalMillis: state.intervalMillis * 2,
    // etc.
  };
}
```

**Where this happens:** [`packages/core/src/eventReducer.ts`](../../packages/core/src/eventReducer.ts)

### Why Event Sourcing?

**1. Complete audit trail:**
```typescript
// Answer any question about history:
// "How many tasks did user review on March 15th?"
// "What was the success rate last month?"
// "When was this task last reviewed?"

const reviewsOnDate = events.filter(e =>
  e.type === "TaskRepetition" &&
  isSameDay(e.timestampMillis, targetDate)
);
```

**2. Time travel debugging:**
```typescript
// Replay events to any point in time
const stateAt = events
  .filter(e => e.timestampMillis <= targetTimestamp)
  .reduce(eventReducer, initialState);

// "What was the state at 3pm yesterday?"
```

**3. Easy to add new features:**
```typescript
// Need to add a new metric?
// Just process existing events differently!

function calculateStreak(events: Event[]) {
  // Reprocess all events to compute streak
  // No database migration needed!
}
```

**4. Perfect for research:**
```typescript
// Orbit is a research platform
// Event sourcing gives complete data for analysis
// Example: "How does review timing affect retention?"

const retention = analyzeEvents(events, (e) => ({
  reviewTime: e.timestampMillis,
  outcome: e.outcome,
  previousInterval: getPreviousInterval(e),
}));
```

### Event Sourcing Patterns

**1. Events are immutable facts (past tense):**

```typescript
// ✅ Good event names (past tense, facts)
type TaskIngestedEvent = { type: "TaskIngested", ... };
type TaskReviewedEvent = { type: "TaskReviewed", ... };

// ❌ Bad event names (imperative, commands)
type IngestTaskEvent = { type: "IngestTask", ... };
type ReviewTaskCommand = { type: "ReviewTask", ... };
```

**2. Event reducers are pure functions:**

```typescript
// ✅ Pure function (no side effects)
function eventReducer(
  state: TaskState,
  event: Event
): TaskState {
  // Returns new state, doesn't mutate
  return { ...state, /* updates */ };
}

// ❌ Impure (side effects, mutations)
function eventReducer(state: TaskState, event: Event) {
  state.lastReview = event.timestamp; // Mutation!
  await db.save(state); // Side effect!
  return state;
}
```

**3. Current state is derived:**

```typescript
// State = reduce(events)
const currentState = events.reduce(eventReducer, initialState);

// Want state at a different time?
const pastState = events
  .filter(e => e.timestamp <= targetTime)
  .reduce(eventReducer, initialState);
```

### Trade-offs

**✅ Pros:**
- Complete history
- Time travel
- Easy analytics
- Retroactive features
- Great for research

**⚠️ Cons:**
- More complex than CRUD
- Storage grows (need archiving strategy)
- Eventual consistency
- Steeper learning curve

### Learning Resources

- **Martin Fowler:** https://martinfowler.com/eaaDev/EventSourcing.html
- **Event Sourcing Basics:** https://eventstore.com/blog/what-is-event-sourcing/
- **CQRS Journey:** https://docs.microsoft.com/en-us/previous-versions/msp-n-p/jj554200(v=pandp.10)

---

## Monorepos - Code Organization at Scale

**✅ CURRENT:** Orbit uses Bun workspaces (similar to npm/yarn workspaces)

### The Problem: Multi-Package Projects

**Scenario:** You're building Orbit. You need:
- Core logic (tasks, events, schedulers)
- Mobile app
- Backend services
- Web component
- Shared UI components

**Option 1: Multiple repos (the old way):**
```
github.com/orbit/core
github.com/orbit/app
github.com/orbit/backend
github.com/orbit/ui
github.com/orbit/web-component
```

**Problems:**
- ❌ Changes spanning packages = multiple PRs
- ❌ Version coordination nightmare
- ❌ Duplicate tooling config
- ❌ Hard to share code
- ❌ Integration testing difficult

**Option 2: One monorepo:**
```
github.com/orbit/orbit
├── packages/core
├── packages/app
├── packages/backend
├── packages/ui
└── packages/web-component
```

**Benefits:**
- ✅ Atomic commits across packages
- ✅ Shared tooling
- ✅ Easy code sharing
- ✅ Single version control

🧠 **Mental Model:** Monorepo is like having all your projects in one house instead of spread across different cities.

### How Bun Workspaces Work

**Root package.json:**
```json
{
  "workspaces": ["packages/*"],
  "devDependencies": {
    "typescript": "^5.3.3" // Shared across all packages
  }
}
```

**Package references:**
```json
// packages/app/package.json
{
  "dependencies": {
    "@withorbit/core": "0.0.1",  // Links to packages/core
    "@withorbit/ui": "0.0.1"     // Links to packages/ui
  }
}
```

**Magic:** When you import, it uses the local package:
```typescript
import { Task } from "@withorbit/core";
// Points to ../core/src, not npm!
```

### Monorepo Best Practices

**1. Clear package boundaries:**
```
packages/
├── core/           # No dependencies (pure logic)
├── api/            # Depends on: core
├── ui/             # Depends on: core
├── app/            # Depends on: everything
└── backend/        # Depends on: core, api
```

**2. Consistent tooling:**
```
packages/
├── .eslintrc.js    # Shared
├── .prettierrc.js  # Shared
├── tsconfig.base.json  # Shared
└── */
    └── tsconfig.json   # Extends base
```

**3. Efficient builds:**
```bash
# Only rebuild changed packages
bun run build --filter=changed

# Build specific package
cd packages/core && bun run build
```

### Who Uses Monorepos?

- **Google** - One repo for everything (literally!)
- **Facebook** - React, React Native, etc. in one repo
- **Vercel** - Next.js, Turbo, etc.
- **Babel** - All plugins in one repo
- **Jest** - All packages in one repo

You're learning the same approach used by major tech companies!

---

## Testing with Jest

**✅ CURRENT:** Orbit uses Jest 29.7.0 (latest as of Nov 2025)

### Why Test?

**Without tests:**
```typescript
// Change calculateInterval
function calculateInterval(interval: number, outcome: string) {
  return outcome === "remembered" ? interval * 2 : 600000;
}

// Deploy
// User reports: "My intervals are wrong!"
// Debug production
// Find bug
// Fix
// Deploy again
// Hope it works
```

**With tests:**
```typescript
function calculateInterval(interval: number, outcome: string) {
  return outcome === "remembered" ? interval * 2 : 600000;
}

test("doubles interval on success", () => {
  expect(calculateInterval(86400000, "remembered")).toBe(172800000);
});

// Run tests before deploying
// Test fails
// Fix immediately
// Run tests again
// All pass
// Deploy with confidence
```

🎯 **Remember:** Tests are your safety net. They catch bugs before users do.

### Test Structure (AAA Pattern)

```typescript
test("description of what should happen", () => {
  // Arrange - Set up test data
  const task = createTestTask();
  const interval = 86400000;

  // Act - Do the thing
  const result = calculateInterval(interval, "remembered");

  // Assert - Check the result
  expect(result).toBe(172800000);
});
```

### Real Example from Orbit

```typescript
// packages/core/src/__tests__/scheduler.test.ts
import { SpacedRepetitionScheduler } from "../schedulers/spacedRepetitionScheduler";

describe("SpacedRepetitionScheduler", () => {
  const scheduler = new SpacedRepetitionScheduler();

  describe("successful review", () => {
    it("doubles the interval", () => {
      // Arrange
      const currentInterval = 86400000; // 1 day

      // Act
      const newInterval = scheduler.calculateInterval(
        currentInterval,
        "remembered"
      );

      // Assert
      expect(newInterval).toBe(172800000); // 2 days
    });

    it("has minimum interval of 10 minutes", () => {
      const newInterval = scheduler.calculateInterval(0, "remembered");
      expect(newInterval).toBeGreaterThanOrEqual(600000);
    });
  });

  describe("failed review", () => {
    it("resets to minimum interval", () => {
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

**Where:** [`packages/core/src/__tests__/`](../../packages/core/src/__tests__/)

### Jest Matchers (Assertions)

```typescript
// Equality
expect(value).toBe(5); // Strict equality (===)
expect(value).toEqual({ a: 1 }); // Deep equality

// Truthiness
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();

// Numbers
expect(value).toBeGreaterThan(5);
expect(value).toBeLessThan(10);
expect(value).toBeCloseTo(0.3, 5); // Floating point

// Strings
expect(string).toMatch(/pattern/);
expect(string).toContain("substring");

// Arrays
expect(array).toContain(item);
expect(array).toHaveLength(3);

// Objects
expect(obj).toHaveProperty("key");
expect(obj).toMatchObject({ a: 1 }); // Partial match

// Exceptions
expect(() => throwError()).toThrow();
expect(() => throwError()).toThrow("error message");

// Async
await expect(promise).resolves.toBe(value);
await expect(promise).rejects.toThrow();
```

### Mocking

**Mock a function:**
```typescript
const mockCallback = jest.fn();

mockCallback("arg1", "arg2");

expect(mockCallback).toHaveBeenCalled();
expect(mockCallback).toHaveBeenCalledWith("arg1", "arg2");
expect(mockCallback).toHaveBeenCalledTimes(1);
```

**Mock a module:**
```typescript
jest.mock("@withorbit/api-client");

import { OrbitAPIClient } from "@withorbit/api-client";

// TypeScript knows this is a mock
const mockClient = OrbitAPIClient as jest.MockedClass<typeof OrbitAPIClient>;

mockClient.mockImplementation(() => ({
  uploadEvents: jest.fn().mockResolvedValue({ success: true }),
}));
```

**Mock return values:**
```typescript
const mock = jest.fn();

mock.mockReturnValue(42);
mock.mockResolvedValue(Promise.resolve(42));
mock.mockRejectedValue(new Error("Failed"));
```

### Best Practices

**1. One assertion per test (ideally):**
```typescript
// ✅ Good - focused test
test("doubles interval on success", () => {
  const result = calculateInterval(86400000, "remembered");
  expect(result).toBe(172800000);
});

test("resets interval on failure", () => {
  const result = calculateInterval(86400000, "forgotten");
  expect(result).toBe(600000);
});

// ❌ Avoid - testing multiple things
test("calculateInterval works", () => {
  expect(calculateInterval(86400000, "remembered")).toBe(172800000);
  expect(calculateInterval(86400000, "forgotten")).toBe(600000);
  expect(calculateInterval(0, "remembered")).toBeGreaterThan(0);
  // If one fails, which one? Hard to debug!
});
```

**2. Use descriptive test names:**
```typescript
// ✅ Good - describes behavior
test("doubles interval when user remembers", () => { ... });
test("resets interval when user forgets", () => { ... });

// ❌ Bad - vague
test("it works", () => { ... });
test("test 1", () => { ... });
```

**3. Test edge cases:**
```typescript
test("handles zero interval", () => { ... });
test("handles negative interval", () => { ... });
test("handles very large interval", () => { ... });
test("handles invalid outcome", () => { ... });
```

---

## Putting It All Together

You've learned **8 major technologies**. Here's how they work together in Orbit:

```
┌─────────────────────────────────────────────────────────┐
│ FRONTEND (React Native + Expo)                         │
│  - User presses "Remember" button                      │
│  - Component creates event                             │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│ CORE (TypeScript + Event Sourcing)                     │
│  - Event processed by reducer                          │
│  - Scheduler calculates next interval                  │
│  - New state computed                                  │
└─────────────────┬───────────────────────────────────────┘
                  │
             ┌────┴────┐
             ▼         ▼
┌──────────────┐  ┌──────────────┐
│ STORAGE      │  │ BACKEND      │
│ (IndexedDB/  │  │ (Firebase)   │
│  SQLite)     │  │              │
│              │  │ - Cloud      │
│ - Local      │  │   Functions  │
│   events     │  │ - Firestore  │
│   stored     │  │ - Auth       │
└──────────────┘  └──────────────┘
       │                 │
       └────────┬────────┘
                ▼
       ┌─────────────────┐
       │ MONOREPO (Bun)  │
       │  - All packages │
       │  - Fast builds  │
       │  - Tests (Jest) │
       └─────────────────┘
```

**You now understand:**
- ✅ TypeScript for type safety
- ✅ React Native for mobile
- ✅ Expo for rapid development
- ✅ Bun for fast builds
- ✅ Firebase for backend
- ✅ Event Sourcing for data
- ✅ Monorepos for organization
- ✅ Jest for testing

**You're not just a React developer anymore. You're a full-stack engineer.** 🚀

---

## Next Steps

**Now that you understand the stack:**

1. **Practice:** Try [EXERCISES.md](./EXERCISES.md)
2. **Explore:** Follow [CODE_TOURS.md](./CODE_TOURS.md)
3. **Build:** Make your [FIRST_CONTRIBUTION.md](./FIRST_CONTRIBUTIONS.md)

**Keep learning:**
- Read official docs for each technology
- Build a side project using these tools
- Join communities (Discord, Reddit, etc.)
- Teach others (best way to solidify learning!)

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**You've got this!** Every technology here is learnable. Take it one step at a time.
