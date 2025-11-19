# Orbit Learning Exercises

**🎯 Goal:** Learn by doing - hands-on challenges
**⏱️ Time:** 2-4 hours (1-2 exercises)
**📅 Updated:** November 19, 2025

---

## How to Use These Exercises

1. **Pick an exercise** based on your interest and skill level
2. **Read the requirements** completely before starting
3. **Try to solve it yourself** first
4. **Check the hints** if you get stuck
5. **Review the solution** to learn alternative approaches

💡 **Tip:** These exercises build on each other. Start with Exercise 1.

---

## Exercise 1: Add a New Task Property

**Difficulty:** 🟢 Beginner
**Time:** 30-45 minutes
**Focus:** TypeScript, core domain

### Goal

Add a "difficulty" property to tasks (easy, medium, hard) and display it in the UI.

### Requirements

1. Add `difficulty?: "easy" | "medium" | "hard"` to the Task type
2. Update task creation to accept difficulty
3. Display difficulty badge in the review UI
4. Update at least one test

### Steps

1. **Modify the Task type:**
   - Edit [`packages/core/src/entities/task.ts`](../../packages/core/src/entities/task.ts)
   - Add difficulty to metadata (since Task interface is readonly, use metadata)

2. **Create a difficulty setter:**
   ```typescript
   function setTaskDifficulty(task: Task, difficulty: "easy" | "medium" | "hard"): Task {
     return {
       ...task,
       metadata: {
         ...task.metadata,
         difficulty
       }
     };
   }
   ```

3. **Display in UI:**
   - Create a `<DifficultyBadge>` component in [`packages/ui/src/components/`](../../packages/ui/src/components/)
   - Use different colors for each difficulty
   - Add to review area component

4. **Write a test:**
   ```typescript
   test("sets task difficulty", () => {
     const task = createTestTask();
     const updated = setTaskDifficulty(task, "hard");
     expect(updated.metadata.difficulty).toBe("hard");
   });
   ```

### Hints

<details>
<summary>Hint 1: Where to add the component</summary>

Create `packages/ui/src/components/DifficultyBadge.tsx`:
```typescript
import { View, Text } from "react-native";

export function DifficultyBadge({ difficulty }: { difficulty: string }) {
  const colors = {
    easy: "#4CAF50",
    medium: "#FFC107",
    hard: "#F44336"
  };

  return (
    <View style={{ backgroundColor: colors[difficulty] }}>
      <Text>{difficulty}</Text>
    </View>
  );
}
```
</details>

<details>
<summary>Hint 2: How to test</summary>

Add test file `packages/core/src/__tests__/taskDifficulty.test.ts`
Run with: `cd packages/core && bun test taskDifficulty`
</details>

### Success Criteria

- [ ] TypeScript compiles without errors
- [ ] Test passes
- [ ] Difficulty badge appears in UI (run the app)
- [ ] Different difficulties show different colors

---

## Exercise 2: Create a Custom Event Type

**Difficulty:** 🟡 Intermediate
**Time:** 45-60 minutes
**Focus:** Event sourcing, type safety

### Goal

Add a "TaskTaggedEvent" for adding tags to tasks (e.g., "vocabulary", "math", "history").

### Requirements

1. Define `TaskTaggedEvent` type
2. Add event to discriminated union
3. Handle event in reducer
4. Add test for new event type

### Steps

1. **Define the event:**
   ```typescript
   // In packages/core/src/event.ts
   export interface TaskTaggedEvent extends EventBase<EventType.TaskTagged> {
     taskID: TaskID;
     tag: string;
   }
   ```

2. **Add to EventType enum:**
   ```typescript
   export enum EventType {
     // ... existing events
     TaskTagged = "taskTagged",
   }
   ```

3. **Update Event union:**
   ```typescript
   export type Event =
     | TaskIngestedEvent
     | TaskTaggedEvent  // Add this
     | ...
   ```

4. **Handle in reducer:**
   ```typescript
   // In packages/core/src/eventReducer.ts
   case EventType.TaskTagged:
     return {
       ...state,
       metadata: {
         ...state.metadata,
         tags: [...(state.metadata.tags || []), event.tag]
       }
     };
   ```

