# Backend Architecture - Firebase Serverless System

**⏱️ Time:** 60-90 minutes
**🎯 Goal:** Master Orbit's Firebase backend architecture
**📅 Updated:** November 19, 2025
**🌉 Bridge:** You know React components and state management. Now let's learn how the backend mirrors these patterns with serverless functions and cloud databases.

---

## Introduction

Welcome to the backend! If you're coming from React, you already understand more than you think:

- **Cloud Functions** = Event handlers (like onClick, but for HTTP requests, database changes, scheduled tasks)
- **Firestore** = Global state store (like Redux, but persistent and shared across users)
- **Authentication** = User context (like React Context, but for auth)
- **Pub/Sub** = Event emitter (like EventEmitter, but distributed)

🧠 **Mental Model:** The backend is a giant, distributed React app. Instead of UI events, you handle network events. Instead of component state, you have database state. Instead of local computation, you have cloud functions.

---

## Table of Contents

1. [Serverless Architecture Overview](#serverless-architecture-overview)
2. [Firebase Cloud Functions](#firebase-cloud-functions)
3. [Firestore Database](#firestore-database)
4. [Authentication & Authorization](#authentication--authorization)
5. [Cloud Storage](#cloud-storage)
6. [Email Notifications](#email-notifications)
7. [BigQuery Analytics](#bigquery-analytics)
8. [Pub/Sub Messaging](#pubsub-messaging)
9. [API Architecture](#api-architecture)
10. [Security Patterns](#security-patterns)
11. [Testing & Emulators](#testing--emulators)
12. [Deployment](#deployment)

---

## Serverless Architecture Overview

### What is Serverless?

**Traditional Server:**
```
You manage:
├── Server hardware (EC2, VPS)
├── Operating system
├── Runtime (Node.js)
├── Load balancing
├── Auto-scaling
├── Monitoring
└── Security patches
```

**Serverless:**
```
You manage:
└── Code (that's it!)

Firebase manages:
├── Servers
├── Scaling (0 to millions of requests)
├── Load balancing
├── Security
├── Monitoring
└── Uptime
```

💡 **Aha Moment:** You write functions. Firebase runs them. You pay only when functions execute.

### Orbit's Backend Stack

```
Firebase Backend
├── Cloud Functions (serverless compute)
│   ├── HTTP triggers (REST API)
│   ├── Auth triggers (user lifecycle)
│   └── Pub/Sub triggers (async tasks)
│
├── Firestore (NoSQL database)
│   ├── Documents and collections
│   ├── Real-time sync
│   └── Transactions
│
├── Authentication (user management)
│   ├── Email/password
│   ├── Google OAuth
│   └── Custom tokens
│
├── Cloud Storage (file storage)
│   └── Attachments (images, audio)
│
├── Pub/Sub (message queue)
│   └── Async task processing
│
└── BigQuery (analytics)
    └── Event logging
```

### Directory Structure

```
packages/backend/
├── src/
│   ├── firebaseFunctions/      # Cloud Functions
│   │   ├── api.ts              # Main REST API
│   │   ├── onUserCreate.ts     # Auth trigger
│   │   └── notifier/           # Notification system
│   │
│   ├── api/                    # API route handlers
│   │   ├── events.ts           # Event endpoints
│   │   ├── tasks.ts            # Task endpoints
│   │   ├── attachments.ts      # Attachment endpoints
│   │   └── internal/           # Internal APIs
│   │
│   ├── db/                     # Database layer
│   │   ├── firestoreDatabaseBackend.ts
│   │   ├── firebaseAuth.ts
│   │   └── userMetadata.ts
│   │
│   ├── email/                  # Email service
│   │   ├── mailjet.ts          # Mailjet integration
│   │   └── types.ts
│   │
│   ├── notifications/          # Notification logic
│   │   ├── reviewSessionEmails.ts
│   │   └── processUserNotification.ts
│   │
│   ├── logging/                # Analytics
│   │   └── bigQuery.ts
│   │
│   └── fileStorageService/     # Cloud Storage
│       └── googleCloudFileStorageService.ts
│
├── firebase.json               # Firebase config
├── firestore.rules             # Security rules
└── firestore.indexes.json      # Database indexes
```

---

## Firebase Cloud Functions

### The Basics

**File:** [`packages/backend/src/index.ts`](../../packages/backend/src/index.ts)

```typescript
// Each export = one cloud function
export { api } from "./firebaseFunctions/api.js";
export { default as onUserCreate } from "./firebaseFunctions/onUserCreate.js";
export { updateNotificationSettings } from "./firebaseFunctions/updateNotificationSettings.js";
export * from "./firebaseFunctions/notifier/index.js";
```

**Deploy:**
```bash
cd packages/backend
bun run deploy
```

**Result:**
```
Functions deployed:
✓ https://us-central1-myproject.cloudfunctions.net/api
✓ https://us-central1-myproject.cloudfunctions.net/onUserCreate
✓ https://us-central1-myproject.cloudfunctions.net/updateNotificationSettings
```

### HTTP Triggers (REST API)

**File:** [`packages/backend/src/firebaseFunctions/api.ts`](../../packages/backend/src/firebaseFunctions/api.ts)

```typescript
import functions from "firebase-functions";
import { createAPIApp } from "../api.js";

// Create Express app wrapped as Cloud Function
export const api = functions
  .runWith({ memory: "1GB" })  // Configure resources
  .https.onRequest(createAPIApp());
```

**How it works:**
1. User makes HTTP request: `POST /api/events`
2. Firebase routes to `api` function
3. Express app handles the route
4. Response sent back to user

**Express App:** [`packages/backend/src/api.ts`](../../packages/backend/src/api.ts)

```typescript
export function createAPIApp(): express.Application {
  const app = express();

  // Middleware
  app.use(corsHandler);
  app.use(cookieParser());

  // Routes
  createTypedRouter<OrbitAPI.Spec>(app, routeValidator, {
    "/attachments/ingestFromURLs": {
      POST: ingestAttachmentsFromURLs,
    },
    "/attachments/:id": {
      GET: getAttachment,
      POST: storeAttachment,
    },
    "/events": {
      PATCH: storeEvents,  // Save events
      GET: listEvents,     // Fetch events
    },
    "/tasks/bulkGet": {
      POST: bulkGetTasks,
    },
  });

  return app;
}
```

🌉 **Bridge from React:** This is like React Router, but for backend routes. Each route = a handler function.

### Auth Triggers (User Lifecycle)

**File:** [`packages/backend/src/firebaseFunctions/onUserCreate.ts`](../../packages/backend/src/firebaseFunctions/onUserCreate.ts)

```typescript
const onUserCreate = functions.auth.user().onCreate(async (user, context) => {
  const userID = user.uid;
  if (!user.email) {
    throw new Error(`New user has no email address: ${userID}`);
  }

  const registrationTimestampMillis = Date.parse(context.timestamp);

  // Save metadata to Firestore
  await updateUserMetadata(userID, {
    registrationTimestampMillis,
  });

  // Log to analytics
  await sharedLoggingService.logUserEvent({
    userID: userID,
    timestamp: registrationTimestampMillis,
    eventName: "registration",
    emailAddress: user.email,
  });

  // Send welcome email
  await getDefaultEmailService().sendEmail(user.email, welcomeEmailSpec);
});
```

**When it runs:** Automatically when a new user signs up.

**Use cases:**
- Send welcome email
- Create user profile
- Initialize default data
- Log analytics event

### Pub/Sub Triggers (Async Tasks)

**File:** [`packages/backend/src/firebaseFunctions/notifier/notificationScheduler.ts`](../../packages/backend/src/firebaseFunctions/notifier/)

```typescript
// Run every day at 9am UTC
export const notificationScheduler = functions.pubsub
  .schedule("0 9 * * *")
  .onRun(async () => {
    // Find users who need review reminders
    const usersToNotify = await findUsersWithDueReviews();

    // Queue notification tasks
    for (const user of usersToNotify) {
      await pubsub.topic("process-user-notification").publish({
        userID: user.id,
      });
    }
  });

// Process individual user notification
export const processUserNotificationSubscriber = functions.pubsub
  .topic("process-user-notification")
  .onPublish(async (message) => {
    const { userID } = message.json;
    await processUserNotification(userID);
  });
```

**Pattern:**
1. Scheduler function runs daily
2. Publishes messages to topic (one per user)
3. Worker functions process messages in parallel
4. Scales automatically (1 function instance per message)

🧠 **Mental Model:** Like `Promise.all()`, but distributed across thousands of servers.

---

## Firestore Database

### Document-Collection Model

**SQL (traditional):**
```sql
-- Rows and columns
users
├── id
├── email
└── name

events
├── id
├── user_id (foreign key)
├── type
└── timestamp
```

**Firestore (NoSQL):**
```
users/{userID}
  ├── email: string
  ├── name: string
  ├── registrationTimestampMillis: number
  │
  ├── events/{eventID}
  │   ├── orderedID: string
  │   └── event: {
  │       ├── id: string
  │       ├── type: string
  │       ├── timestampMillis: number
  │       └── ...eventData
  │     }
  │
  └── entities/{entityID}
      ├── orderedID: string
      ├── entity: { ...taskData }
      ├── lastEventID: string
      └── lastEventTimestampMillis: number
```

**Key differences:**
- ✅ Documents contain nested data (not normalized)
- ✅ Sub-collections group related data
- ✅ No JOINs needed (data is denormalized)
- ❌ No foreign keys
- ❌ Limited query capabilities (compared to SQL)

### Reading Data

**File:** [`packages/backend/src/db/firestoreDatabaseBackend.ts`](../../packages/backend/src/db/firestoreDatabaseBackend.ts:44)

```typescript
async getEvents<E extends Event, ID extends EventID>(
  eventIDs: ID[],
): Promise<Map<ID, E>> {
  // Get collection reference
  const collectionRef = this._getEventCollectionRef<E>();

  // Fetch documents by ID
  const refs = eventIDs.map((id) => collectionRef.doc(id));
  const snapshots = await this._database.getAll(...refs);

  // Convert to Map
  const output = new Map<ID, E>();
  for (const doc of snapshots) {
    if (doc.exists) {
      const data = doc.data();
      output.set(data.event.id as ID, data.event);
    }
  }
  return output;
}
```

### Writing Data (Transactions)

```typescript
async updateEntities<E extends Entity>(
  events: EventForEntity<E>[],
  transformer: (
    eventsPendingSave: EventForEntity<E>[],
    entityRecordMap: Map<IDOfEntity<E>, DatabaseBackendEntityRecord<E>>,
  ) => Promise<Map<IDOfEntity<E>, DatabaseBackendEntityRecord<E>>>,
): Promise<void> {
  // ALL operations inside transaction = atomic
  await this._database.runTransaction(async (tx) => {
    // 1. Read current entity state
    const entityIDs = new Set(events.map(({ entityID }) => entityID));
    const entityDocs = await this._getByID(
      this._getEntityCollectionRef(),
      [...entityIDs],
      (ids) => tx.getAll(...ids),  // Read within transaction
    );

    // 2. Compute new state
    const oldEntityRecordMap = getEntityRecordMapFromFirestoreDocs(entityDocs);
    const newEntityRecordMap = await transformer(events, oldEntityRecordMap);

    // 3. Write new state
    for (const [id, newRecord] of newEntityRecordMap) {
      const ref = this._getEntityRef(id);
      tx.set(ref, getEntityDocumentFromRecord(newRecord));
    }

    // 4. Write events
    for (const event of events) {
      const ref = this._getEventRef(event.id);
      tx.create(ref, {
        orderedID: this._orderedIDGenerator.getOrderedID(),
        event: event,
      });
    }
  });
  // If any operation fails, entire transaction rolls back
}
```

**Key insight:** Transactions ensure consistency. Either all writes succeed or all fail.

### Querying Data

```typescript
async listEvents(query: DatabaseEventQuery): Promise<Event[]> {
  let firestoreQuery = this._getEventCollectionRef();

  // Filter by predicate
  if (query.predicate) {
    firestoreQuery = firestoreQuery.where(
      `event.entityID`,
      "==",
      query.predicate[2],
    );
  }

  // Order by orderedID (for pagination)
  firestoreQuery = firestoreQuery.orderBy("orderedID");

  // Pagination
  if (query.afterID) {
    const afterDoc = await this._getEventRef(query.afterID).get();
    firestoreQuery = firestoreQuery.startAfter(afterDoc);
  }

  // Limit
  if (query.limit) {
    firestoreQuery = firestoreQuery.limit(query.limit);
  }

  // Execute
  const snapshot = await firestoreQuery.get();
  return snapshot.docs.map((doc) => doc.data().event);
}
```

**Pagination pattern:**
1. Order by a field (`orderedID`)
2. Use `startAfter(lastDoc)` for cursor-based pagination
3. Limit results per page

### Indexes

**File:** `packages/backend/firestore.indexes.json`

```json
{
  "indexes": [
    {
      "collectionGroup": "events",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "event.entityID", "order": "ASCENDING" },
        { "fieldPath": "orderedID", "order": "ASCENDING" }
      ]
    }
  ]
}
```

**Why indexes?** Firestore requires an index for every unique query pattern.

**Deploy indexes:**
```bash
firebase deploy --only firestore:indexes
```

---

## Authentication & Authorization

### Firebase Authentication

**User creation:** Handled by Firebase Auth SDK (client-side)

```typescript
// Client-side (web/mobile)
const credential = await signInWithEmailAndPassword(
  auth,
  email,
  password
);
const user = credential.user;
```

**Backend verification:** Extract user from request

**File:** [`packages/backend/src/api/util/authenticateRequest.ts`](../../packages/backend/src/api/util/authenticateRequest.ts)

```typescript
export async function authenticateRequest(
  request: express.Request,
): Promise<{ userID: string } | null> {
  // Check for session cookie
  const sessionCookie = request.cookies?.__session;
  if (sessionCookie) {
    try {
      const decodedToken = await admin.auth().verifySessionCookie(sessionCookie);
      return { userID: decodedToken.uid };
    } catch (error) {
      // Invalid cookie
    }
  }

  // Check for Authorization header
  const authHeader = request.headers.authorization;
  if (authHeader?.startsWith("Bearer ")) {
    const idToken = authHeader.split("Bearer ")[1];
    try {
      const decodedToken = await admin.auth().verifyIdToken(idToken);
      return { userID: decodedToken.uid };
    } catch (error) {
      // Invalid token
    }
  }

  return null;  // Not authenticated
}
```

### Authorization Pattern

```typescript
// Route handler
export const storeEvents: OrbitAPIRoute<"/events", "PATCH"> = async (
  request,
  response,
) => {
  // 1. Authenticate
  const auth = await authenticateRequest(request);
  if (!auth) {
    return response.status(401).json({ error: "Unauthorized" });
  }

  // 2. Get user's database backend
  const db = new FirestoreDatabaseBackend(auth.userID);

  // 3. Perform operation (scoped to this user)
  const events = request.body.events;
  await db.updateEntities(events, transformer);

  // 4. Return success
  response.status(200).json({ success: true });
};
```

**Security principle:** Every operation is scoped to authenticated user. Users can only access their own data.

### Access Codes (Email Links)

**File:** [`packages/backend/src/api/internal/auth/consumeAccessCode.ts`](../../packages/backend/src/api/internal/auth/consumeAccessCode.ts)

```typescript
// Generate access code (for email links)
async function createEmailAccessCode(userID: string): Promise<string> {
  const accessCode = generateSecureRandomString();

  // Store in Firestore with expiration
  await db.collection("accessCodes").doc(accessCode).set({
    userID,
    createdAt: admin.firestore.FieldValue.serverTimestamp(),
    expiresAt: Date.now() + 7 * 24 * 60 * 60 * 1000,  // 7 days
  });

  return accessCode;
}

// Consume access code (when user clicks email link)
export const consumeAccessCode = async (req, res) => {
  const { accessCode } = req.query;

  // Fetch from database
  const doc = await db.collection("accessCodes").doc(accessCode).get();
  if (!doc.exists) {
    return res.status(404).json({ error: "Invalid access code" });
  }

  const data = doc.data();

  // Check expiration
  if (data.expiresAt < Date.now()) {
    return res.status(410).json({ error: "Access code expired" });
  }

  // Create session cookie
  const sessionCookie = await admin.auth().createSessionCookie(
    data.userID,
    { expiresIn: 14 * 24 * 60 * 60 * 1000 }  // 14 days
  );

  // Delete access code (one-time use)
  await doc.ref.delete();

  // Set cookie and redirect
  res.cookie("__session", sessionCookie, { httpOnly: true, secure: true });
  res.redirect("/review");
};
```

**Use case:** Email links for review sessions (no password needed)

---

## Cloud Storage

### Architecture

```
Cloud Storage Bucket
├── attachments/
│   ├── {userID}/
│   │   ├── {attachmentID}.png
│   │   ├── {attachmentID}.jpg
│   │   └── {attachmentID}.mp3
```

### Upload Flow

**File:** [`packages/backend/src/api/attachments.ts`](../../packages/backend/src/api/attachments.ts)

```typescript
export const storeAttachment: OrbitAPIRoute<"/attachments/:id", "POST"> = async (
  request,
  response,
) => {
  // 1. Authenticate
  const auth = await authenticateRequest(request);
  if (!auth) {
    return response.status(401).json({ error: "Unauthorized" });
  }

  // 2. Parse multipart form data
  const { file, mimeType } = await parseMultipartRequest(request);

  // 3. Validate file
  if (!isValidMimeType(mimeType)) {
    return response.status(400).json({ error: "Invalid file type" });
  }

  // 4. Upload to Cloud Storage
  const attachmentID = request.params.id;
  await fileStorageService.storeFile(
    auth.userID,
    attachmentID,
    file,
    mimeType,
  );

  // 5. Save reference in Firestore
  const db = new FirestoreDatabaseBackend(auth.userID);
  await db.updateEntities([{
    type: EntityType.AttachmentReference,
    id: attachmentID,
    mimeType,
  }], transformer);

  response.status(200).json({ success: true });
};
```

### Download Flow

```typescript
export const getAttachment: OrbitAPIRoute<"/attachments/:id", "GET"> = async (
  request,
  response,
) => {
  // 1. Authenticate
  const auth = await authenticateRequest(request);
  if (!auth) {
    return response.status(401).json({ error: "Unauthorized" });
  }

  // 2. Fetch from Cloud Storage
  const attachmentID = request.params.id;
  const { data, mimeType } = await fileStorageService.getFile(
    auth.userID,
    attachmentID,
  );

  // 3. Stream to client
  response.setHeader("Content-Type", mimeType);
  response.setHeader("Cache-Control", "public, max-age=31536000");  // 1 year
  response.send(data);
};
```

### CORS Configuration

**File:** `packages/backend/firebase-storage-cors.json`

```json
[
  {
    "origin": ["https://withorbit.com", "https://staging.withorbit.com"],
    "method": ["GET", "HEAD", "PUT", "POST"],
    "maxAgeSeconds": 3600
  }
]
```

**Deploy:**
```bash
gsutil cors set firebase-storage-cors.json gs://your-bucket.appspot.com
```

---

## Email Notifications

### Architecture

**Provider:** Mailjet (transactional email service)

**File:** [`packages/backend/src/email/mailjet.ts`](../../packages/backend/src/email/mailjet.ts:1)

```typescript
export default class MailjetEmailService implements EmailService {
  private mailjetClient: mailjet.Email.Client;

  constructor(apiKey: string, secretKey: string) {
    this.mailjetClient = mailjet.connect(apiKey, secretKey);
  }

  async sendEmail(
    recipientEmailAddress: string,
    spec: EmailSpec,
  ): Promise<unknown> {
    const { subject, text, html } = spec;

    return this.mailjetClient.post("send", { version: "v3.1" }).request({
      Messages: [
        {
          From: {
            Email: "hello@withorbit.com",
            Name: "Orbit",
          },
          To: [{ Email: recipientEmailAddress }],
          Subject: subject,
          TextPart: text,
          HTMLPart: html,
        },
      ],
    });
  }
}
```

### Email Types

**1. Welcome Email** (sent on user creation)

**File:** [`packages/backend/src/firebaseFunctions/onUserCreate.ts`](../../packages/backend/src/firebaseFunctions/onUserCreate.ts:8)

```typescript
const welcomeEmailSpec: EmailSpec = {
  subject: "Welcome to Orbit",
  text: `Just a quick email to confirm: you're all set up to bring ideas into your orbit.

Most people quickly forget much of what they read. So in a few days, we'll invite you to your first Orbit session...`,
};

// Sent automatically when user signs up
await getDefaultEmailService().sendEmail(user.email, welcomeEmailSpec);
```

**2. Review Reminder** (sent when reviews are due)

**File:** [`packages/backend/src/notifications/reviewSessionEmails.ts`](../../packages/backend/src/notifications/reviewSessionEmails.ts:69)

```typescript
export async function getReviewSessionEmailSpec(
  nowTimestampMillis: number,
  userID: string,
  sessionNotificationState: SessionNotificationState | null,
  createEmailAccessCode: () => Promise<string>,
): Promise<EmailSpec> {
  // Generate one-time access code
  const reviewURL = getReviewURL(await createEmailAccessCode());

  const baseSpec = {
    subject: "Your next Orbit review session is ready",
    text: `Take a few minutes to review the ideas you've been bringing into your orbit. Click here to begin: ${reviewURL}`,
    html: `<p>Take a few minutes to review the ideas you've been bringing into your orbit. <a href="${reviewURL}">Click here to begin.</a></p>`,
  };

  // Add unsubscribe footer
  return await appendFooter(baseSpec, createEmailAccessCode);
}
```

### Notification Scheduling

**File:** [`packages/backend/src/notifications/reviewSessionScheduling.ts`](../../packages/backend/src/notifications/reviewSessionScheduling.ts)

```typescript
export function shouldSendReminderEmail(
  nowTimestampMillis: number,
  sessionNotificationState: SessionNotificationState,
) {
  const daysSinceLastNotification = Math.round(
    dateFns.differenceInHours(
      nowTimestampMillis,
      sessionNotificationState.lastNotificationTimestampMillis,
    ) / 24,
  );

  // Increasing intervals (exponential backoff)
  switch (sessionNotificationState.sentNotificationCount) {
    case 1: return daysSinceLastNotification >= 2;
    case 2: return daysSinceLastNotification >= 2;
    case 3: return daysSinceLastNotification >= 5;
    case 4: return daysSinceLastNotification >= 10;
    case 5: return daysSinceLastNotification >= 20;
    case 6: return daysSinceLastNotification >= 30;
  }

  return false;
}
```

**Pattern:** Start with frequent reminders, then back off over time to avoid spam.

---

## BigQuery Analytics

### Architecture

**BigQuery** = Google's data warehouse (think: SQL database for analytics)

**File:** [`packages/backend/src/logging/bigQuery.ts`](../../packages/backend/src/logging/bigQuery.ts)

```typescript
import { BigQuery } from "@google-cloud/bigquery";

export class BigQueryLoggingService implements LoggingService {
  private bigQuery: BigQuery;
  private datasetName = "orbit_analytics";

  async logUserEvent(event: UserEventLog): Promise<void> {
    const table = this.bigQuery.dataset(this.datasetName).table("user_events");

    await table.insert([{
      user_id: event.userID,
      event_name: event.eventName,
      timestamp: event.timestamp,
      email_address: event.emailAddress,
      metadata: JSON.stringify(event.metadata),
    }]);
  }

  async logPageView(pageView: PageViewLog): Promise<void> {
    const table = this.bigQuery.dataset(this.datasetName).table("page_views");

    await table.insert([{
      user_id: pageView.userID,
      url: pageView.url,
      referrer: pageView.referrer,
      user_agent: pageView.userAgent,
      timestamp: pageView.timestamp,
    }]);
  }
}
```

### Schema

**user_events table:**
```sql
CREATE TABLE orbit_analytics.user_events (
  user_id STRING,
  event_name STRING,
  timestamp TIMESTAMP,
  email_address STRING,
  metadata STRING
);
```

**page_views table:**
```sql
CREATE TABLE orbit_analytics.page_views (
  user_id STRING,
  url STRING,
  referrer STRING,
  user_agent STRING,
  timestamp TIMESTAMP
);
```

### Querying Analytics

```sql
-- Most active users (by reviews)
SELECT
  user_id,
  COUNT(*) as review_count
FROM orbit_analytics.user_events
WHERE event_name = 'review'
GROUP BY user_id
ORDER BY review_count DESC
LIMIT 100;

-- Daily active users
SELECT
  DATE(timestamp) as date,
  COUNT(DISTINCT user_id) as dau
FROM orbit_analytics.page_views
GROUP BY date
ORDER BY date DESC;
```

---

## Pub/Sub Messaging

### What is Pub/Sub?

**Pattern:** Publisher sends messages to topic. Subscribers receive messages asynchronously.

```
Publisher                Topic              Subscriber
   |                      |                     |
   |-- publish message -->|                     |
   |                      |-- deliver msg ----->|
   |                      |                  (process)
   |                      |<-- ack -------------|
```

### Use Case: Notification Processing

**File:** [`packages/backend/src/firebaseFunctions/notifier/notificationScheduler.ts`](../../packages/backend/src/firebaseFunctions/notifier/)

```typescript
// STEP 1: Scheduled function finds users to notify
export const notificationScheduler = functions.pubsub
  .schedule("0 9 * * *")  // Daily at 9am UTC
  .onRun(async () => {
    console.log("Finding users with due reviews...");

    // Query Firestore for users with pending reviews
    const usersSnapshot = await db
      .collection("users")
      .where("activeTaskCount", ">", 0)
      .get();

    // Publish one message per user
    for (const userDoc of usersSnapshot.docs) {
      await pubsub.topic("process-user-notification").publish({
        data: Buffer.from(JSON.stringify({
          userID: userDoc.id,
        })),
      });
    }

    console.log(`Queued ${usersSnapshot.size} notification tasks`);
  });

// STEP 2: Worker function processes each user
export const processUserNotificationSubscriber = functions.pubsub
  .topic("process-user-notification")
  .onPublish(async (message) => {
    const { userID } = message.json;

    // Check if user should receive notification
    const shouldNotify = await shouldEvaluateUserForNotification(userID);
    if (!shouldNotify) {
      return;
    }

    // Send notification email
    await processUserNotification(userID);
  });
```

**Why Pub/Sub?**
- ✅ Parallel processing (1000s of users at once)
- ✅ Automatic retries on failure
- ✅ Decouples scheduler from processing
- ✅ Scales automatically

---

## API Architecture

### Type-Safe Routing

**File:** [`packages/backend/src/api/util/typedRouter.ts`](../../packages/backend/src/api/util/typedRouter.ts)

```typescript
// Define API spec (shared between frontend and backend)
interface OrbitAPI {
  "/events": {
    PATCH: {
      request: { events: Event[] };
      response: { success: boolean };
    };
    GET: {
      request: { afterID?: EventID; limit?: number };
      response: { events: Event[] };
    };
  };
  "/tasks/bulkGet": {
    POST: {
      request: { taskIDs: TaskID[] };
      response: { tasks: Task[] };
    };
  };
}

// Create typed router
createTypedRouter<OrbitAPI>(app, validator, {
  "/events": {
    PATCH: storeEvents,  // Handler is type-checked!
    GET: listEvents,
  },
  "/tasks/bulkGet": {
    POST: bulkGetTasks,
  },
});
```

**Benefits:**
- ✅ TypeScript catches mistakes at compile time
- ✅ Frontend and backend share types
- ✅ Auto-complete in IDE
- ✅ Validation at runtime

### Request Validation

```typescript
const routeValidator = new OrbitAPIValidator({
  allowUnsupportedRoute: true,
  mutateWithDefaultValues: true,
});

// Validates request against JSON schema
app.post("/events", async (req, res) => {
  const isValid = routeValidator.validateRequest("/events", "PATCH", req.body);
  if (!isValid) {
    return res.status(400).json({
      error: "Invalid request",
      details: routeValidator.errors,
    });
  }

  // Proceed with valid request
  await storeEvents(req, res);
});
```

### Error Handling

```typescript
export const storeEvents: OrbitAPIRoute<"/events", "PATCH"> = async (
  request,
  response,
) => {
  try {
    // Authenticate
    const auth = await authenticateRequest(request);
    if (!auth) {
      return response.status(401).json({ error: "Unauthorized" });
    }

    // Process request
    const events = request.body.events;
    const db = new FirestoreDatabaseBackend(auth.userID);
    await db.updateEntities(events, transformer);

    // Success
    response.status(200).json({ success: true });

  } catch (error) {
    console.error("Error storing events:", error);

    // Return appropriate error
    if (error.code === "permission-denied") {
      return response.status(403).json({ error: "Forbidden" });
    }

    response.status(500).json({ error: "Internal server error" });
  }
};
```

---

## Security Patterns

### Firestore Security Rules

**File:** `packages/backend/firestore.rules`

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Helper function: check if user is authenticated
    function isAuthenticated() {
      return request.auth != null;
    }

    // Helper function: check if user owns the document
    function isOwner(userID) {
      return isAuthenticated() && request.auth.uid == userID;
    }

    // Users can only access their own data
    match /users/{userID} {
      allow read, write: if isOwner(userID);

      // Sub-collections inherit parent rules
      match /events/{eventID} {
        allow read, write: if isOwner(userID);
      }

      match /entities/{entityID} {
        allow read, write: if isOwner(userID);
      }
    }

    // Access codes are write-only (created by backend)
    match /accessCodes/{codeID} {
      allow read: if false;  // Never allow direct reads
      allow write: if false;  // Only backend can write
    }
  }
}
```

**Deploy:**
```bash
firebase deploy --only firestore:rules
```

### Input Validation

```typescript
// Validate event data
function isValidEvent(event: any): event is Event {
  return (
    typeof event.id === "string" &&
    typeof event.type === "string" &&
    typeof event.timestampMillis === "number" &&
    event.timestampMillis > 0 &&
    event.timestampMillis <= Date.now()
  );
}

// Sanitize user input
function sanitizeString(input: string): string {
  // Remove null bytes
  input = input.replace(/\0/g, "");

  // Trim whitespace
  input = input.trim();

  // Limit length
  if (input.length > 10000) {
    throw new Error("Input too long");
  }

  return input;
}
```

### Rate Limiting

```typescript
// Track requests per user
const requestCounts = new Map<string, number>();

function checkRateLimit(userID: string): boolean {
  const count = requestCounts.get(userID) || 0;

  if (count > 100) {  // Max 100 requests per minute
    return false;
  }

  requestCounts.set(userID, count + 1);

  // Reset after 1 minute
  setTimeout(() => {
    requestCounts.delete(userID);
  }, 60 * 1000);

  return true;
}

// Apply in route handler
export const storeEvents: OrbitAPIRoute<"/events", "PATCH"> = async (req, res) => {
  const auth = await authenticateRequest(req);
  if (!auth) {
    return res.status(401).json({ error: "Unauthorized" });
  }

  if (!checkRateLimit(auth.userID)) {
    return res.status(429).json({ error: "Too many requests" });
  }

  // Process request...
};
```

---

## Testing & Emulators

### Firebase Emulators

**File:** `firebase.json`

```json
{
  "emulators": {
    "auth": {
      "port": 9099
    },
    "functions": {
      "port": 5001
    },
    "firestore": {
      "port": 8080
    },
    "pubsub": {
      "port": 8085
    },
    "storage": {
      "port": 9199
    },
    "ui": {
      "enabled": true,
      "port": 4000
    }
  }
}
```

**Start emulators:**
```bash
cd packages/backend
bun run dev
```

**Visit:** http://localhost:4000 (Emulator UI)

### Writing Tests

**File:** [`packages/backend/src/__tests__/integration/events.test.ts`](../../packages/backend/src/__tests__/integration/events.test.ts)

```typescript
import { describe, it, expect, beforeAll, afterAll } from "@jest/globals";
import { FirestoreDatabaseBackend } from "../../db/firestoreDatabaseBackend.js";
import { generateEventID, generateTaskID } from "@withorbit/core";

describe("Event storage", () => {
  let db: FirestoreDatabaseBackend;
  const userID = "test-user-123";

  beforeAll(async () => {
    // Connect to emulator
    db = new FirestoreDatabaseBackend(userID);
  });

  afterAll(async () => {
    await db.close();
  });

  it("stores and retrieves events", async () => {
    // Create event
    const event: TaskRepetitionEvent = {
      type: EventType.TaskRepetition,
      id: generateEventID(),
      timestampMillis: Date.now(),
      taskID: generateTaskID(),
      componentID: "main",
      outcome: "remembered",
    };

    // Store
    await db.updateEntities([event], transformer);

    // Retrieve
    const events = await db.listEvents({});

    // Assert
    expect(events).toHaveLength(1);
    expect(events[0]).toEqual(event);
  });

  it("enforces transactions", async () => {
    // Attempt to save same event twice
    const event = createTestEvent();

    await db.updateEntities([event], transformer);
    await db.updateEntities([event], transformer);  // Should be idempotent

    // Should only have one copy
    const events = await db.listEvents({});
    expect(events).toHaveLength(1);
  });
});
```

**Run tests:**
```bash
cd packages/backend
bun run test
```

### Integration Testing

```typescript
import { fetchRoute } from "./utils/fetchRoute.js";

describe("API integration", () => {
  it("stores events via API", async () => {
    // Create user
    const auth = await createTestUser();

    // Make API request
    const response = await fetchRoute("/api/events", {
      method: "PATCH",
      headers: {
        Authorization: `Bearer ${auth.idToken}`,
      },
      body: JSON.stringify({
        events: [testEvent],
      }),
    });

    // Assert
    expect(response.status).toBe(200);

    // Verify in database
    const db = new FirestoreDatabaseBackend(auth.userID);
    const events = await db.listEvents({});
    expect(events).toHaveLength(1);
  });
});
```

---

## Deployment

### Build Process

```bash
cd packages/backend

# 1. Build TypeScript
bun run build

# 2. Run pre-deploy script (copy package.json, etc.)
bun scripts/predeploy.js

# 3. Deploy to Firebase
firebase deploy --only functions

# 4. Run post-deploy script (cleanup)
bun scripts/postdeploy.js
```

### Environment Variables

**File:** `.env` (not committed to Git!)

```bash
# Mailjet API keys
MAILJET_API_KEY=abc123
MAILJET_SECRET_KEY=xyz789

# BigQuery project
BIGQUERY_PROJECT_ID=orbit-analytics

# Service URLs
WEB_BASE_URL=https://withorbit.com
```

**Access in code:**
```typescript
import serviceConfig from "./serviceConfig.js";

const apiKey = serviceConfig.mailjet.apiKey;  // Reads from environment
```

### Deployment Stages

**1. Development (Emulators)**
```bash
bun run dev  # Local emulators
```

**2. Staging**
```bash
firebase use staging
firebase deploy --only functions
```

**3. Production**
```bash
firebase use production
firebase deploy --only functions
```

### Monitoring

**Cloud Functions logs:**
```bash
firebase functions:log
```

**Or visit:** https://console.firebase.google.com → Functions → Logs

**Key metrics:**
- Invocations (request count)
- Execution time
- Memory usage
- Error rate

### Rollback

```bash
# List recent deployments
firebase functions:list

# Rollback to previous version
firebase rollback functions:api
```

---

## Best Practices

### 1. Function Performance

**Cold starts:** Functions that haven't run recently take ~1-2 seconds to start.

**Solution:**
- Keep functions warm with scheduled pings
- Minimize dependencies (smaller bundle = faster cold start)
- Use global variables for reusable connections

```typescript
// ❌ Bad: Create new client on every invocation
export const myFunction = functions.https.onRequest(async (req, res) => {
  const db = admin.firestore();  // New connection every time
  await db.collection("users").doc("123").get();
});

// ✅ Good: Reuse client across invocations
const db = admin.firestore();  // Global, reused

export const myFunction = functions.https.onRequest(async (req, res) => {
  await db.collection("users").doc("123").get();  // Reuses connection
});
```

### 2. Error Handling

```typescript
export const myFunction = functions.https.onRequest(async (req, res) => {
  try {
    await doSomething();
    res.status(200).json({ success: true });
  } catch (error) {
    // Log error (appears in Cloud Functions logs)
    console.error("Error in myFunction:", error);

    // Return user-friendly error
    res.status(500).json({
      error: "An error occurred",
      // Don't expose internal details in production
      ...(process.env.NODE_ENV === "development" && {
        details: error.message,
      }),
    });
  }
});
```

### 3. Idempotency

**Problem:** What if a request is sent twice (network retry, user clicks twice, etc.)?

**Solution:** Make operations idempotent (safe to retry).

```typescript
// ✅ Idempotent: Check if event already exists
await db.runTransaction(async (tx) => {
  const eventRef = db.collection("events").doc(event.id);
  const existingEvent = await tx.get(eventRef);

  if (!existingEvent.exists) {
    tx.create(eventRef, event);  // Only create if doesn't exist
  }
});
```

### 4. Security

- ✅ Always validate input
- ✅ Always authenticate requests
- ✅ Use Firestore security rules as second layer
- ✅ Never trust client data
- ✅ Rate limit sensitive operations

### 5. Cost Optimization

**Firebase pricing:**
- Cloud Functions: per invocation + compute time
- Firestore: per read/write + storage
- Cloud Storage: per GB + bandwidth

**Optimization tips:**
- Use batch operations (reduce function invocations)
- Cache frequently accessed data (reduce Firestore reads)
- Use Cloud Storage for large files (cheaper than Firestore)
- Implement pagination (avoid loading all data at once)

---

## Summary

**Backend Architecture:**
```
Firebase Cloud Functions
├── HTTP Triggers (REST API)
├── Auth Triggers (user lifecycle)
└── Pub/Sub Triggers (async tasks)

Firestore Database
├── Documents & Collections
├── Transactions
└── Security Rules

Firebase Auth
├── Email/password
├── OAuth providers
└── Custom tokens

Cloud Storage
└── File uploads/downloads

Email (Mailjet)
└── Transactional emails

BigQuery
└── Analytics & logging
```

**Key Concepts:**
- ✅ **Serverless:** No server management, pay per use
- ✅ **Event-driven:** Functions triggered by events
- ✅ **NoSQL:** Documents and collections (not tables)
- ✅ **Transactions:** Atomic operations
- ✅ **Security:** Authentication + authorization
- ✅ **Scalability:** Automatic scaling
- ✅ **Testing:** Local emulators

🌉 **From React to Backend:**
- **Components** → **Functions** (both are units of logic)
- **Props** → **Request parameters** (inputs to functions)
- **State** → **Database** (persistent storage)
- **Events** → **HTTP requests, triggers** (what initiates logic)
- **Hooks** → **Middleware** (reusable logic)

---

## Next Steps

**Dive deeper:**
- [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) - Full REST API reference
- [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md) - Integrate with web components, Anki
- [TESTING_AND_QUALITY.md](./TESTING_AND_QUALITY.md) - Testing strategies

**Try it:**
- Add a new Cloud Function
- Query Firestore from a function
- Send an email
- Deploy to staging

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Understanding:** You now comprehend Orbit's entire backend architecture and how to build with Firebase!
