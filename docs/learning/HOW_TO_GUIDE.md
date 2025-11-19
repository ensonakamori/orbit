# How-To Guide - Recipes for Common Tasks

**⏱️ Time:** Reference guide (consult as needed)
**🎯 Goal:** Step-by-step recipes for common development tasks
**📅 Updated:** November 19, 2025
**🧑‍🍳 Format:** Cookbook-style recipes - copy, paste, adapt!

---

## Introduction

This guide provides practical, step-by-step instructions for common development tasks. Each recipe is complete and ready to use.

**Format:**
- 🎯 **Goal:** What you'll accomplish
- 📋 **Prerequisites:** What you need first
- 🔨 **Steps:** Detailed instructions
- ✅ **Verify:** How to confirm it worked
- 💡 **Tips:** Helpful hints

---

## Table of Contents

### Frontend
1. [Add a New Screen (Expo Router)](#add-a-new-screen)
2. [Add a UI Component](#add-a-ui-component)
3. [Implement Dark Mode](#implement-dark-mode)
4. [Add Platform-Specific Code](#add-platform-specific-code)
5. [Optimize Performance](#optimize-performance)

### Backend
6. [Add a Firebase Cloud Function](#add-a-firebase-cloud-function)
7. [Add a REST API Endpoint](#add-a-rest-api-endpoint)
8. [Query Firestore](#query-firestore)
9. [Send an Email](#send-an-email)
10. [Schedule a Background Job](#schedule-a-background-job)

### Core
11. [Add a New Event Type](#add-a-new-event-type)
12. [Modify the Scheduler Algorithm](#modify-the-scheduler-algorithm)
13. [Add a New Task Type](#add-a-new-task-type)
14. [Add Custom Metadata](#add-custom-metadata)

### Testing & Debugging
15. [Write a Unit Test](#write-a-unit-test)
16. [Write an Integration Test](#write-an-integration-test)
17. [Debug a Mobile App Issue](#debug-a-mobile-app-issue)
18. [Profile Performance](#profile-performance)

### Deployment
19. [Deploy Backend Changes](#deploy-backend-changes)
20. [Deploy a Mobile App Build](#deploy-a-mobile-app-build)

---

## Frontend Recipes

### Add a New Screen

🎯 **Goal:** Create a new screen in the mobile app using Expo Router

📋 **Prerequisites:**
- App running locally (`cd packages/app && bun start`)
- Understanding of React basics

🔨 **Steps:**

**1. Create the screen file:**

```bash
# For a simple route
touch packages/app/src/app/my-feature.tsx

# For a dynamic route (with parameter)
touch packages/app/src/app/task/[id].tsx

# For a route group (shared layout)
mkdir packages/app/src/app/(tabs)
touch packages/app/src/app/(tabs)/my-tab.tsx
```

**2. Implement the component:**

```typescript
// packages/app/src/app/my-feature.tsx
import { View, Text, StyleSheet } from "react-native";
import { useLocalSearchParams, useRouter } from "expo-router";

export default function MyFeatureScreen() {
  const router = useRouter();
  const params = useLocalSearchParams();

  return (
    <View style={styles.container}>
      <Text style={styles.title}>My Feature</Text>
      <Text>Parameter: {params.id}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
  },
  title: {
    fontSize: 24,
    fontWeight: "bold",
  },
});
```

**3. Add navigation to the screen:**

```typescript
// From another component
import { Link } from "expo-router";

<Link href="/my-feature">Go to My Feature</Link>

// Or programmatically
import { useRouter } from "expo-router";

const router = useRouter();
router.push("/my-feature");
```

**4. Add a layout (optional):**

```typescript
// packages/app/src/app/my-feature/_layout.tsx
import { Stack } from "expo-router";

export default function MyFeatureLayout() {
  return (
    <Stack
      screenOptions={{
        headerShown: true,
        title: "My Feature",
      }}
    />
  );
}
```

✅ **Verify:**
- Navigate to `/my-feature` in the app
- Screen renders correctly
- Navigation works

💡 **Tips:**
- File-based routing: `app/foo/bar.tsx` → `/foo/bar`
- Dynamic routes: `app/user/[id].tsx` → `/user/123`
- Layouts: `app/foo/_layout.tsx` wraps all routes in `app/foo/`

---

### Add a UI Component

🎯 **Goal:** Create a reusable UI component

📋 **Prerequisites:**
- Understanding of React Native components
- Familiarity with StyleSheet API

🔨 **Steps:**

**1. Create component file:**

```bash
touch packages/ui/src/components/MyButton.tsx
```

**2. Implement the component:**

```typescript
// packages/ui/src/components/MyButton.tsx
import { Pressable, Text, StyleSheet, ViewStyle } from "react-native";

export interface MyButtonProps {
  title: string;
  onPress: () => void;
  variant?: "primary" | "secondary";
  disabled?: boolean;
  style?: ViewStyle;
}

export function MyButton({
  title,
  onPress,
  variant = "primary",
  disabled = false,
  style,
}: MyButtonProps) {
  return (
    <Pressable
      style={[
        styles.button,
        variant === "primary" ? styles.primary : styles.secondary,
        disabled && styles.disabled,
        style,
      ]}
      onPress={onPress}
      disabled={disabled}
    >
      <Text style={styles.text}>{title}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    padding: 12,
    borderRadius: 8,
    alignItems: "center",
  },
  primary: {
    backgroundColor: "#007AFF",
  },
  secondary: {
    backgroundColor: "#8E8E93",
  },
  disabled: {
    opacity: 0.5,
  },
  text: {
    color: "white",
    fontSize: 16,
    fontWeight: "600",
  },
});
```

**3. Export from package:**

```typescript
// packages/ui/src/index.ts
export { MyButton } from "./components/MyButton";
export type { MyButtonProps } from "./components/MyButton";
```

**4. Use in app:**

```typescript
// packages/app/src/app/some-screen.tsx
import { MyButton } from "@withorbit/ui";

export default function SomeScreen() {
  return (
    <MyButton
      title="Click Me"
      onPress={() => console.log("Clicked!")}
      variant="primary"
    />
  );
}
```

**5. Add Storybook story (optional):**

```typescript
// packages/ui/src/components/MyButton.stories.tsx
import { MyButton } from "./MyButton";

export default {
  title: "Components/MyButton",
  component: MyButton,
};

export const Primary = () => (
  <MyButton title="Primary Button" onPress={() => {}} variant="primary" />
);

export const Secondary = () => (
  <MyButton title="Secondary Button" onPress={() => {}} variant="secondary" />
);

export const Disabled = () => (
  <MyButton title="Disabled Button" onPress={() => {}} disabled />
);
```

✅ **Verify:**
- Component renders correctly
- Props work as expected
- Storybook shows all variants (if added)

💡 **Tips:**
- Use `StyleSheet.create()` for performance
- Support both controlled and uncontrolled variants
- Export TypeScript types alongside components
- Test on both iOS and Android

---

### Implement Dark Mode

🎯 **Goal:** Add dark mode support to the app

📋 **Prerequisites:**
- Understanding of React Context
- Familiarity with React Native StyleSheet

🔨 **Steps:**

**1. Create theme context:**

```typescript
// packages/app/src/theme/ThemeContext.tsx
import React, { createContext, useContext, useState, ReactNode } from "react";
import { useColorScheme } from "react-native";

type Theme = "light" | "dark" | "auto";

interface ThemeContextValue {
  theme: Theme;
  setTheme: (theme: Theme) => void;
  isDark: boolean;
  colors: ColorScheme;
}

interface ColorScheme {
  background: string;
  foreground: string;
  primary: string;
  secondary: string;
  border: string;
}

const lightColors: ColorScheme = {
  background: "#FFFFFF",
  foreground: "#000000",
  primary: "#007AFF",
  secondary: "#8E8E93",
  border: "#C6C6C8",
};

const darkColors: ColorScheme = {
  background: "#000000",
  foreground: "#FFFFFF",
  primary: "#0A84FF",
  secondary: "#98989D",
  border: "#38383A",
};

const ThemeContext = createContext<ThemeContextValue | null>(null);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>("auto");
  const systemColorScheme = useColorScheme();

  const isDark =
    theme === "dark" || (theme === "auto" && systemColorScheme === "dark");

  const colors = isDark ? darkColors : lightColors;

  return (
    <ThemeContext.Provider value={{ theme, setTheme, isDark, colors }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error("useTheme must be used within ThemeProvider");
  }
  return context;
}
```

**2. Wrap app with provider:**

```typescript
// packages/app/src/app/_layout.tsx
import { ThemeProvider } from "../theme/ThemeContext";

export default function RootLayout() {
  return (
    <ThemeProvider>
      <Stack />
    </ThemeProvider>
  );
}
```

**3. Use theme in components:**

```typescript
// packages/app/src/app/index.tsx
import { View, Text, StyleSheet } from "react-native";
import { useTheme } from "../theme/ThemeContext";

export default function HomeScreen() {
  const { colors, isDark } = useTheme();

  return (
    <View style={[styles.container, { backgroundColor: colors.background }]}>
      <Text style={[styles.text, { color: colors.foreground }]}>
        Current theme: {isDark ? "Dark" : "Light"}
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
  },
  text: {
    fontSize: 18,
  },
});
```

**4. Add theme selector:**

```typescript
// packages/app/src/components/ThemeSelector.tsx
import { View, Text, Pressable, StyleSheet } from "react-native";
import { useTheme } from "../theme/ThemeContext";

export function ThemeSelector() {
  const { theme, setTheme, colors } = useTheme();

  return (
    <View style={styles.container}>
      {(["light", "dark", "auto"] as const).map((option) => (
        <Pressable
          key={option}
          style={[
            styles.option,
            {
              backgroundColor:
                theme === option ? colors.primary : colors.background,
              borderColor: colors.border,
            },
          ]}
          onPress={() => setTheme(option)}
        >
          <Text
            style={[
              styles.optionText,
              {
                color: theme === option ? "white" : colors.foreground,
              },
            ]}
          >
            {option.charAt(0).toUpperCase() + option.slice(1)}
          </Text>
        </Pressable>
      ))}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flexDirection: "row",
    gap: 8,
  },
  option: {
    padding: 12,
    borderRadius: 8,
    borderWidth: 1,
  },
  optionText: {
    fontSize: 14,
    fontWeight: "600",
  },
});
```

✅ **Verify:**
- Toggle between light/dark/auto modes
- Colors update throughout app
- System appearance respected in "auto" mode

💡 **Tips:**
- Use semantic color names (`foreground`, not `textColor`)
- Test all screens in both modes
- Consider animated transitions between themes
- Persist theme preference to storage

---

### Add Platform-Specific Code

🎯 **Goal:** Implement different behavior for iOS, Android, and web

📋 **Prerequisites:**
- Understanding of React Native Platform module

🔨 **Steps:**

**Method 1: Platform module**

```typescript
import { Platform, StyleSheet } from "react-native";

const styles = StyleSheet.create({
  container: {
    padding: Platform.select({
      ios: 16,
      android: 12,
      web: 20,
    }),
    // Or with fallback
    marginTop: Platform.OS === "ios" ? 20 : 0,
  },
});

// In component
function MyComponent() {
  return (
    <View>
      {Platform.OS === "web" && <Text>Only on web</Text>}
      {Platform.OS !== "web" && <Text>On mobile</Text>}
    </View>
  );
}
```

**Method 2: Platform-specific files**

```bash
# Create platform-specific implementations
touch packages/ui/src/components/Button.tsx        # Shared
touch packages/ui/src/components/Button.ios.tsx    # iOS only
touch packages/ui/src/components/Button.android.tsx # Android only
touch packages/ui/src/components/Button.web.tsx    # Web only
touch packages/ui/src/components/Button.native.tsx # iOS + Android (not web)
```

```typescript
// packages/ui/src/components/Button.web.tsx
export function Button({ title, onPress }: ButtonProps) {
  return <button onClick={onPress}>{title}</button>;
}

// packages/ui/src/components/Button.native.tsx
import { Pressable, Text } from "react-native";

export function Button({ title, onPress }: ButtonProps) {
  return (
    <Pressable onPress={onPress}>
      <Text>{title}</Text>
    </Pressable>
  );
}

// Usage (React Native automatically picks the right file)
import { Button } from "@withorbit/ui";  // Gets .web.tsx on web, .native.tsx on mobile
```

**Method 3: Conditional imports**

```typescript
import { Platform } from "react-native";

let Analytics;
if (Platform.OS === "web") {
  Analytics = require("./analytics.web").default;
} else {
  Analytics = require("./analytics.native").default;
}

export default Analytics;
```

✅ **Verify:**
- Code works on all platforms
- No platform-specific code leaks to wrong platform
- Bundle size optimized (unused platform code tree-shaken)

💡 **Tips:**
- Prefer file-based separation for large differences
- Use Platform module for small differences
- Test on all target platforms
- Use TypeScript to ensure consistent interfaces

---

### Optimize Performance

🎯 **Goal:** Improve app performance and reduce re-renders

📋 **Prerequisites:**
- React DevTools installed
- Understanding of React rendering

🔨 **Steps:**

**1. Memoize expensive computations:**

```typescript
import { useMemo } from "react";

function ReviewQueue({ tasks }: { tasks: Task[] }) {
  // ❌ Bad: Recalculates on every render
  const dueTasks = tasks.filter(t => t.isDue());

  // ✅ Good: Only recalculates when tasks change
  const dueTasks = useMemo(
    () => tasks.filter(t => t.isDue()),
    [tasks]
  );

  return <TaskList tasks={dueTasks} />;
}
```

**2. Memoize components:**

```typescript
import { memo } from "react";

// ❌ Bad: Re-renders even if props haven't changed
function TaskCard({ task }: { task: Task }) {
  return <View>...</View>;
}

// ✅ Good: Only re-renders if task changes
const TaskCard = memo(function TaskCard({ task }: { task: Task }) {
  return <View>...</View>;
});
```

**3. Use useCallback for event handlers:**

```typescript
import { useCallback } from "react";

function ReviewArea({ onReview }: { onReview: (outcome: string) => void }) {
  // ❌ Bad: Creates new function on every render
  const handlePress = () => {
    onReview("remembered");
  };

  // ✅ Good: Reuses same function
  const handlePress = useCallback(() => {
    onReview("remembered");
  }, [onReview]);

  return <Button onPress={handlePress} />;
}
```

**4. Virtualize long lists:**

```typescript
import { FlatList } from "react-native";

// ❌ Bad: Renders all items (slow for 1000+ items)
function TaskList({ tasks }: { tasks: Task[] }) {
  return (
    <ScrollView>
      {tasks.map(task => <TaskCard key={task.id} task={task} />)}
    </ScrollView>
  );
}

// ✅ Good: Only renders visible items
function TaskList({ tasks }: { tasks: Task[] }) {
  const renderItem = useCallback(
    ({ item }: { item: Task }) => <TaskCard task={item} />,
    []
  );

  return (
    <FlatList
      data={tasks}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
      removeClippedSubviews={true}
      maxToRenderPerBatch={10}
      windowSize={5}
    />
  );
}
```

**5. Avoid anonymous functions in props:**

```typescript
// ❌ Bad: Creates new function on every render
<Button onPress={() => handlePress(task.id)} />

// ✅ Good: Bind in useCallback
const handlePressTask = useCallback(() => {
  handlePress(task.id);
}, [task.id, handlePress]);

<Button onPress={handlePressTask} />
```

**6. Use React DevTools Profiler:**

```typescript
// Wrap component to profile
import { Profiler } from "react";

function onRenderCallback(
  id: string,
  phase: "mount" | "update",
  actualDuration: number,
) {
  console.log(`${id} (${phase}) took ${actualDuration}ms`);
}

<Profiler id="ReviewArea" onRender={onRenderCallback}>
  <ReviewArea />
</Profiler>
```

✅ **Verify:**
- Use React DevTools → Profiler
- Record interaction
- Check for unnecessary re-renders
- Measure before/after

💡 **Tips:**
- Profile before optimizing
- Don't over-optimize (premature optimization is the root of all evil)
- Use memo/useCallback sparingly (they have overhead too)
- Focus on components that render frequently

---

## Backend Recipes

### Add a Firebase Cloud Function

🎯 **Goal:** Create a new serverless function

📋 **Prerequisites:**
- Firebase CLI installed
- Understanding of TypeScript

🔨 **Steps:**

**1. Create function file:**

```bash
touch packages/backend/src/firebaseFunctions/myFunction.ts
```

**2. Implement the function:**

```typescript
// packages/backend/src/firebaseFunctions/myFunction.ts
import functions from "firebase-functions";

export const myFunction = functions.https.onRequest(async (req, res) => {
  try {
    // Your logic here
    const result = await doSomething();

    res.status(200).json({ success: true, result });
  } catch (error) {
    console.error("Error in myFunction:", error);
    res.status(500).json({ error: "Internal server error" });
  }
});
```

**3. Export from index:**

```typescript
// packages/backend/src/index.ts
export { myFunction } from "./firebaseFunctions/myFunction.js";
```

**4. Test locally:**

```bash
cd packages/backend
bun run dev  # Start emulators
```

Visit: `http://localhost:5001/your-project/us-central1/myFunction`

**5. Deploy:**

```bash
bun run build
bun run deploy
```

✅ **Verify:**
- Function appears in Firebase Console
- HTTP request returns expected response
- Logs visible in Firebase Console

💡 **Tips:**
- Always wrap in try/catch
- Log errors (they appear in Firebase Console)
- Set memory/timeout for resource-intensive functions:
  ```typescript
  functions.runWith({ memory: "1GB", timeoutSeconds: 300 })
  ```

---

### Add a REST API Endpoint

🎯 **Goal:** Add a new endpoint to the REST API

📋 **Prerequisites:**
- Understanding of Express.js
- Familiarity with TypeScript

🔨 **Steps:**

**1. Define API spec:**

```typescript
// packages/api/src/orbitAPI.ts

// Add to OrbitAPI.Spec interface
export namespace OrbitAPI {
  export interface Spec extends API.Spec {
    // ... existing endpoints

    "/myEndpoint": {
      POST: {
        request: {
          data: string;
        };
        response: {
          result: number;
        };
      };
    };
  }
}
```

**2. Create route handler:**

```bash
touch packages/backend/src/api/myEndpoint.ts
```

```typescript
// packages/backend/src/api/myEndpoint.ts
import { OrbitAPIRoute } from "@withorbit/api";
import { authenticateRequest } from "./util/authenticateRequest.js";

export const myEndpoint: OrbitAPIRoute<"/myEndpoint", "POST"> = async (
  request,
  response,
) => {
  // 1. Authenticate
  const auth = await authenticateRequest(request);
  if (!auth) {
    return response.status(401).json({ error: "Unauthorized" });
  }

  // 2. Get request data
  const { data } = request.body;

  // 3. Process
  const result = await processData(data);

  // 4. Return response
  response.status(200).json({ result });
};

async function processData(data: string): Promise<number> {
  // Your logic here
  return data.length;
}
```

**3. Register route:**

```typescript
// packages/backend/src/api.ts
import { myEndpoint } from "./api/myEndpoint.js";

createTypedRouter<OrbitAPI.Spec>(app, routeValidator, {
  // ... existing routes

  "/myEndpoint": {
    POST: myEndpoint,
  },
});
```

**4. Test:**

```bash
curl -X POST http://localhost:5001/your-project/us-central1/api/myEndpoint \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": "test"}'
```

✅ **Verify:**
- Request succeeds (200 OK)
- Response matches spec
- TypeScript compilation succeeds
- Endpoint listed in API docs

💡 **Tips:**
- Always validate input
- Always authenticate (unless public endpoint)
- Return consistent error format
- Add integration tests

---

### Query Firestore

🎯 **Goal:** Query data from Firestore

📋 **Prerequisites:**
- Understanding of NoSQL queries
- Firestore emulator running

🔨 **Steps:**

**1. Simple query:**

```typescript
import { getDatabase } from "./db/firestore.js";

const db = getDatabase();

// Get single document
const doc = await db.collection("users").doc(userID).get();

if (doc.exists) {
  const data = doc.data();
  console.log("User:", data);
}

// Get all documents in collection
const snapshot = await db.collection("users").get();

snapshot.forEach((doc) => {
  console.log(doc.id, "=>", doc.data());
});
```

**2. Filter query:**

```typescript
// Where clause
const activeUsers = await db
  .collection("users")
  .where("activeTaskCount", ">", 0)
  .get();

// Multiple conditions
const results = await db
  .collection("events")
  .where("type", "==", "TaskRepetition")
  .where("outcome", "==", "remembered")
  .get();
```

**3. Order and limit:**

```typescript
// Order by field
const recentEvents = await db
  .collection("events")
  .orderBy("timestampMillis", "desc")
  .limit(10)
  .get();

// Pagination
const firstPage = await db
  .collection("events")
  .orderBy("timestampMillis")
  .limit(10)
  .get();

const lastDoc = firstPage.docs[firstPage.docs.length - 1];

const secondPage = await db
  .collection("events")
  .orderBy("timestampMillis")
  .startAfter(lastDoc)
  .limit(10)
  .get();
```

**4. Transaction:**

```typescript
await db.runTransaction(async (transaction) => {
  // Read
  const docRef = db.collection("users").doc(userID);
  const doc = await transaction.get(docRef);

  if (!doc.exists) {
    throw new Error("User not found");
  }

  // Compute new value
  const currentCount = doc.data().activeTaskCount;
  const newCount = currentCount + 1;

  // Write
  transaction.update(docRef, { activeTaskCount: newCount });
});
```

**5. Batch write:**

```typescript
const batch = db.batch();

// Add multiple operations
events.forEach((event) => {
  const ref = db.collection("events").doc(event.id);
  batch.set(ref, event);
});

// Commit all at once
await batch.commit();
```

✅ **Verify:**
- Query returns expected results
- Indexes exist (check Firebase Console)
- Performance acceptable

💡 **Tips:**
- Create indexes for complex queries
- Use transactions for atomic operations
- Batch writes for performance (up to 500 operations)
- Avoid nested queries (denormalize data instead)

---

### Send an Email

🎯 **Goal:** Send transactional email using Mailjet

📋 **Prerequisites:**
- Mailjet API keys configured
- Understanding of email templates

🔨 **Steps:**

**1. Create email spec:**

```typescript
import { EmailSpec } from "../email/types.js";

const myEmailSpec: EmailSpec = {
  subject: "Welcome to Orbit!",
  text: `
Hi there,

Welcome to Orbit! We're excited to have you.

Best regards,
The Orbit Team
  `.trim(),
  html: `
<h1>Welcome to Orbit!</h1>
<p>Hi there,</p>
<p>Welcome to Orbit! We're excited to have you.</p>
<p>Best regards,<br>The Orbit Team</p>
  `.trim(),
};
```

**2. Send email:**

```typescript
import getDefaultEmailService from "../email/index.js";

const emailService = getDefaultEmailService();

await emailService.sendEmail(
  "user@example.com",
  myEmailSpec
);
```

**3. Dynamic content:**

```typescript
function createWelcomeEmail(userName: string): EmailSpec {
  return {
    subject: `Welcome to Orbit, ${userName}!`,
    text: `
Hi ${userName},

Welcome to Orbit! We're excited to have you.

You have 0 tasks in your queue. Let's add some!

Best regards,
The Orbit Team
    `.trim(),
    html: `
<h1>Welcome to Orbit, ${userName}!</h1>
<p>Hi ${userName},</p>
<p>Welcome to Orbit! We're excited to have you.</p>
<p>You have <strong>0</strong> tasks in your queue. Let's add some!</p>
<p>Best regards,<br>The Orbit Team</p>
    `.trim(),
  };
}

await emailService.sendEmail(
  user.email,
  createWelcomeEmail(user.name)
);
```

**4. With access code (for passwordless links):**

```typescript
import { createEmailAccessCode } from "../db/firebaseAuth.js";

const accessCode = await createEmailAccessCode(userID);

const emailSpec: EmailSpec = {
  subject: "Your review session is ready",
  text: `
Click here to start your review session:
https://withorbit.com/review?accessCode=${accessCode}
  `.trim(),
  html: `
<p>Click here to start your review session:</p>
<p><a href="https://withorbit.com/review?accessCode=${accessCode}">Start Review</a></p>
  `.trim(),
};

await emailService.sendEmail(user.email, emailSpec);
```

✅ **Verify:**
- Email appears in recipient's inbox
- Links work correctly
- HTML renders properly
- Plain text fallback works

💡 **Tips:**
- Always provide both text and HTML
- Test in multiple email clients
- Use access codes instead of passwords when possible
- Include unsubscribe link for notifications

---

### Schedule a Background Job

🎯 **Goal:** Run a Cloud Function on a schedule

📋 **Prerequisites:**
- Understanding of cron syntax
- Firestore access configured

🔨 **Steps:**

**1. Create scheduled function:**

```typescript
// packages/backend/src/firebaseFunctions/myScheduledJob.ts
import functions from "firebase-functions";
import { getDatabase } from "../db/firestore.js";

export const myScheduledJob = functions.pubsub
  .schedule("0 9 * * *")  // Daily at 9am UTC
  .timeZone("UTC")
  .onRun(async (context) => {
    console.log("Running scheduled job...");

    const db = getDatabase();

    // Find users to process
    const users = await db.collection("users").get();

    // Process each user
    for (const userDoc of users.docs) {
      await processUser(userDoc.id);
    }

    console.log(`Processed ${users.size} users`);
  });

async function processUser(userID: string): Promise<void> {
  // Your logic here
  console.log(`Processing user ${userID}`);
}
```

**2. Export from index:**

```typescript
// packages/backend/src/index.ts
export { myScheduledJob } from "./firebaseFunctions/myScheduledJob.js";
```

**3. Deploy:**

```bash
bun run build
bun run deploy
```

**4. Common cron patterns:**

```typescript
// Every minute
.schedule("* * * * *")

// Every hour
.schedule("0 * * * *")

// Every day at 9am
.schedule("0 9 * * *")

// Every Monday at 9am
.schedule("0 9 * * 1")

// First day of month at 9am
.schedule("0 9 1 * *")

// Every 5 minutes
.schedule("*/5 * * * *")
```

✅ **Verify:**
- Function deploys successfully
- Check Cloud Scheduler in Firebase Console
- Monitor logs for executions
- Verify job runs at expected time

💡 **Tips:**
- Use UTC timezone to avoid daylight saving issues
- Add error handling (jobs should be idempotent)
- Log start/end of job for monitoring
- Consider splitting large jobs into smaller tasks (use Pub/Sub)

---

## Core Recipes

### Add a New Event Type

🎯 **Goal:** Create a new event type for tracking state changes

📋 **Prerequisites:**
- Understanding of event sourcing
- Familiarity with TypeScript discriminated unions

🔨 **Steps:**

**1. Define event type:**

```typescript
// packages/core/src/event.ts

// Add to EventType enum
export enum EventType {
  // ... existing types
  TaskTagged = "taskTagged",
}

// Define event interface
export interface TaskTaggedEvent extends EventBase<EventType.TaskTagged> {
  taskID: TaskID;
  tag: string;
}

// Add to Event union
export type Event =
  | TaskIngestedEvent
  | TaskRepetitionEvent
  | TaskTaggedEvent  // ← Add here
  | ...
```

**2. Create event:**

```typescript
import { generateEventID, EventType, TaskTaggedEvent } from "@withorbit/core";

const event: TaskTaggedEvent = {
  type: EventType.TaskTagged,
  id: generateEventID(),
  timestampMillis: Date.now(),
  taskID: myTaskID,
  tag: "important",
};
```

**3. Handle in reducer:**

```typescript
// packages/core/src/eventReducer.ts

export function eventReducer(
  state: Task,
  event: Event,
): Task {
  switch (event.type) {
    // ... existing cases

    case EventType.TaskTagged:
      return {
        ...state,
        metadata: {
          ...state.metadata,
          tags: `${state.metadata.tags || ""},${event.tag}`,
        },
      };

    default:
      return state;
  }
}
```

**4. Ingest event:**

```typescript
import { EventStore } from "@withorbit/store-shared";

const eventStore: EventStore = getEventStore();

await eventStore.ingestEvents([event]);
```

✅ **Verify:**
- TypeScript compiles without errors
- Event saves to storage
- Reducer updates state correctly
- Event appears in event log

💡 **Tips:**
- Events are immutable facts (past tense names: "TaskTagged", not "TagTask")
- Keep events simple (single responsibility)
- Test reducer with various inputs
- Consider backward compatibility (old clients should ignore unknown events)

---

### Modify the Scheduler Algorithm

🎯 **Goal:** Change how review intervals are calculated

📋 **Prerequisites:**
- Understanding of spaced repetition
- Familiarity with the existing scheduler

🔨 **Steps:**

**1. Locate scheduler:**

```bash
# Main scheduler
packages/core/src/schedulers/spacedRepetitionScheduler.ts
```

**2. Understand current algorithm:**

```typescript
// packages/core/src/schedulers/spacedRepetitionScheduler.ts

export function calculateNextInterval(
  currentInterval: number,
  outcome: ReviewOutcome,
): number {
  if (outcome === "forgotten") {
    // Reset to 10 minutes on failure
    return 600000;  // 10 minutes
  }

  // Double interval on success
  const newInterval = currentInterval * 2;

  // Cap at ~1 year
  return Math.min(newInterval, 365 * 24 * 60 * 60 * 1000);
}
```

**3. Modify algorithm:**

Example: Add ease factor (like Anki)

```typescript
interface SchedulerState {
  interval: number;
  easeFactor: number;  // 2.5 = default
}

export function calculateNextInterval(
  state: SchedulerState,
  outcome: ReviewOutcome,
): SchedulerState {
  let { interval, easeFactor } = state;

  if (outcome === "forgotten") {
    // Reset interval, decrease ease factor
    return {
      interval: 600000,  // 10 minutes
      easeFactor: Math.max(1.3, easeFactor - 0.2),
    };
  }

  // Successful recall
  // Increase ease factor slightly
  easeFactor = easeFactor + 0.1;

  // Calculate new interval based on ease factor
  const newInterval = interval * easeFactor;

  return {
    interval: Math.min(newInterval, 365 * 24 * 60 * 60 * 1000),
    easeFactor,
  };
}
```

**4. Update component state:**

```typescript
// Update TaskComponentState to include easeFactor
interface TaskComponentState {
  createdAtTimestampMillis: number;
  lastRepetitionTimestampMillis: number | null;
  intervalMillis: number;
  dueTimestampMillis: number;
  easeFactor?: number;  // Add this (optional for backward compat)
}
```

**5. Update reducer:**

```typescript
// packages/core/src/eventReducer.ts

case EventType.TaskRepetition: {
  const currentState = state.componentStates[event.componentID];

  const schedulerResult = calculateNextInterval(
    {
      interval: currentState.intervalMillis,
      easeFactor: currentState.easeFactor ?? 2.5,
    },
    event.outcome
  );

  return {
    ...state,
    componentStates: {
      ...state.componentStates,
      [event.componentID]: {
        ...currentState,
        lastRepetitionTimestampMillis: event.timestampMillis,
        intervalMillis: schedulerResult.interval,
        dueTimestampMillis: event.timestampMillis + schedulerResult.interval,
        easeFactor: schedulerResult.easeFactor,
      },
    },
  };
}
```

**6. Write tests:**

```typescript
// packages/core/src/schedulers/spacedRepetitionScheduler.test.ts

describe("calculateNextInterval", () => {
  it("increases ease factor on success", () => {
    const result = calculateNextInterval(
      { interval: 86400000, easeFactor: 2.5 },
      "remembered"
    );

    expect(result.easeFactor).toBe(2.6);
  });

  it("decreases ease factor on failure", () => {
    const result = calculateNextInterval(
      { interval: 86400000, easeFactor: 2.5 },
      "forgotten"
    );

    expect(result.easeFactor).toBe(2.3);
  });

  it("caps ease factor at minimum", () => {
    const result = calculateNextInterval(
      { interval: 86400000, easeFactor: 1.3 },
      "forgotten"
    );

    expect(result.easeFactor).toBe(1.3); // Doesn't go below 1.3
  });
});
```

✅ **Verify:**
- Tests pass
- Review intervals behave as expected
- Existing tasks still work (backward compatibility)
- No TypeScript errors

💡 **Tips:**
- Research existing algorithms (SM-2, SM-17, FSRS)
- Make changes gradually
- Test with real usage patterns
- Consider user preferences (some want faster/slower intervals)
- Log data for analysis

---

### Add a New Task Type

🎯 **Goal:** Create a new type of reviewable content (beyond Q&A and cloze)

📋 **Prerequisites:**
- Deep understanding of task system
- Familiarity with component scheduling

🔨 **Steps:**

**1. Define task content type:**

```typescript
// packages/core/src/entities/task.ts

// Add to TaskContentType enum
export enum TaskContentType {
  QA = "qa",
  Cloze = "cloze",
  MultipleChoice = "multipleChoice",  // ← New type
}

// Define content interface
export interface MultipleChoiceTaskContent {
  type: TaskContentType.MultipleChoice;
  question: TaskContentField;
  choices: TaskContentField[];
  correctIndex: number;
}

// Add to TaskContent union
export type TaskContent =
  | QATaskContent
  | ClozeTaskContent
  | MultipleChoiceTaskContent;
```

**2. Create task spec:**

```typescript
const spec: TaskSpec<MultipleChoiceTaskContent> = {
  type: TaskSpecType.Memory,
  content: {
    type: TaskContentType.MultipleChoice,
    question: {
      text: "What is the capital of France?",
      attachments: [],
    },
    choices: [
      { text: "London", attachments: [] },
      { text: "Paris", attachments: [] },
      { text: "Berlin", attachments: [] },
      { text: "Madrid", attachments: [] },
    ],
    correctIndex: 1,  // Paris
  },
};
```

**3. Add UI component:**

```typescript
// packages/ui/src/components/MultipleChoicePrompt.tsx

export function MultipleChoicePrompt({
  content,
  onAnswer,
}: {
  content: MultipleChoiceTaskContent;
  onAnswer: (selectedIndex: number) => void;
}) {
  const [selectedIndex, setSelectedIndex] = useState<number | null>(null);
  const [revealed, setRevealed] = useState(false);

  const handleSelect = (index: number) => {
    setSelectedIndex(index);
  };

  const handleReveal = () => {
    setRevealed(true);
    if (selectedIndex !== null) {
      onAnswer(selectedIndex);
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.question}>{content.question.text}</Text>

      {content.choices.map((choice, index) => (
        <Pressable
          key={index}
          style={[
            styles.choice,
            selectedIndex === index && styles.selected,
            revealed && index === content.correctIndex && styles.correct,
            revealed && selectedIndex === index && index !== content.correctIndex && styles.incorrect,
          ]}
          onPress={() => handleSelect(index)}
        >
          <Text>{choice.text}</Text>
        </Pressable>
      ))}

      {!revealed && (
        <Button title="Check Answer" onPress={handleReveal} disabled={selectedIndex === null} />
      )}

      {revealed && (
        <View>
          <Text>
            {selectedIndex === content.correctIndex ? "✅ Correct!" : "❌ Incorrect"}
          </Text>
          <Button
            title="I Remember"
            onPress={() => onAnswer(selectedIndex!)}
          />
        </View>
      )}
    </View>
  );
}
```

**4. Add to task renderer:**

```typescript
// packages/app/src/reviewSession/TaskRenderer.tsx

export function TaskRenderer({ task, onReview }: TaskRendererProps) {
  const { spec } = task;

  if (spec.content.type === TaskContentType.QA) {
    return <QAPrompt content={spec.content} onReview={onReview} />;
  }

  if (spec.content.type === TaskContentType.Cloze) {
    return <ClozePrompt content={spec.content} onReview={onReview} />;
  }

  if (spec.content.type === TaskContentType.MultipleChoice) {
    return (
      <MultipleChoicePrompt
        content={spec.content}
        onAnswer={(selectedIndex) => {
          const correct = selectedIndex === spec.content.correctIndex;
          onReview(correct ? "remembered" : "forgotten");
        }}
      />
    );
  }

  return <Text>Unknown task type</Text>;
}
```

✅ **Verify:**
- New task type renders correctly
- Review logic works
- Scheduling behaves as expected
- TypeScript happy

💡 **Tips:**
- Start with simple implementation
- Consider component scheduling (multiple-choice usually has 1 component)
- Add tests for new content type
- Update markdown parser if applicable

---

### Add Custom Metadata

🎯 **Goal:** Add custom key-value metadata to tasks

📋 **Prerequisites:**
- Understanding of task structure

🔨 **Steps:**

**1. Add metadata to task:**

```typescript
const task: Task = {
  id: generateTaskID(),
  spec: mySpec,
  componentStates: initialStates,
  provenance: null,
  isDeleted: false,
  metadata: {
    difficulty: "hard",
    topic: "react",
    source: "documentation",
    priority: "high",
    customField: "customValue",
  },
};
```

**2. Filter by metadata:**

```typescript
// Get all tasks with specific metadata
const tasks = await eventStore.listTasks();

const hardTasks = tasks.filter(
  (task) => task.metadata.difficulty === "hard"
);

const reactTasks = tasks.filter(
  (task) => task.metadata.topic === "react"
);
```

**3. Update metadata:**

```typescript
// Create TaskMetadataUpdated event (you'd need to add this event type first)
const event: TaskMetadataUpdatedEvent = {
  type: EventType.TaskMetadataUpdated,
  id: generateEventID(),
  timestampMillis: Date.now(),
  taskID: myTaskID,
  metadata: {
    ...task.metadata,
    difficulty: "medium",  // Update value
  },
};

await eventStore.ingestEvents([event]);
```

**4. Display in UI:**

```typescript
function TaskCard({ task }: { task: Task }) {
  return (
    <View>
      <Text>{task.spec.content.body.text}</Text>

      {/* Show metadata */}
      <View style={styles.metadata}>
        {Object.entries(task.metadata).map(([key, value]) => (
          <View key={key} style={styles.tag}>
            <Text>{key}: {value}</Text>
          </View>
        ))}
      </View>
    </View>
  );
}
```

✅ **Verify:**
- Metadata saves correctly
- Filtering works
- UI displays metadata
- Metadata persists across sessions

💡 **Tips:**
- Use consistent key names across app
- Consider indexing frequently queried metadata
- Validate metadata values
- Document metadata schema somewhere

---

## Testing & Debugging Recipes

### Write a Unit Test

🎯 **Goal:** Test a pure function

📋 **Prerequisites:**
- Jest installed
- Understanding of AAA pattern (Arrange, Act, Assert)

🔨 **Steps:**

**1. Create test file:**

```bash
# Test file next to source file
touch packages/core/src/schedulers/spacedRepetitionScheduler.test.ts
```

**2. Write test:**

```typescript
import { describe, it, expect } from "@jest/globals";
import { calculateNextInterval } from "./spacedRepetitionScheduler";

describe("calculateNextInterval", () => {
  it("doubles interval on success", () => {
    // Arrange
    const currentInterval = 86400000;  // 1 day
    const outcome = "remembered";

    // Act
    const result = calculateNextInterval(currentInterval, outcome);

    // Assert
    expect(result).toBe(172800000);  // 2 days
  });

  it("resets interval on failure", () => {
    // Arrange
    const currentInterval = 86400000;  // 1 day
    const outcome = "forgotten";

    // Act
    const result = calculateNextInterval(currentInterval, outcome);

    // Assert
    expect(result).toBe(600000);  // 10 minutes
  });

  it("caps interval at maximum", () => {
    // Arrange
    const currentInterval = 200 * 24 * 60 * 60 * 1000;  // 200 days
    const outcome = "remembered";

    // Act
    const result = calculateNextInterval(currentInterval, outcome);

    // Assert
    expect(result).toBeLessThanOrEqual(365 * 24 * 60 * 60 * 1000);  // Max 1 year
  });
});
```

**3. Run tests:**

```bash
cd packages/core
bun test
```

**4. Watch mode:**

```bash
bun test --watch
```

✅ **Verify:**
- All tests pass
- Coverage acceptable (`bun test --coverage`)
- Edge cases covered

💡 **Tips:**
- Test one thing per test
- Use descriptive test names
- Test happy path AND edge cases
- Mock external dependencies

---

### Write an Integration Test

🎯 **Goal:** Test multiple components working together

📋 **Prerequisites:**
- Firebase emulators running
- Understanding of testing async code

🔨 **Steps:**

**1. Create test file:**

```bash
touch packages/backend/src/__tests__/integration/myFeature.test.ts
```

**2. Set up test:**

```typescript
import { describe, it, expect, beforeAll, afterAll } from "@jest/globals";
import { FirestoreDatabaseBackend } from "../../db/firestoreDatabaseBackend.js";
import { OrbitAPIClient } from "@withorbit/api-client";

describe("My Feature Integration", () => {
  let db: FirestoreDatabaseBackend;
  let apiClient: OrbitAPIClient;
  const testUserID = "test-user-123";

  beforeAll(async () => {
    // Connect to emulator
    db = new FirestoreDatabaseBackend(testUserID);

    // Create API client
    apiClient = new OrbitAPIClient(async () => ({
      token: await getTestAuthToken(testUserID),
    }));
  });

  afterAll(async () => {
    await db.close();
  });

  it("creates task and reviews it", async () => {
    // 1. Create task
    const taskID = generateTaskID();
    const event: TaskIngestedEvent = {
      type: EventType.TaskIngested,
      id: generateEventID(),
      timestampMillis: Date.now(),
      taskID,
      task: createTestTask(taskID),
    };

    await db.updateEntities([event], transformer);

    // 2. Verify task exists
    const tasks = await db.listTasks();
    expect(tasks).toHaveLength(1);
    expect(tasks[0].id).toBe(taskID);

    // 3. Review task via API
    const reviewEvent: TaskRepetitionEvent = {
      type: EventType.TaskRepetition,
      id: generateEventID(),
      timestampMillis: Date.now(),
      taskID,
      componentID: "main",
      outcome: "remembered",
    };

    await apiClient.putEvents2({ events: [reviewEvent] });

    // 4. Verify state updated
    const updatedTasks = await db.listTasks();
    expect(updatedTasks[0].componentStates.main.lastRepetitionTimestampMillis).toBeTruthy();
  });
});
```

**3. Run integration tests:**

```bash
cd packages/backend
bun run test
```

✅ **Verify:**
- Tests pass with emulators
- Tests clean up after themselves
- Tests are independent (can run in any order)

💡 **Tips:**
- Use emulators (never prod!)
- Clean up test data
- Test realistic scenarios
- Use unique IDs per test

---

### Debug a Mobile App Issue

🎯 **Goal:** Find and fix a bug in the mobile app

📋 **Prerequisites:**
- App running locally
- React Native Debugger or browser DevTools

🔨 **Steps:**

**1. Enable debugging:**

```bash
cd packages/app
bun start

# In the terminal, press 'j' to open debugger
```

**2. Add breakpoints:**

```typescript
// packages/app/src/reviewSession/ReviewArea.tsx

function handleReviewOutcome(outcome: ReviewOutcome) {
  debugger;  // ← Execution pauses here

  console.log("Review outcome:", outcome);
  console.log("Current task:", currentTask);

  // Your code...
}
```

**3. Inspect state:**

Open React DevTools in the debugger:
- See component tree
- Inspect props and state
- Track re-renders

**4. Check logs:**

```typescript
// Add detailed logging
console.log("State before:", state);
const newState = reducer(state, event);
console.log("State after:", newState);
console.log("Diff:", diff(state, newState));
```

**5. Common issues:**

**Issue: "Can't find variable: X"**
```typescript
// Check imports
import { X } from "@withorbit/core";  // ✅
import X from "@withorbit/core";      // ❌ (if X is not default export)
```

**Issue: "Maximum update depth exceeded"**
```typescript
// ❌ Infinite loop
useEffect(() => {
  setState(newValue);  // Triggers re-render → useEffect runs again
});

// ✅ Add dependency
useEffect(() => {
  setState(newValue);
}, [dependency]);  // Only runs when dependency changes
```

**Issue: "Cannot read property 'X' of undefined"**
```typescript
// ❌ Accessing property on undefined
const value = object.property;

// ✅ Optional chaining
const value = object?.property;

// ✅ Default value
const value = object?.property ?? "default";
```

**6. Network debugging:**

```typescript
// Log all API calls
const apiClient = new OrbitAPIClient(
  async () => {
    const token = await getToken();
    console.log("API request with token:", token);
    return { token };
  }
);
```

✅ **Verify:**
- Bug identified
- Fix applied
- No regression
- Tests added

💡 **Tips:**
- Reproduce bug consistently first
- Isolate the issue (binary search)
- Check recent changes (git blame)
- Read error messages carefully

---

### Profile Performance

🎯 **Goal:** Identify and fix performance bottlenecks

📋 **Prerequisites:**
- React DevTools installed
- App running in development mode

🔨 **Steps:**

**1. Use React DevTools Profiler:**

```
1. Open app in browser/debugger
2. Open React DevTools
3. Click "Profiler" tab
4. Click "Record"
5. Perform the slow interaction
6. Click "Stop"
7. Analyze results
```

**2. Identify slow components:**

Look for:
- Long render times
- Frequent re-renders
- Large component trees

**3. Add performance monitoring:**

```typescript
import { Profiler } from "react";

function onRenderCallback(
  id: string,
  phase: "mount" | "update",
  actualDuration: number,
  baseDuration: number,
) {
  if (actualDuration > 16) {  // Slower than 60fps
    console.warn(`Slow render: ${id} took ${actualDuration}ms`);
  }
}

<Profiler id="ReviewArea" onRender={onRenderCallback}>
  <ReviewArea />
</Profiler>
```

**4. Optimize:**

See [Optimize Performance](#optimize-performance) recipe.

**5. Measure improvement:**

Before:
```
ReviewArea rendered in 45ms
```

After optimization:
```
ReviewArea rendered in 8ms
```

✅ **Verify:**
- Render times improved
- No new bugs introduced
- User-perceivable improvement

💡 **Tips:**
- Profile in production mode (more accurate)
- Focus on user-perceivable issues
- Measure before and after
- Don't over-optimize

---

## Deployment Recipes

### Deploy Backend Changes

🎯 **Goal:** Deploy Cloud Functions to production

📋 **Prerequisites:**
- Firebase CLI authenticated
- Changes tested locally
- Tests passing

🔨 **Steps:**

**1. Run checks:**

```bash
cd packages/backend

# Build
bun run build

# Test
bun run test

# Lint
bun run lint
```

**2. Select project:**

```bash
# List projects
firebase projects:list

# Select production
firebase use production
```

**3. Deploy:**

```bash
# Deploy all functions
bun run deploy

# Or deploy specific function
firebase deploy --only functions:myFunction
```

**4. Verify deployment:**

```bash
# Check logs
firebase functions:log

# Test endpoint
curl https://us-central1-myproject.cloudfunctions.net/api/health
```

**5. Rollback if needed:**

```bash
# List recent deployments
firebase functions:list

# Rollback specific function
firebase rollback functions:myFunction
```

✅ **Verify:**
- Functions deployed successfully
- No errors in logs
- Endpoints responding correctly
- No alerts triggered

💡 **Tips:**
- Deploy to staging first
- Monitor logs after deployment
- Have rollback plan ready
- Communicate deployment to team

---

### Deploy a Mobile App Build

🎯 **Goal:** Deploy app update to TestFlight/Play Console

📋 **Prerequisites:**
- Expo account set up
- Apple Developer/Google Play account
- App version incremented

🔨 **Steps:**

**1. Update version:**

```json
// packages/app/app.json
{
  "expo": {
    "version": "1.2.0",  // Increment this
    "ios": {
      "buildNumber": "10"  // Increment this
    },
    "android": {
      "versionCode": 10  // Increment this
    }
  }
}
```

**2. Build for iOS:**

```bash
cd packages/app

# Build for TestFlight
eas build --platform ios --profile production

# Wait for build to complete (check eas.build.dev)
```

**3. Build for Android:**

```bash
# Build for Play Console
eas build --platform android --profile production
```

**4. Submit to stores:**

```bash
# Submit to TestFlight
eas submit --platform ios --latest

# Submit to Play Console
eas submit --platform android --latest
```

**5. Monitor rollout:**

Check:
- TestFlight: developer.apple.com
- Play Console: play.google.com/console

✅ **Verify:**
- Build succeeded
- App installs correctly
- No crash reports
- Users can update

💡 **Tips:**
- Test build on physical device first
- Gradual rollout (10% → 50% → 100%)
- Monitor crash analytics
- Have rollback plan

---

## Summary

This guide covered 20 common development tasks:

**Frontend:** Screens, components, dark mode, platform code, performance
**Backend:** Cloud Functions, API endpoints, Firestore, email, scheduling
**Core:** Event types, scheduler, task types, metadata
**Testing:** Unit tests, integration tests, debugging, profiling
**Deployment:** Backend deployment, mobile builds

🎯 **Next Steps:**
- Bookmark this guide for reference
- Try recipes in development environment
- Adapt recipes to your needs
- Contribute new recipes!

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Format:** Cookbook - practical recipes ready to use!
