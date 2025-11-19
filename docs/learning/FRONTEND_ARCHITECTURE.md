# Frontend Architecture - React Native Deep Dive

**⏱️ Time:** 1 hour
**🎯 Goal:** Master Orbit's React Native architecture
**📅 Updated:** November 19, 2025
**✅ Status:** Current patterns (Nov 2025)

---

## Introduction: From Web React to Mobile Mastery

You know React. You've built web apps. Now it's time to master **React Native** - not just learn the syntax differences, but understand the *architecture* of a production mobile app.

This guide covers:
- 📱 App structure and navigation
- 🎨 Component architecture and styling
- 🔄 State management patterns
- 🌐 Cross-platform strategies
- ⚡ Performance optimization
- 🎯 Real patterns from Orbit

---

## Table of Contents

1. [App Structure with Expo Router](#app-structure-with-expo-router)
2. [Component Architecture](#component-architecture)
3. [State Management](#state-management)
4. [Styling System](#styling-system)
5. [Navigation Patterns](#navigation-patterns)
6. [Platform-Specific Code](#platform-specific-code)
7. [Performance Optimization](#performance-optimization)
8. [Offline Support](#offline-support)

---

## App Structure with Expo Router

### File-Based Routing

**Like Next.js, but for mobile!**

```
packages/app/src/app/
├── _layout.tsx              # Root layout (tab navigator)
├── index.tsx                # Home screen (/)
├── (tabs)/                  # Tab group
│   ├── _layout.tsx          # Tab navigator config
│   ├── index.tsx            # Home tab
│   └── review.tsx           # Review tab
├── settings.tsx             # Settings screen (/settings)
├── task/
│   └── [id].tsx             # Dynamic route (/task/123)
└── +not-found.tsx           # 404 screen
```

🧠 **Mental Model:** The file structure *is* the route structure. No routing config needed!

### Root Layout

**File:** [`packages/app/src/app/_layout.tsx`](../../packages/app/src/app/_layout.tsx)

```typescript
import { Stack } from 'expo-router';
import { useEffect } from 'react';
import { loadFonts } from '../util/fonts';

export default function RootLayout() {
  useEffect(() => {
    // Initialize app-wide resources
    loadFonts();
    initializeStore();
  }, []);

  return (
    <Stack
      screenOptions={{
        headerStyle: {
          backgroundColor: '#007AFF',
        },
        headerTintColor: '#fff',
        headerTitleStyle: {
          fontWeight: 'bold',
        },
      }}
    >
      {/* Screens automatically added from file structure */}
      <Stack.Screen
        name="(tabs)"
        options={{ headerShown: false }}
      />
      <Stack.Screen
        name="settings"
        options={{ title: 'Settings' }}
      />
    </Stack>
  );
}
```

**Key concepts:**
- `Stack` = Stack navigation (push/pop screens)
- `screenOptions` = Default options for all screens
- Auto-discovers screens from file structure

### Tab Navigator

**File:** `packages/app/src/app/(tabs)/_layout.tsx`

```typescript
import { Tabs } from 'expo-router';
import { Icon } from '@withorbit/ui';

export default function TabLayout() {
  return (
    <Tabs
      screenOptions={{
        tabBarActiveTintColor: '#007AFF',
        tabBarInactiveTintColor: '#8E8E93',
      }}
    >
      <Tabs.Screen
        name="index"
        options={{
          title: 'Home',
          tabBarIcon: ({ color, size }) => (
            <Icon name="home" size={size} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="review"
        options={{
          title: 'Review',
          tabBarIcon: ({ color, size }) => (
            <Icon name="brain" size={size} color={color} />
          ),
        }}
      />
    </Tabs>
  );
}
```

### Dynamic Routes

**File:** `packages/app/src/app/task/[id].tsx`

```typescript
import { useLocalSearchParams, Stack } from 'expo-router';
import { useTaskState } from '../../hooks/useTaskState';

export default function TaskDetailScreen() {
  // Get dynamic parameter from URL
  const { id } = useLocalSearchParams<{ id: string }>();

  const task = useTaskState(id as TaskID);

  return (
    <>
      <Stack.Screen options={{ title: 'Task Details' }} />
      <View>
        {task ? (
          <TaskDetail task={task} />
        ) : (
          <Text>Task not found</Text>
        )}
      </View>
    </>
  );
}
```

**Usage:**
```typescript
import { router } from 'expo-router';

// Navigate to /task/abc123
router.push(`/task/${task.id}`);

// Or declarative:
<Link href={`/task/${task.id}`}>View Task</Link>
```

---

## Component Architecture

### Component Hierarchy

```
App (Root)
├── StoreProvider (Context)
├── ThemeProvider (Context)
└── NavigationContainer
    ├── HomeScreen
    │   ├── ReviewQueue
    │   │   └── TaskCard (reusable)
    │   └── Stats
    │       └── StatsChart
    └── ReviewScreen
        ├── ReviewArea
        │   ├── PromptFieldRenderer
        │   └── Button (reusable)
        └── ReviewProgress
```

### Reusable UI Components

**Location:** [`packages/ui/src/components/`](../../packages/ui/src/components/)

**Button component:**
```typescript
// packages/ui/src/components/Button.tsx
import { Pressable, Text, StyleSheet, ViewStyle, TextStyle } from 'react-native';

interface ButtonProps {
  onPress: () => void;
  title: string;
  variant?: 'primary' | 'secondary' | 'danger';
  disabled?: boolean;
  style?: ViewStyle;
}

export function Button({
  onPress,
  title,
  variant = 'primary',
  disabled = false,
  style,
}: ButtonProps) {
  return (
    <Pressable
      style={({ pressed }) => [
        styles.button,
        styles[variant],
        pressed && styles.pressed,
        disabled && styles.disabled,
        style,
      ]}
      onPress={onPress}
      disabled={disabled}
    >
      <Text style={[styles.text, styles[`${variant}Text`]]}>
        {title}
      </Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    paddingVertical: 12,
    paddingHorizontal: 24,
    borderRadius: 8,
    alignItems: 'center',
    justifyContent: 'center',
  },
  primary: {
    backgroundColor: '#007AFF',
  },
  secondary: {
    backgroundColor: '#8E8E93',
  },
  danger: {
    backgroundColor: '#FF3B30',
  },
  pressed: {
    opacity: 0.7,
  },
  disabled: {
    opacity: 0.4,
  },
  text: {
    fontSize: 16,
    fontWeight: '600',
  },
  primaryText: {
    color: '#FFFFFF',
  },
  secondaryText: {
    color: '#FFFFFF',
  },
  dangerText: {
    color: '#FFFFFF',
  },
});
```

**Usage:**
```typescript
<Button
  title="I Remember"
  variant="primary"
  onPress={() => handleReview('remembered')}
/>

<Button
  title="Delete"
  variant="danger"
  onPress={handleDelete}
/>
```

### Smart vs Presentational Components

**Smart (Container) Components:**
- Connected to state/context
- Handle business logic
- Fetch data
- Manage side effects

```typescript
// ReviewSessionContainer.tsx - Smart component
export function ReviewSessionContainer() {
  const store = useStore(); // Connected to state
  const [tasks, setTasks] = useState<Task[]>([]);

  useEffect(() => {
    // Fetch data
    loadDueTasks(store).then(setTasks);
  }, [store]);

  const handleReview = async (outcome: ReviewOutcome) => {
    // Business logic
    await processReview(store, currentTask, outcome);
    loadNextTask();
  };

  return (
    <ReviewArea
      task={currentTask}
      onReview={handleReview}
    />
  );
}
```

**Presentational (Dumb) Components:**
- Pure UI
- No business logic
- Receive data via props
- Easy to test and reuse

```typescript
// ReviewArea.tsx - Presentational component
interface ReviewAreaProps {
  task: Task;
  onReview: (outcome: ReviewOutcome) => void;
}

export function ReviewArea({ task, onReview }: ReviewAreaProps) {
  return (
    <View style={styles.container}>
      <Text style={styles.question}>{task.spec.content.body.text}</Text>
      <Button
        title="I Remember"
        onPress={() => onReview('remembered')}
      />
      <Button
        title="I Don't Remember"
        onPress={() => onReview('forgotten')}
      />
    </View>
  );
}
```

### Custom Hooks

**Extract component logic into reusable hooks:**

```typescript
// hooks/useTaskState.ts
export function useTaskState(taskID: TaskID) {
  const store = useStore();
  const [task, setTask] = useState<Task | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    let cancelled = false;

    async function load() {
      try {
        setLoading(true);
        const events = await store.listEvents({ taskID });
        if (cancelled) return;

        const computedTask = computeTaskFromEvents(events);
        setTask(computedTask);
      } catch (err) {
        if (cancelled) return;
        setError(err as Error);
      } finally {
        if (!cancelled) setLoading(false);
      }
    }

    load();

    return () => {
      cancelled = true;
    };
  }, [taskID, store]);

  return { task, loading, error };
}
```

**Usage:**
```typescript
function TaskDetail({ id }: { id: TaskID }) {
  const { task, loading, error } = useTaskState(id);

  if (loading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;
  if (!task) return <Text>Task not found</Text>;

  return <TaskCard task={task} />;
}
```

---

## State Management

### Context Pattern (Orbit's Approach)

**Store Context:**

```typescript
// context/StoreContext.tsx
import { createContext, useContext, ReactNode } from 'react';
import { EventStore } from '@withorbit/store-shared';

const StoreContext = createContext<EventStore | null>(null);

export function StoreProvider({
  store,
  children
}: {
  store: EventStore;
  children: ReactNode;
}) {
  return (
    <StoreContext.Provider value={store}>
      {children}
    </StoreContext.Provider>
  );
}

export function useStore(): EventStore {
  const store = useContext(StoreContext);
  if (!store) {
    throw new Error('useStore must be used within StoreProvider');
  }
  return store;
}
```

**Usage in App:**

```typescript
// App root
import { createStore } from './util/createStore';

function App() {
  const [store] = useState(() => createStore());

  return (
    <StoreProvider store={store}>
      <Navigation />
    </StoreProvider>
  );
}
```

**Usage in Components:**

```typescript
function ReviewQueue() {
  const store = useStore();
  const [tasks, setTasks] = useState<Task[]>([]);

  useEffect(() => {
    async function loadTasks() {
      const events = await store.listEvents({});
      const queue = computeReviewQueue(events);
      setTasks(queue.dueTasks);
    }
    loadTasks();
  }, [store]);

  return <TaskList tasks={tasks} />;
}
```

### Local Component State

**Use `useState` for UI state:**

```typescript
function ReviewCard({ task }: { task: Task }) {
  const [revealed, setRevealed] = useState(false);
  const [animating, setAnimating] = useState(false);

  const handleReveal = () => {
    setAnimating(true);
    setTimeout(() => {
      setRevealed(true);
      setAnimating(false);
    }, 300);
  };

  return (
    <View>
      {!revealed ? (
        <Text>{task.spec.content.body.text}</Text>
      ) : (
        <Text>{task.spec.content.answer.text}</Text>
      )}
      {!revealed && (
        <Button title="Show Answer" onPress={handleReveal} />
      )}
    </View>
  );
}
```

### When to Use What

**Context:** Global state needed by many components
- User authentication
- App settings
- Event store
- Theme

**useState:** Local UI state
- Form inputs
- Toggle states
- Animations
- Loading states

**useReducer:** Complex state with multiple updates
```typescript
const [state, dispatch] = useReducer(reviewReducer, initialState);

dispatch({ type: 'ANSWER', payload: { outcome: 'remembered' } });
dispatch({ type: 'NEXT_TASK' });
```

---

## Styling System

### StyleSheet API

```typescript
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#FFFFFF',
    padding: 16,
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#000000',
    marginBottom: 8,
  },
  card: {
    backgroundColor: '#F5F5F5',
    borderRadius: 8,
    padding: 16,
    marginBottom: 12,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3, // Android shadow
  },
});
```

### Design Tokens (Color System)

**File:** [`packages/ui/src/styles/colors.ts`](../../packages/ui/src/styles/colors.ts)

```typescript
export const colors = {
  // Primary
  primary: '#007AFF',
  primaryDark: '#0051D5',
  primaryLight: '#5AC8FA',

  // Semantic
  success: '#34C759',
  warning: '#FF9500',
  danger: '#FF3B30',
  info: '#5AC8FA',

  // Neutrals
  black: '#000000',
  white: '#FFFFFF',
  gray100: '#F5F5F5',
  gray200: '#E5E5E5',
  gray300: '#D1D1D6',
  gray400: '#C7C7CC',
  gray500: '#8E8E93',
  gray600: '#636366',
  gray700: '#48484A',
  gray800: '#3A3A3C',
  gray900: '#1C1C1E',

  // Text
  textPrimary: '#000000',
  textSecondary: '#3C3C43',
  textTertiary: '#8E8E93',
  textDisabled: '#C7C7CC',

  // Backgrounds
  background: '#FFFFFF',
  backgroundSecondary: '#F2F2F7',
  backgroundTertiary: '#E5E5EA',
};
```

**Usage:**
```typescript
import { colors } from '@withorbit/ui/styles';

const styles = StyleSheet.create({
  button: {
    backgroundColor: colors.primary,
  },
  text: {
    color: colors.textPrimary,
  },
});
```

### Responsive Spacing

```typescript
// styles/spacing.ts
export const spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32,
  xxl: 48,
};

// Usage
import { spacing } from '@withorbit/ui/styles';

const styles = StyleSheet.create({
  container: {
    padding: spacing.md,
    marginBottom: spacing.lg,
  },
});
```

### Typography System

```typescript
// styles/typography.ts
export const typography = {
  h1: {
    fontSize: 32,
    fontWeight: 'bold' as const,
    lineHeight: 40,
  },
  h2: {
    fontSize: 24,
    fontWeight: 'bold' as const,
    lineHeight: 32,
  },
  body: {
    fontSize: 16,
    lineHeight: 24,
  },
  caption: {
    fontSize: 12,
    lineHeight: 16,
  },
};

// Usage
<Text style={typography.h1}>Welcome to Orbit</Text>
<Text style={typography.body}>Review your tasks</Text>
```

---

## Navigation Patterns

### Programmatic Navigation

```typescript
import { router } from 'expo-router';

// Navigate forward
router.push('/settings');
router.push(`/task/${taskID}`);

// Navigate back
router.back();

// Replace current screen
router.replace('/home');

// Navigate with params
router.push({
  pathname: '/task/[id]',
  params: { id: taskID },
});
```

### Declarative Navigation

```typescript
import { Link } from 'expo-router';

<Link href="/settings">
  <Text>Go to Settings</Text>
</Link>

<Link href={`/task/${task.id}`}>
  <TaskCard task={task} />
</Link>
```

### Navigation Events

```typescript
import { useNavigation } from 'expo-router';
import { useEffect } from 'react';

function ReviewScreen() {
  const navigation = useNavigation();

  useEffect(() => {
    // When screen comes into focus
    const unsubscribe = navigation.addListener('focus', () => {
      console.log('Screen focused');
      refreshTasks();
    });

    return unsubscribe;
  }, [navigation]);

  return <ReviewArea />;
}
```

---

## Platform-Specific Code

### Platform Module

```typescript
import { Platform } from 'react-native';

const styles = StyleSheet.create({
  container: {
    paddingTop: Platform.OS === 'ios' ? 44 : 0, // iOS status bar
    ...Platform.select({
      ios: {
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.25,
        shadowRadius: 3.84,
      },
      android: {
        elevation: 5,
      },
      web: {
        boxShadow: '0px 2px 4px rgba(0,0,0,0.25)',
      },
    }),
  },
});
```

### Platform-Specific Files

```
Button.tsx         # Shared
Button.ios.tsx     # iOS override
Button.android.tsx # Android override
Button.web.tsx     # Web override
```

**Example:**
```typescript
// Button.ios.tsx - iOS-specific implementation
import { Pressable, Text, StyleSheet } from 'react-native';

export function Button({ title, onPress }: ButtonProps) {
  return (
    <Pressable
      style={styles.button}
      onPress={onPress}
      // iOS-specific: Haptic feedback
      onPressIn={() => {
        if (Platform.OS === 'ios') {
          Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
        }
      }}
    >
      <Text style={styles.text}>{title}</Text>
    </Pressable>
  );
}
```

---

## Performance Optimization

### Memoization

```typescript
import { memo, useMemo, useCallback } from 'react';

// Memoize component (prevents re-render if props unchanged)
export const TaskCard = memo(function TaskCard({ task }: { task: Task }) {
  return (
    <View>
      <Text>{task.spec.content.body.text}</Text>
    </View>
  );
});

// Memoize expensive calculation
function ReviewQueue({ tasks }: { tasks: Task[] }) {
  const sortedTasks = useMemo(() => {
    return tasks.sort((a, b) =>
      a.componentStates.main.dueTimestampMillis -
      b.componentStates.main.dueTimestampMillis
    );
  }, [tasks]);

  return <TaskList tasks={sortedTasks} />;
}

// Memoize callbacks
function ReviewArea({ onReview }: { onReview: (outcome: ReviewOutcome) => void }) {
  const handleRemembered = useCallback(() => {
    onReview('remembered');
  }, [onReview]);

  return <Button onPress={handleRemembered} title="I Remember" />;
}
```

### FlatList for Long Lists

```typescript
import { FlatList } from 'react-native';

function TaskList({ tasks }: { tasks: Task[] }) {
  const renderItem = useCallback(({ item }: { item: Task }) => (
    <TaskCard task={item} />
  ), []);

  const keyExtractor = useCallback((item: Task) => item.id, []);

  return (
    <FlatList
      data={tasks}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      // Performance optimizations
      removeClippedSubviews={true}
      maxToRenderPerBatch={10}
      updateCellsBatchingPeriod={50}
      initialNumToRender={10}
      windowSize={5}
    />
  );
}
```

### Image Optimization

```typescript
import { Image } from 'expo-image';

<Image
  source={{ uri: 'https://example.com/image.jpg' }}
  style={{ width: 200, height: 200 }}
  contentFit="cover"
  transition={200}
  // Caching
  cachePolicy="memory-disk"
  // Placeholder
  placeholder={require('./placeholder.png')}
/>
```

---

## Offline Support

### Detecting Network State

```typescript
import NetInfo from '@react-native-community/netinfo';
import { useEffect, useState } from 'react';

export function useNetworkState() {
  const [isOnline, setIsOnline] = useState(true);

  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener(state => {
      setIsOnline(state.isConnected ?? false);
    });

    return unsubscribe;
  }, []);

  return isOnline;
}

// Usage
function SyncIndicator() {
  const isOnline = useNetworkState();

  return (
    <View>
      {isOnline ? (
        <Text>✓ Online</Text>
      ) : (
        <Text>⚠️ Offline</Text>
      )}
    </View>
  );
}
```

### Offline Queue

```typescript
// Queue operations when offline
class OfflineQueue {
  private queue: Event[] = [];

  async add(event: Event) {
    this.queue.push(event);
    await this.saveToStorage();
  }

  async processQueue(isOnline: boolean) {
    if (!isOnline || this.queue.length === 0) return;

    const events = [...this.queue];
    try {
      await apiClient.uploadEvents(events);
      this.queue = [];
      await this.saveToStorage();
    } catch (error) {
      console.error('Sync failed, will retry later');
    }
  }

  private async saveToStorage() {
    await AsyncStorage.setItem('offline-queue', JSON.stringify(this.queue));
  }
}
```

---

## Key Takeaways

**Architecture Principles:**
1. ✅ **File-based routing** - Structure defines routes
2. ✅ **Component composition** - Small, reusable pieces
3. ✅ **Smart vs Presentational** - Separate logic from UI
4. ✅ **Context for global state** - Store, theme, etc.
5. ✅ **Platform-specific code** - When needed, not by default
6. ✅ **Performance by default** - Memoization, FlatList
7. ✅ **Offline-first** - Works without network

**Best Practices:**
- Keep components small and focused
- Extract hooks for reusable logic
- Use StyleSheet.create (not inline styles)
- Memoize expensive operations
- Handle loading and error states
- Test on both iOS and Android

---

## Next Steps

- **Practice:** Build a feature using these patterns
- **Explore:** Read [`packages/app/src/`](../../packages/app/src/) and [`packages/ui/src/`](../../packages/ui/src/)
- **Learn more:** [React Native docs](https://reactnative.dev/)

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**You now understand:** Production React Native architecture!