5. **Write tests:**
   ```typescript
   test("TaskTaggedEvent adds tag to task", () => {
     const task = createTestTask();
     const event: TaskTaggedEvent = {
       type: EventType.TaskTagged,
       id: generateEventID(),
       timestampMillis: Date.now(),
       taskID: task.id,
       tag: "vocabulary"
     };

     const newState = eventReducer(task.componentStates.main, event);
     expect(newState.metadata.tags).toContain("vocabulary");
   });
   ```

### Hints

<details>
<summary>Hint 1: Don't forget EventBase</summary>

Your event should extend `EventBase<EventType.TaskTagged>` which provides common fields like `id` and `timestampMillis`.
</details>

<details>
<summary>Hint 2: Array handling</summary>

Tags should be stored as an array in metadata:
```typescript
tags: [...(currentTags || []), newTag]
```
</details>

### Success Criteria

- [ ] TypeScript compiler accepts new event type
- [ ] Event appears in Event union type
- [ ] Reducer handles event correctly
- [ ] Tests pass
- [ ] No TypeScript errors

---

## Exercise 3: Build a Simple Review Analytics Component

**Difficulty:** 🟡 Intermediate
**Time:** 1-2 hours
**Focus:** React, data processing

### Goal

Create a component that shows review statistics (total reviews, success rate, streak).

### Requirements

1. Component displays:
   - Total number of reviews
   - Success rate (% remembered)
   - Current streak (days in a row)
2. Uses real event data from store
3. Handles loading and error states

### Steps

1. **Create the component:**
   ```typescript
   // packages/ui/src/components/ReviewStats.tsx
   export function ReviewStats({ userID }: { userID: string }) {
     const [stats, setStats] = useState(null);

     useEffect(() => {
       // Load events from store
       // Calculate statistics
     }, [userID]);

     if (!stats) return <Text>Loading...</Text>;

     return (
       <View>
         <Text>Total Reviews: {stats.total}</Text>
         <Text>Success Rate: {stats.successRate}%</Text>
         <Text>Streak: {stats.streak} days</Text>
       </View>
     );
   }
   ```

2. **Calculate statistics:**
   ```typescript
   function calculateStats(events: Event[]) {
     const reviewEvents = events.filter(
       e => e.type === EventType.TaskRepetition
     );

     const total = reviewEvents.length;
     const successful = reviewEvents.filter(
       e => e.outcome === "remembered"
     ).length;
     const successRate = (successful / total * 100).toFixed(1);

     // Calculate streak (consecutive days with reviews)
     const streak = calculateStreak(reviewEvents);

     return { total, successRate, streak };
   }
   ```

3. **Add to app:**
   - Import in review session screen
   - Display above review area

### Hints

<details>
<summary>Hint 1: Getting events from store</summary>

```typescript
import { useStore } from "../context/StoreContext";

const store = useStore();
const events = await store.listEvents({ userID });
```
</details>

<details>
<summary>Hint 2: Calculating streak</summary>

```typescript
function calculateStreak(events: Event[]): number {
  // Sort events by date (newest first)
  const sorted = events.sort((a, b) => b.timestampMillis - a.timestampMillis);

  // Group by day
  const days = groupByDay(sorted);

  // Count consecutive days from today
  let streak = 0;
  let currentDay = new Date();

  for (const day of days) {
    if (isSameDay(day, currentDay)) {
      streak++;
      currentDay = subtractDays(currentDay, 1);
    } else {
      break;
    }
  }

  return streak;
}
```
</details>

### Success Criteria

- [ ] Component renders without crashing
- [ ] Shows accurate statistics
- [ ] Handles loading state
- [ ] Handles empty data (0 reviews)
- [ ] Updates when new reviews are added

---

## Exercise 4: Implement a Custom Scheduler

**Difficulty:** 🔴 Advanced
**Time:** 2-3 hours
**Focus:** Algorithms, math, testing

### Goal

Create an alternative scheduler with different spacing algorithm (e.g., Fibonacci intervals).

### Requirements

1. Implement `FibonacciScheduler` class
2. Intervals follow Fibonacci sequence (1, 1, 2, 3, 5, 8, 13 days...)
3. Reset to first interval on forgotten reviews
4. Write comprehensive tests
5. Make it swappable with default scheduler

### Steps

