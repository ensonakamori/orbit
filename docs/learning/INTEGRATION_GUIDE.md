# Integration Guide - Connecting Orbit to Your Workflow

**⏱️ Time:** 45-60 minutes
**🎯 Goal:** Learn how to integrate Orbit with websites, markdown, Anki, and APIs
**📅 Updated:** November 19, 2025
**🌉 Bridge:** You know React components. Now learn how to embed review sessions anywhere, import content from various sources, and programmatically interact with Orbit.

---

## Introduction

Orbit is designed to work everywhere:
- 📝 **Embedded in articles** (web component)
- 🗂️ **Generated from markdown** (for note-takers)
- 📚 **Imported from Anki** (for existing flashcard users)
- 🔌 **Controlled via API** (for developers)

This guide covers all integration methods.

---

## Table of Contents

1. [Web Component Integration](#web-component-integration)
2. [Markdown Ingestion](#markdown-ingestion)
3. [Anki Import](#anki-import)
4. [API Client](#api-client)
5. [Custom Integrations](#custom-integrations)

---

## Web Component Integration

### Overview

The web component lets publishers embed Orbit prompts directly in their articles. When readers finish an article, they can review the prompts immediately.

**Example:** Quantum Country (https://quantum.country) uses this to teach quantum computing.

### How It Works

```
┌──────────────────────────────┐
│  Publisher's Article         │
│                              │
│  Content about quantum...    │
│                              │
│  <orbit-reviewarea>          │  ← Embedded component
│    <orbit-prompt>            │
│      Q: What is superposition?│
│      A: A quantum state...   │
│    </orbit-prompt>           │
│  </orbit-reviewarea>         │
└──────────────────────────────┘

When rendered:
┌──────────────────────────────┐
│  [Review Session]            │  ← iframe from withorbit.com
│                              │
│  What is superposition?      │
│  [Show Answer]               │
└──────────────────────────────┘
```

**Architecture:**
1. Publisher includes `<script>` from `js.withorbit.com`
2. Script registers custom HTML elements
3. Elements render iframe from `withorbit.com`
4. iframe handles auth, storage, scheduling

**Why iframe?** Shared authentication across sites. If user reviews on site A, their progress carries to site B.

### Basic Usage

**1. Include the script:**

```html
<!DOCTYPE html>
<html>
<head>
  <script type="module" src="https://js.withorbit.com/embed.js"></script>
</head>
<body>
  <!-- Your article content -->
</body>
</html>
```

**2. Add prompts:**

**Q&A Prompt:**
```html
<orbit-prompt
  question="What is spaced repetition?"
  answer="A learning technique using increasing intervals between reviews"
></orbit-prompt>
```

**Cloze Prompt:**
```html
<orbit-prompt
  cloze="The {capital} of France is {Paris}"
></orbit-prompt>
```

**3. Add review area:**

```html
<!-- At the end of your article -->
<orbit-reviewarea></orbit-reviewarea>
```

### Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Introduction to Spaced Repetition</title>
  <script type="module" src="https://js.withorbit.com/embed.js"></script>
</head>
<body>
  <article>
    <h1>Introduction to Spaced Repetition</h1>

    <p>Spaced repetition is a learning technique that involves reviewing information at increasing intervals.</p>

    <orbit-prompt
      question="What is spaced repetition?"
      answer="A learning technique that involves reviewing information at increasing intervals"
    ></orbit-prompt>

    <h2>How It Works</h2>

    <p>When you successfully recall information, the interval increases. The forgetting curve is a model of how memory decays over time.</p>

    <orbit-prompt
      question="What happens when you successfully recall information in spaced repetition?"
      answer="The interval until the next review increases"
    ></orbit-prompt>

    <p>Hermann Ebbinghaus discovered the forgetting curve in 1885.</p>

    <orbit-prompt
      cloze="Hermann Ebbinghaus discovered the {forgetting curve} in {1885}"
    ></orbit-prompt>

    <h2>Review Session</h2>

    <p>Review what you've learned:</p>
    <orbit-reviewarea color="blue"></orbit-reviewarea>
  </article>
</body>
</html>
```

### Customization

**Color themes:**
```html
<orbit-reviewarea color="cyan"></orbit-reviewarea>
<!-- Options: blue, cyan, green, pink, purple, red, violet, yellow, orange -->
```

**Auto-start review:**
```html
<orbit-reviewarea use-embedded-review-area-in-document-context></orbit-reviewarea>
```

### Data Storage

**Where prompts are stored:**
1. User's browser (IndexedDB)
2. User's Orbit account (Firestore) - if signed in
3. Synced across devices

**User can:**
- ✅ Review prompts later in Orbit app
- ✅ See prompts from multiple articles in one session
- ✅ Track progress over time

### Deployment

**File:** `packages/web-component/`

**Build:**
```bash
cd packages/web-component
bun run build
```

**Output:** `dist/embed.js` (single ES module)

**Deploy:**
```bash
bun run deploy
```

**Hosted at:** `https://js.withorbit.com/embed.js`

### Security Considerations

**Cross-origin iframes:**
- ✅ iframe sandboxed (limited permissions)
- ✅ Communication via postMessage only
- ✅ User data stays in Orbit domain

**Privacy:**
- ❌ Publisher cannot access user's review data
- ❌ Publisher cannot track which prompts user reviews
- ✅ User controls all data

---

## Markdown Ingestion

### Overview

Create flashcards directly from markdown notes. Perfect for Obsidian, Notion, Bear, Roam Research users.

**Syntax:**
- `Q: Question` / `A: Answer` for Q&A prompts
- `{word}` for cloze deletions

### Q&A Syntax

**Markdown:**
```markdown
# Introduction to React

React is a JavaScript library for building user interfaces.

Q: What is React?
A: A JavaScript library for building user interfaces

Components are the building blocks of React applications.

Q: What are the building blocks of React applications?
A: Components
```

**Generated tasks:**
- Task 1: "What is React?" → "A JavaScript library for building user interfaces"
- Task 2: "What are the building blocks of React applications?" → "Components"

### Cloze Syntax

**Markdown:**
```markdown
The {capital} of France is {Paris}.

React was created by {Facebook} in {2013}.

The three core concepts of React are {components}, {props}, and {state}.
```

**Generated tasks:**
- Task 1: "The {...} of France is Paris" (answer: capital)
- Task 2: "The capital of France is {...}" (answer: Paris)
- Task 3: "React was created by {...} in 2013" (answer: Facebook)
- Task 4: "React was created by Facebook in {...}" (answer: 2013)
- Task 5: "The three core concepts of React are {...}, props, and state" (answer: components)
- Task 6: "The three core concepts of React are components, {...}, and state" (answer: props)
- Task 7: "The three core concepts of React are components, props, and {...}" (answer: state)

### Implementation

**File:** [`packages/interpreter/src/interpreters/markdown/MarkdownInterpreter.ts`](../../packages/interpreter/src/interpreters/markdown/MarkdownInterpreter.ts)

```typescript
export class MarkdownInterpreter implements Interpreter {
  async interpret(files: InterpretableFile[]): Promise<Ingestible> {
    const sources = await Promise.all(
      files.map(async (file): Promise<IngestibleSource> => {
        // 1. Parse markdown AST
        const root = await parseMarkdown(file.content);

        // 2. Find all prompts (Q&A and cloze)
        const prompts = findAllPrompts(root);

        // 3. Extract note title
        const noteTitle = getNoteTitle(root);

        // 4. Convert prompts to tasks
        return {
          identifier: file.path,
          title: noteTitle ?? file.name,
          items: prompts.map((prompt): IngestibleItem => {
            const spec = convertPromptToTaskSpec(prompt);
            const identifier = this._hasher.hash(spec);
            return { identifier, spec };
          }),
        };
      })
    );

    return { sources };
  }
}
```

### Markdown Parser

**File:** [`packages/interpreter/src/interpreters/markdown/markdown.ts`](../../packages/interpreter/src/interpreters/markdown/markdown.ts)

**Uses:**
- `remark-parse` - Markdown parser
- `remark-wiki-link` - Support `[[WikiLinks]]`
- `remark-math` - Support math equations
- Custom plugins for Q&A and cloze syntax

**Processing pipeline:**
```
Markdown text
    ↓
remark-parse (parse to AST)
    ↓
Custom plugins (detect Q&A, cloze)
    ↓
AST with prompt nodes
    ↓
Extract prompts
    ↓
Convert to TaskSpec
    ↓
Ingestible format
```

### Using Markdown Ingestion

**Option 1: CLI (not included in repo)**
```bash
# Hypothetical CLI usage
orbit ingest notes.md
```

**Option 2: Programmatic**
```typescript
import { MarkdownInterpreter } from "@withorbit/interpreter";
import { Hasher } from "@withorbit/hasher";

const interpreter = new MarkdownInterpreter(new Hasher());

const files = [{
  path: "/notes/react.md",
  name: "React Notes",
  content: `
Q: What is React?
A: A JavaScript library for building UIs
  `
}];

const ingestible = await interpreter.interpret(files);

// Now ingest into Orbit
for (const source of ingestible.sources) {
  for (const item of source.items) {
    const event: TaskIngestedEvent = {
      type: EventType.TaskIngested,
      id: generateEventID(),
      timestampMillis: Date.now(),
      taskID: item.identifier,
      task: {
        id: item.identifier,
        spec: item.spec,
        componentStates: initialComponentStates,
        provenance: {
          url: source.url,
          title: source.title,
          sourceType: "markdown",
        },
        isDeleted: false,
        metadata: {},
      },
    };

    await eventStore.ingestEvents([event]);
  }
}
```

### Advanced Markdown Features

**1. Nested clozes:**
```markdown
The {React {useState}} hook returns an {array with two elements}.
```
Generates: "useState", "array with two elements"

**2. Math support:**
```markdown
The quadratic formula is {$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$}
```

**3. Images:**
```markdown
Q: What does this diagram show?
![Diagram](./diagram.png)

A: The React component lifecycle
```

**4. Wiki links:**
```markdown
Q: How do [[React Hooks]] work?
A: They let you use state in function components
```

### Provenance Tracking

Each ingested task tracks its source:

```typescript
interface TaskProvenance {
  url?: string;              // If from web
  title?: string;            // Note title
  sourceType: "markdown";    // Source type
  filePath?: string;         // Original file path
  ingestTimestampMillis: number;
  metadata?: Record<string, string>;
}
```

**Benefits:**
- Re-sync from source (update tasks when markdown changes)
- Show source context during reviews
- Group tasks by source

---

## Anki Import

### Overview

Import existing Anki decks (`.apkg` files) into Orbit.

**⚠️ Note:** This is a non-production-ready feature. Some Anki features may not translate perfectly to Orbit.

### What Gets Imported

**✅ Supported:**
- Basic cards (front/back)
- Cloze deletions
- Review history (for scheduling)
- Media (images, audio)
- Decks and tags

**❌ Not supported:**
- Anki-specific card types (e.g., reverse cards)
- Advanced formatting
- Add-ons
- Custom card templates

### Anki Package Structure

**File:** `collection.apkg` (actually a ZIP file)

```
collection.apkg (unzipped)
├── collection.anki2        # SQLite database
├── media                   # JSON manifest
├── 0                       # Media file
├── 1                       # Media file
└── ...
```

### Import Process

**File:** [`packages/anki-import/src/ankiPkg/ankiCollection.ts`](../../packages/anki-import/src/ankiPkg/ankiCollection.ts)

```typescript
export async function readAnkiCollectionPackage<R>(
  collectionPath: string,
  continuation: (
    handle: AnkiCollectionDBHandle,
    mediaManifest: MediaManifest | null,
    attachmentIDsToExtractedPaths: { [key: string]: string },
  ) => Promise<R>,
): Promise<R> {
  const workingDir = path.resolve(os.tmpdir(), `anki-import-${Date.now()}`);
  await fs.promises.mkdir(workingDir, { recursive: true });

  // 1. Extract .apkg (it's a ZIP)
  const collectionReadStream = fs
    .createReadStream(collectionPath)
    .pipe(unzip.Parse())
    .on("entry", (entry: unzip.Entry) => {
      if (entry.path === "collection.anki2") {
        // Extract SQLite database
      } else if (entry.path === "media") {
        // Extract media manifest
      } else {
        // Extract media files
      }
    });

  await Promise.all(promises);

  // 2. Open SQLite database
  const database = await sqlite.open({
    filename: ankiCollectionWritePath,
    driver: sqlite3.Database,
  });

  // 3. Process with continuation
  return await continuation(database, mediaManifest, attachmentIDsToExtractedPaths);
}
```

### Reading Anki Data

**Notes table:**
```typescript
export function readNotes(
  handle: AnkiCollectionDBHandle,
  visitor: (row: Note) => Promise<void>,
): Promise<unknown> {
  return readRows(handle, "notes", visitor);
}

interface Note {
  id: number;
  guid: string;
  mid: number;          // Model ID (card type)
  mod: number;          // Last modified
  usn: number;          // Update sequence number
  tags: string;         // Space-separated tags
  flds: string;         // Fields (tab-separated)
  sfld: string;         // Sort field
  csum: number;         // Checksum
  flags: number;
  data: string;
}
```

**Cards table:**
```typescript
export function readCards(
  handle: AnkiCollectionDBHandle,
  visitor: (row: Card) => Promise<void>,
): Promise<unknown> {
  return readRows(handle, "cards", visitor);
}

interface Card {
  id: number;
  nid: number;         // Note ID
  did: number;         // Deck ID
  ord: number;         // Ordinal (which card of the note)
  mod: number;
  usn: number;
  type: number;        // 0=new, 1=learning, 2=review, 3=relearning
  queue: number;       // -3=user buried, -2=sched buried, -1=suspended, 0=new, 1=learning, 2=review, 3=in learning, 4=preview
  due: number;         // Due date (days for review, seconds for learning)
  ivl: number;         // Interval (days)
  factor: number;      // Ease factor (2500 = 250%)
  reps: number;        // Number of reviews
  lapses: number;      // Number of lapses
  left: number;        // Reviews left today
  odue: number;        // Original due (for filtered decks)
  odid: number;        // Original deck ID
  flags: number;
  data: string;
}
```

**Review log:**
```typescript
export function readLogs(
  handle: AnkiCollectionDBHandle,
  visitor: (row: Log) => Promise<void>,
): Promise<unknown> {
  return readRows(handle, "revlog", visitor);
}

interface Log {
  id: number;
  cid: number;         // Card ID
  usn: number;
  ease: number;        // Button pressed (1=again, 2=hard, 3=good, 4=easy)
  ivl: number;         // Interval after review
  lastIvl: number;     // Interval before review
  factor: number;      // Ease factor
  time: number;        // Time taken (milliseconds)
  type: number;        // 0=learning, 1=review, 2=relearn, 3=filtered, 4=manual
}
```

### Conversion to Orbit

**1. Convert Anki card to Orbit task:**
```typescript
function convertAnkiNoteToOrbitTask(
  note: Note,
  model: Model,
): Task {
  // Parse fields (tab-separated)
  const fields = note.flds.split("\x1f");

  // For basic cards: field 0 = front, field 1 = back
  const front = fields[0];
  const back = fields[1];

  // Create Q&A task
  const spec: TaskSpec = {
    type: TaskSpecType.Memory,
    content: {
      type: TaskContentType.QA,
      body: {
        text: stripHTML(front),  // Remove HTML tags
        attachments: extractAttachments(front),
      },
      answer: {
        text: stripHTML(back),
        attachments: extractAttachments(back),
      },
    },
  };

  // Generate task ID from Anki GUID
  const taskID = generateTaskIDFromAnkiGUID(note.guid);

  return {
    id: taskID,
    spec,
    componentStates: {
      main: computeComponentStateFromCard(card),
    },
    provenance: {
      sourceType: "anki",
      metadata: {
        ankiNoteID: note.id.toString(),
        ankiDeck: getDeckName(card.did),
      },
    },
    isDeleted: false,
    metadata: {
      tags: note.tags.trim(),
    },
  };
}
```

**2. Convert scheduling data:**
```typescript
function computeComponentStateFromCard(card: Card): TaskComponentState {
  // Convert Anki interval to milliseconds
  const intervalMillis = card.ivl * 24 * 60 * 60 * 1000;

  // Convert due date
  const dueTimestampMillis = card.due * 24 * 60 * 60 * 1000;

  return {
    createdAtTimestampMillis: card.id,  // Anki card IDs are timestamps
    lastRepetitionTimestampMillis: card.mod * 1000,
    intervalMillis: intervalMillis,
    dueTimestampMillis: dueTimestampMillis,
  };
}
```

**3. Import review history:**
```typescript
function convertAnkiLogToOrbitEvent(log: Log): TaskRepetitionEvent {
  return {
    type: EventType.TaskRepetition,
    id: generateEventID(),
    timestampMillis: log.id,
    taskID: getTaskIDForCard(log.cid),
    componentID: "main",
    outcome: log.ease >= 3 ? "remembered" : "forgotten",
  };
}
```

### Usage Example

```typescript
import { readAnkiCollectionPackage } from "@withorbit/anki-import";

await readAnkiCollectionPackage(
  "./my-deck.apkg",
  async (handle, mediaManifest, attachments) => {
    // Read all notes
    const notes: Note[] = [];
    await readNotes(handle, async (note) => {
      notes.push(note);
    });

    // Read collection metadata
    const collection = await readCollection(handle);

    // Convert to Orbit tasks
    for (const note of notes) {
      const model = collection.models[note.mid];
      const task = convertAnkiNoteToOrbitTask(note, model);

      // Ingest into Orbit
      const event: TaskIngestedEvent = {
        type: EventType.TaskIngested,
        id: generateEventID(),
        timestampMillis: Date.now(),
        taskID: task.id,
        task: task,
      };

      await eventStore.ingestEvents([event]);
    }

    console.log(`Imported ${notes.length} notes from Anki`);
  }
);
```

### Limitations

**HTML stripping:** Anki allows rich HTML. Orbit supports basic markdown. Complex formatting may be lost.

**Card types:** Anki has many card types (basic, reversed, cloze, etc.). Orbit has Q&A and cloze. Some types need manual conversion.

**Add-ons:** Anki add-ons won't work in Orbit.

**Recommended workflow:**
1. Export from Anki as `.apkg`
2. Import into Orbit
3. Review imported cards
4. Manually fix any formatting issues
5. Continue using Orbit

---

## API Client

### Overview

Programmatically interact with Orbit's REST API.

**Use cases:**
- Build custom clients
- Automate task creation
- Export data for analysis
- Integrate with other tools

### Installation

```bash
bun add @withorbit/api-client
```

### Basic Usage

**File:** [`packages/api-client/src/orbitAPIClient.ts`](../../packages/api-client/src/orbitAPIClient.ts)

```typescript
import { OrbitAPIClient } from "@withorbit/api-client";

// Create client with authentication
const client = new OrbitAPIClient(
  async () => ({
    token: await getAuthToken(),  // Your auth logic
  })
);

// List events
const { events } = await client.listEvents2();

// Store events
await client.putEvents2({
  events: [myNewEvent],
});

// Get tasks
const { tasks } = await client.getTasks2([taskID1, taskID2]);

// Upload attachment
await client.putAttachment2(
  attachmentID,
  "image/png",
  fileBytes
);

// Download attachment
const { contents, mimeType } = await client.getAttachment2(attachmentID);
```

### Authentication

**Two methods:**

**1. ID Token (client-side):**
```typescript
import { getAuth } from "firebase/auth";

async function getAuthToken() {
  const auth = getAuth();
  const user = auth.currentUser;
  if (!user) throw new Error("Not authenticated");

  return { token: await user.getIdToken() };
}

const client = new OrbitAPIClient(getAuthToken);
```

**2. Session Cookie (server-side):**
```typescript
async function getAuthToken() {
  return {
    cookie: "__session=abc123xyz",
  };
}

const client = new OrbitAPIClient(getAuthToken);
```

### API Methods

**Events:**
```typescript
// List events
interface ListEventsQuery {
  afterID?: EventID;    // Pagination cursor
  limit?: number;       // Max results
  entityID?: EntityID;  // Filter by entity
}

const response = await client.listEvents2({
  limit: 100,
  afterID: lastEventID,
});

// Store events
await client.putEvents2({
  events: [
    {
      type: EventType.TaskRepetition,
      id: generateEventID(),
      timestampMillis: Date.now(),
      taskID: myTaskID,
      componentID: "main",
      outcome: "remembered",
    },
  ],
});
```

**Tasks:**
```typescript
// Bulk get tasks
const response = await client.getTasks2([
  taskID1,
  taskID2,
  taskID3,
]);

const tasks = response.tasks;  // Map<TaskID, Task>
```

**Attachments:**
```typescript
// Upload image
const imageBytes = new Uint8Array([...]); // Your image data

await client.putAttachment2(
  attachmentID,
  "image/png",
  imageBytes
);

// Download image
const { contents, mimeType } = await client.getAttachment2(attachmentID);

// Save to file
await fs.promises.writeFile("./image.png", contents);
```

**Batch upload from URLs:**
```typescript
await client.ingestAttachmentsFromURLs2([
  {
    id: attachmentID1,
    url: "https://example.com/image1.png",
  },
  {
    id: attachmentID2,
    url: "https://example.com/image2.jpg",
  },
]);
```

### Custom API Integration

**Example: Sync with Notion**

```typescript
import { OrbitAPIClient } from "@withorbit/api-client";
import { Client as NotionClient } from "@notionhq/client";

const orbit = new OrbitAPIClient(getAuthToken);
const notion = new NotionClient({ auth: process.env.NOTION_TOKEN });

// Fetch Notion database
const database = await notion.databases.query({
  database_id: "your-database-id",
});

// Convert Notion pages to Orbit tasks
for (const page of database.results) {
  const properties = page.properties;

  const spec: TaskSpec = {
    type: TaskSpecType.Memory,
    content: {
      type: TaskContentType.QA,
      body: {
        text: properties.Question.title[0].plain_text,
        attachments: [],
      },
      answer: {
        text: properties.Answer.rich_text[0].plain_text,
        attachments: [],
      },
    },
  };

  const taskID = generateTaskID();
  const event: TaskIngestedEvent = {
    type: EventType.TaskIngested,
    id: generateEventID(),
    timestampMillis: Date.now(),
    taskID,
    task: {
      id: taskID,
      spec,
      componentStates: initialComponentStates,
      provenance: {
        url: page.url,
        title: page.properties.Name.title[0].plain_text,
        sourceType: "notion",
      },
      isDeleted: false,
      metadata: {},
    },
  };

  await orbit.putEvents2({ events: [event] });
}

console.log("Synced Notion to Orbit!");
```

### Type Safety

The API client is fully typed:

```typescript
// TypeScript knows the exact shape of requests and responses
const response = await client.listEvents2({
  limit: 10,
  afterID: "abc123" as EventID,  // Type-checked!
});

// response.events is Event[]
for (const event of response.events) {
  if (event.type === EventType.TaskRepetition) {
    // TypeScript narrows to TaskRepetitionEvent
    console.log(event.outcome);  // "remembered" | "forgotten"
  }
}
```

---

## Custom Integrations

### Cross-Platform Sync

**How it works:**

```
Mobile App                Web App
    |                        |
    |-- putEvents() -------->|
    |                        |
    |                  Firebase Backend
    |                        |
    |                  [Events stored]
    |                        |
    |<----- listEvents() ----|
    |                        |
 [Local DB]             [IndexedDB]
```

**Sync algorithm:**
1. Get latest event timestamp from local storage
2. Fetch events after that timestamp from backend
3. Apply events to local state
4. Upload any local events not yet synced

**Implementation:**

```typescript
async function syncWithBackend(
  localStore: DatabaseBackend,
  apiClient: OrbitAPIClient,
): Promise<void> {
  // 1. Get last sync timestamp
  const lastSyncTimestamp = await localStore.getMetadataValue("lastSyncTimestamp");

  // 2. Fetch new events from backend
  const remoteEvents = await apiClient.listEvents2({
    afterTimestamp: lastSyncTimestamp,
  });

  // 3. Apply to local store
  for (const event of remoteEvents.events) {
    await localStore.updateEntities([event], transformer);
  }

  // 4. Upload local events
  const localEvents = await localStore.listEvents({
    predicate: ["synced", "=", false],
  });

  if (localEvents.length > 0) {
    await apiClient.putEvents2({ events: localEvents });

    // Mark as synced
    await localStore.setMetadataValues(
      localEvents.map((e) => [`${e.id}:synced`, "true"])
    );
  }

  // 5. Update last sync timestamp
  await localStore.setMetadataValue("lastSyncTimestamp", Date.now().toString());
}
```

### Building a Custom Client

**Example: CLI tool**

```typescript
#!/usr/bin/env bun

import { OrbitAPIClient } from "@withorbit/api-client";
import { generateTaskID, EventType } from "@withorbit/core";

const client = new OrbitAPIClient(async () => ({
  token: process.env.ORBIT_API_TOKEN,
}));

// Add task from command line
async function addTask(question: string, answer: string) {
  const taskID = generateTaskID();

  const event = {
    type: EventType.TaskIngested,
    id: generateEventID(),
    timestampMillis: Date.now(),
    taskID,
    task: {
      id: taskID,
      spec: {
        type: TaskSpecType.Memory,
        content: {
          type: TaskContentType.QA,
          body: { text: question, attachments: [] },
          answer: { text: answer, attachments: [] },
        },
      },
      componentStates: initialComponentStates,
      provenance: { sourceType: "cli" },
      isDeleted: false,
      metadata: {},
    },
  };

  await client.putEvents2({ events: [event] });
  console.log(`✅ Added task: ${question}`);
}

// Usage: orbit add "What is React?" "A JavaScript library for building UIs"
const [_node, _script, command, question, answer] = process.argv;

if (command === "add") {
  await addTask(question, answer);
}
```

### Webhooks (Future)

**Not currently supported, but could be added:**

```typescript
// Hypothetical webhook registration
await client.registerWebhook({
  url: "https://myapp.com/webhook",
  events: ["TaskRepetition", "TaskIngested"],
});

// Your webhook endpoint
app.post("/webhook", (req, res) => {
  const event = req.body;

  if (event.type === "TaskRepetition") {
    // Log review to your analytics
    analytics.track("review", {
      taskID: event.taskID,
      outcome: event.outcome,
    });
  }

  res.status(200).send("OK");
});
```

---

## Summary

**Integration Methods:**

| Method | Use Case | Complexity |
|--------|----------|-----------|
| **Web Component** | Embed in articles | 🟢 Easy |
| **Markdown** | Generate from notes | 🟡 Medium |
| **Anki Import** | Migrate existing decks | 🔴 Complex |
| **API Client** | Build custom apps | 🟡 Medium |

**Key Concepts:**

✅ **Web Components** - Embed Orbit anywhere with HTML
✅ **Markdown Syntax** - Q&A and cloze in plain text
✅ **Anki Compatibility** - Import existing flashcards
✅ **Type-Safe API** - Full TypeScript support
✅ **Cross-Platform Sync** - Data everywhere

**Architecture:**

```
┌─────────────────┐
│  Your Content   │
│  (Article,      │
│   Markdown,     │
│   Anki, API)    │
└────────┬────────┘
         │
         ↓
┌─────────────────┐
│  Interpreter /  │
│  Web Component  │
│  / API Client   │
└────────┬────────┘
         │
         ↓
┌─────────────────┐
│  Orbit Core     │
│  (Events,       │
│   Tasks,        │
│   Scheduling)   │
└────────┬────────┘
         │
         ↓
┌─────────────────┐
│  Storage        │
│  (IndexedDB,    │
│   Firestore)    │
└─────────────────┘
```

---

## Next Steps

**Explore deeper:**
- [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) - Complete API reference
- [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md) - Step-by-step recipes
- [BACKEND_ARCHITECTURE.md](./BACKEND_ARCHITECTURE.md) - Server-side details

**Try it:**
- Embed Orbit in a blog post
- Create flashcards from your markdown notes
- Import an Anki deck
- Build a custom integration

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Understanding:** You now know how to integrate Orbit with any workflow!