1. **Create the scheduler:**
   ```typescript
   // packages/core/src/schedulers/fibonacciScheduler.ts
   export class FibonacciScheduler implements Scheduler {
     calculateNextInterval(
       currentInterval: number,
       outcome: ReviewOutcome
     ): number {
       if (outcome === "forgotten") {
         return this.getFirstInterval();
       }

       // Find current position in Fibonacci sequence
       const position = this.findFibPosition(currentInterval);

       // Return next Fibonacci number (in milliseconds)
       return this.getFibonacci(position + 1) * MS_PER_DAY;
     }

     private getFibonacci(n: number): number {
       if (n <= 1) return 1;
       let a = 1, b = 1;
       for (let i = 2; i <= n; i++) {
         [a, b] = [b, a + b];
       }
       return b;
     }
   }
   ```

2. **Write tests:**
   ```typescript
   describe("FibonacciScheduler", () => {
     test("follows Fibonacci sequence", () => {
       const scheduler = new FibonacciScheduler();

       let interval = scheduler.getFirstInterval();
       const expectedDays = [1, 1, 2, 3, 5, 8, 13];

       for (const expected of expectedDays) {
         expect(interval / MS_PER_DAY).toBe(expected);
         interval = scheduler.calculateNextInterval(interval, "remembered");
       }
     });

     test("resets on forgotten", () => {
       const scheduler = new FibonacciScheduler();
       const interval = 13 * MS_PER_DAY;  // 13 days

       const newInterval = scheduler.calculateNextInterval(interval, "forgotten");

       expect(newInterval).toBe(MS_PER_DAY);  // Reset to 1 day
     });
   });
   ```

3. **Make it configurable:**
   ```typescript
   // Allow app to choose scheduler
   export interface SchedulerConfig {
     type: "spaced-repetition" | "fibonacci";
   }

   export function createScheduler(config: SchedulerConfig): Scheduler {
     switch (config.type) {
       case "fibonacci":
         return new FibonacciScheduler();
       case "spaced-repetition":
       default:
         return new SpacedRepetitionScheduler();
     }
   }
   ```

### Success Criteria

- [ ] Scheduler follows Fibonacci sequence correctly
- [ ] Resets on forgotten reviews
- [ ] All tests pass
- [ ] Can be swapped with default scheduler
- [ ] No breaking changes to existing code

---

## Exercise 5: Add Markdown Export Feature

**Difficulty:** 🔴 Advanced
**Time:** 2-3 hours
**Focus:** Data transformation, file generation

### Goal

Export all user's tasks back to markdown format (reverse of ingestion).

### Requirements

1. Convert tasks to markdown syntax
2. Handle both Q&A and cloze formats
3. Include metadata (tags, difficulty)
4. Generate downloadable file
5. Preserve original formatting where possible

### Implementation Ideas

```typescript
function exportToMarkdown(tasks: Task[]): string {
  return tasks.map(task => {
    if (task.spec.type === "qa") {
      return `Q. ${task.spec.question}\nA. ${task.spec.answer}\n`;
    } else if (task.spec.type === "cloze") {
      // Reconstruct cloze syntax
      return reconstructCloze(task.spec);
    }
  }).join("\n");
}
```

### Success Criteria

- [ ] Exported markdown is valid
- [ ] Can be re-imported without loss
- [ ] File downloads in browser
- [ ] Handles special characters (escaping)
- [ ] Includes metadata as YAML front matter

---

## Bonus Challenges

### Challenge 1: Dark Mode

Add dark mode toggle to the app. Use React context for theme.

**Time:** 1 hour

### Challenge 2: Keyboard Shortcuts

Add keyboard shortcuts for review (Space = remember, Enter = forgot).

**Time:** 45 minutes

### Challenge 3: Task Search

Implement search functionality to find tasks by content.

**Time:** 1-2 hours

### Challenge 4: Export Analytics

Export review statistics as CSV for external analysis.

**Time:** 1 hour

---

## Getting Help

**Stuck?**
1. Re-read the requirements carefully
2. Check [CODE_TOURS.md](./CODE_TOURS.md) for similar patterns
3. Look at existing code for examples
4. Check [FAQ.md](./FAQ.md) for common issues

**Questions?**
- Open a GitHub discussion
- Comment on related issues
- Ask in your PR if you've started one

---

## What's Next?

After completing exercises:

1. **Make a real contribution:** [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)
2. **Explore advanced topics:** [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
3. **Help others:** Answer questions, review PRs

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
