# API Documentation - REST API Reference

**⏱️ Time:** Reference guide
**🎯 Goal:** Complete REST API reference for Orbit
**📅 Updated:** November 19, 2025
**🔗 Base URL:** `https://withorbit.com/api` (production) | `http://localhost:5001/your-project/us-central1/api` (local)

---

## Introduction

This document provides a complete reference for Orbit's REST API. The API is used by web, mobile, and third-party clients to interact with Orbit's backend.

**Key concepts:**
- RESTful design
- JSON request/response bodies
- Bearer token authentication
- Type-safe (TypeScript types available)

---

## Table of Contents

1. [Authentication](#authentication)
2. [Common Patterns](#common-patterns)
3. [Events API](#events-api)
4. [Attachments API](#attachments-api)
5. [Tasks API](#tasks-api)
6. [Error Handling](#error-handling)
7. [Rate Limiting](#rate-limiting)
8. [Examples](#examples)

---

## Authentication

All API endpoints require authentication (except where noted).

### Methods

**1. Bearer Token (Recommended)**

```http
GET /api/events
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI...
```

**How to get a token:**

```typescript
import { getAuth } from "firebase/auth";

const auth = getAuth();
const user = auth.currentUser;

if (user) {
  const token = await user.getIdToken();
  // Use token in Authorization header
}
```

**2. Session Cookie (Web Only)**

```http
GET /api/events
Cookie: __session=abc123xyz...
```

Set via login endpoint (see Internal APIs).

### Unauthorized Response

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "error": "Unauthorized"
}
```

---

## Common Patterns

### Request Headers

```http
Authorization: Bearer <token>
Content-Type: application/json
```

### Response Format

**Success:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  // Response data
}
```

**Error:**
```http
HTTP/1.1 4xx/5xx
Content-Type: application/json

{
  "error": "Error message",
  "details": "Additional context (optional)"
}
```

### Pagination

List endpoints support cursor-based pagination:

```typescript
{
  "limit": 100,        // Items per page
  "afterID": "abc123"  // Cursor for next page
}
```

**Response:**
```typescript
{
  "type": "list",
  "hasMore": true,    // More items available?
  "items": [...]      // Array of items
}
```

### IDs

All IDs are branded types:
- `EventID` - Event identifier
- `TaskID` - Task identifier
- `AttachmentID` - Attachment identifier
- `EntityID` - Generic entity identifier

**Format:** Opaque strings (treat as black box)

---

## Events API

Events are the core of Orbit's architecture. All state changes are recorded as immutable events.

### List Events

Retrieve events for the authenticated user.

**Endpoint:** `GET /events`

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `limit` | integer | No | 100 | Maximum number of events to return (min: 1) |
| `afterID` | EventID | No | - | Return events after this event ID (for pagination) |
| `entityID` | EntityID | No | - | Filter events by entity ID |

**Example Request:**

```http
GET /api/events?limit=50&afterID=abc123
Authorization: Bearer eyJhbGciOiJ...
```

**Example Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "type": "list",
  "hasMore": true,
  "items": [
    {
      "type": "taskRepetition",
      "id": "evt_xyz789",
      "timestampMillis": 1700000000000,
      "taskID": "task_abc123",
      "componentID": "main",
      "outcome": "remembered"
    },
    {
      "type": "taskIngested",
      "id": "evt_def456",
      "timestampMillis": 1699999000000,
      "taskID": "task_ghi789",
      "task": {
        "id": "task_ghi789",
        "spec": {
          "type": "memory",
          "content": {
            "type": "qa",
            "body": {
              "text": "What is React?",
              "attachments": []
            },
            "answer": {
              "text": "A JavaScript library for building UIs",
              "attachments": []
            }
          }
        },
        "componentStates": {
          "main": {
            "createdAtTimestampMillis": 1699999000000,
            "lastRepetitionTimestampMillis": null,
            "intervalMillis": 600000,
            "dueTimestampMillis": 1699999600000
          }
        },
        "provenance": null,
        "isDeleted": false,
        "metadata": {}
      }
    }
  ]
}
```

**TypeScript:**

```typescript
import { OrbitAPIClient } from "@withorbit/api-client";

const client = new OrbitAPIClient(authenticateRequest);

const response = await client.listEvents2({
  limit: 50,
  afterID: "evt_abc123" as EventID,
});

console.log(`Fetched ${response.items.length} events`);
console.log(`Has more: ${response.hasMore}`);
```

---

### Store Events

Create new events (save state changes).

**Endpoint:** `PATCH /events`

**Request Body:**

Array of Event objects.

**Event Types:**

**1. TaskIngestedEvent** - New task created

```typescript
{
  "type": "taskIngested",
  "id": "evt_new123",
  "timestampMillis": 1700000000000,
  "taskID": "task_new456",
  "task": {
    "id": "task_new456",
    "spec": {
      "type": "memory",
      "content": {
        "type": "qa",
        "body": {
          "text": "What is spaced repetition?",
          "attachments": []
        },
        "answer": {
          "text": "A learning technique using increasing intervals",
          "attachments": []
        }
      }
    },
    "componentStates": {
      "main": {
        "createdAtTimestampMillis": 1700000000000,
        "lastRepetitionTimestampMillis": null,
        "intervalMillis": 600000,
        "dueTimestampMillis": 1700000600000
      }
    },
    "provenance": {
      "url": "https://example.com/article",
      "title": "Spaced Repetition Guide"
    },
    "isDeleted": false,
    "metadata": {
      "tags": "learning,memory"
    }
  }
}
```

**2. TaskRepetitionEvent** - Task reviewed

```typescript
{
  "type": "taskRepetition",
  "id": "evt_rep789",
  "timestampMillis": 1700000000000,
  "taskID": "task_abc123",
  "componentID": "main",
  "outcome": "remembered"  // or "forgotten"
}
```

**3. TaskRescheduledEvent** - Due date changed

```typescript
{
  "type": "taskRescheduled",
  "id": "evt_rsch456",
  "timestampMillis": 1700000000000,
  "taskID": "task_abc123",
  "componentID": "main",
  "newDueTimestampMillis": 1700086400000
}
```

**4. TaskUpdatedEvent** - Task content edited

```typescript
{
  "type": "taskUpdated",
  "id": "evt_upd321",
  "timestampMillis": 1700000000000,
  "taskID": "task_abc123",
  "spec": {
    "type": "memory",
    "content": {
      "type": "qa",
      "body": {
        "text": "Updated question text",
        "attachments": []
      },
      "answer": {
        "text": "Updated answer text",
        "attachments": []
      }
    }
  }
}
```

**5. TaskDeletedEvent** - Task deleted (soft delete)

```typescript
{
  "type": "taskDeleted",
  "id": "evt_del654",
  "timestampMillis": 1700000000000,
  "taskID": "task_abc123",
  "deletionTimestampMillis": 1700000000000
}
```

**Example Request:**

```http
PATCH /api/events
Authorization: Bearer eyJhbGciOiJ...
Content-Type: application/json

[
  {
    "type": "taskRepetition",
    "id": "evt_new001",
    "timestampMillis": 1700000000000,
    "taskID": "task_abc123",
    "componentID": "main",
    "outcome": "remembered"
  },
  {
    "type": "taskRepetition",
    "id": "evt_new002",
    "timestampMillis": 1700000001000,
    "taskID": "task_xyz789",
    "componentID": "main",
    "outcome": "forgotten"
  }
]
```

**Example Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

null
```

**TypeScript:**

```typescript
import { OrbitAPIClient } from "@withorbit/api-client";
import { generateEventID, EventType } from "@withorbit/core";

const client = new OrbitAPIClient(authenticateRequest);

const event: TaskRepetitionEvent = {
  type: EventType.TaskRepetition,
  id: generateEventID(),
  timestampMillis: Date.now(),
  taskID: "task_abc123" as TaskID,
  componentID: "main",
  outcome: "remembered",
};

await client.putEvents2({
  events: [event],
});
```

---

## Attachments API

Attachments are media files (images, audio, video) associated with tasks.

### Get Attachment

Download an attachment file.

**Endpoint:** `GET /attachments/:id`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | AttachmentID | Attachment identifier |

**Example Request:**

```http
GET /api/attachments/att_abc123
Authorization: Bearer eyJhbGciOiJ...
```

**Example Response:**

```http
HTTP/1.1 200 OK
Content-Type: image/png
Cache-Control: public, max-age=31536000

<binary data>
```

**TypeScript:**

```typescript
const { contents, mimeType } = await client.getAttachment2(
  "att_abc123" as AttachmentID
);

// Save to file
await fs.promises.writeFile("./image.png", contents);
```

---

### Upload Attachment

Upload an attachment file.

**Endpoint:** `POST /attachments/:id`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | AttachmentID | Attachment identifier (you generate this) |

**Request:**

- **Content-Type:** `multipart/form-data`
- **Body:** File in part named `file`

**Example Request:**

```http
POST /api/attachments/att_new123
Authorization: Bearer eyJhbGciOiJ...
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary...

------WebKitFormBoundary...
Content-Disposition: form-data; name="file"; filename="image.png"
Content-Type: image/png

<binary data>
------WebKitFormBoundary...--
```

**Example Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

null
```

**TypeScript:**

```typescript
import { generateAttachmentID } from "@withorbit/core";

const attachmentID = generateAttachmentID();
const imageBytes = new Uint8Array([...]); // Your image data

await client.putAttachment2(
  attachmentID,
  "image/png",
  imageBytes
);
```

**Supported MIME types:**
- Images: `image/png`, `image/jpeg`, `image/gif`, `image/webp`
- Audio: `audio/mpeg`, `audio/wav`, `audio/ogg`
- Video: `video/mp4`, `video/webm`

---

### Ingest Attachments from URLs

Download and store attachments from URLs (used by embedded interface).

**Endpoint:** `POST /attachments/ingestFromURLs`

**Request Body:**

Array of objects with `id` and `url`.

**Example Request:**

```http
POST /api/attachments/ingestFromURLs
Authorization: Bearer eyJhbGciOiJ...
Content-Type: application/json

[
  {
    "id": "att_img001",
    "url": "https://example.com/image1.png"
  },
  {
    "id": "att_img002",
    "url": "https://example.com/image2.jpg"
  }
]
```

**Example Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

null
```

**TypeScript:**

```typescript
await client.ingestAttachmentsFromURLs2([
  {
    id: "att_img001" as AttachmentID,
    url: "https://example.com/image1.png",
  },
  {
    id: "att_img002" as AttachmentID,
    url: "https://example.com/image2.jpg",
  },
]);
```

---

## Tasks API

### Bulk Get Tasks

Retrieve multiple tasks by ID.

**Endpoint:** `POST /tasks/bulkGet`

**Request Body:**

Array of TaskID strings.

**Example Request:**

```http
POST /api/tasks/bulkGet
Authorization: Bearer eyJhbGciOiJ...
Content-Type: application/json

[
  "task_abc123",
  "task_def456",
  "task_ghi789"
]
```

**Example Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "type": "list",
  "hasMore": false,
  "items": [
    {
      "id": "task_abc123",
      "spec": {
        "type": "memory",
        "content": {
          "type": "qa",
          "body": {
            "text": "What is React?",
            "attachments": []
          },
          "answer": {
            "text": "A JavaScript library for building UIs",
            "attachments": []
          }
        }
      },
      "componentStates": {
        "main": {
          "createdAtTimestampMillis": 1700000000000,
          "lastRepetitionTimestampMillis": 1700086400000,
          "intervalMillis": 86400000,
          "dueTimestampMillis": 1700172800000
        }
      },
      "provenance": {
        "url": "https://react.dev",
        "title": "React Documentation"
      },
      "isDeleted": false,
      "metadata": {
        "tags": "react,javascript"
      }
    },
    // ... more tasks
  ]
}
```

**TypeScript:**

```typescript
const response = await client.getTasks2([
  "task_abc123" as TaskID,
  "task_def456" as TaskID,
]);

console.log(`Fetched ${response.items.length} tasks`);
```

---

## Error Handling

### Error Response Format

```typescript
{
  "error": "Error message",
  "details": "Additional context (optional)"
}
```

### HTTP Status Codes

| Code | Meaning | Description |
|------|---------|-------------|
| 200 | OK | Request succeeded |
| 400 | Bad Request | Invalid request format |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource not found |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | Service temporarily unavailable |

### Common Errors

**1. Invalid authentication:**
```json
{
  "error": "Unauthorized"
}
```

**2. Validation error:**
```json
{
  "error": "Invalid request",
  "details": "events[0].timestampMillis must be a number"
}
```

**3. Resource not found:**
```json
{
  "error": "Task not found"
}
```

**4. Rate limit:**
```json
{
  "error": "Too many requests. Please try again later."
}
```

### Error Handling in Code

```typescript
try {
  const response = await client.putEvents2({ events });
} catch (error) {
  if (error.status === 401) {
    // Re-authenticate
    const newToken = await refreshAuthToken();
  } else if (error.status === 429) {
    // Rate limited - back off
    await sleep(60000); // Wait 1 minute
    retry();
  } else {
    // Log and report error
    console.error("API error:", error);
    reportError(error);
  }
}
```

---

## Rate Limiting

**Limits:**
- 100 requests per minute per user (subject to change)
- 1000 events per request (recommended max)

**Headers:**

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1700000060
```

**When rate limited:**

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60

{
  "error": "Too many requests. Please try again later."
}
```

**Best practices:**
- Batch operations when possible
- Implement exponential backoff
- Cache responses
- Monitor rate limit headers

---

## Examples

### Complete Review Flow

```typescript
import { OrbitAPIClient } from "@withorbit/api-client";
import {
  generateEventID,
  generateTaskID,
  EventType,
  TaskSpecType,
  TaskContentType,
} from "@withorbit/core";

const client = new OrbitAPIClient(async () => ({
  token: await getAuthToken(),
}));

// 1. Create a new task
const taskID = generateTaskID();

const ingestEvent: TaskIngestedEvent = {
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
        body: {
          text: "What is the capital of France?",
          attachments: [],
        },
        answer: {
          text: "Paris",
          attachments: [],
        },
      },
    },
    componentStates: {
      main: {
        createdAtTimestampMillis: Date.now(),
        lastRepetitionTimestampMillis: null,
        intervalMillis: 600000, // 10 minutes
        dueTimestampMillis: Date.now() + 600000,
      },
    },
    provenance: null,
    isDeleted: false,
    metadata: {},
  },
};

await client.putEvents2({ events: [ingestEvent] });

// 2. Wait for review...
// (In real app, user would review when task is due)

// 3. Record review outcome
const reviewEvent: TaskRepetitionEvent = {
  type: EventType.TaskRepetition,
  id: generateEventID(),
  timestampMillis: Date.now(),
  taskID,
  componentID: "main",
  outcome: "remembered",
};

await client.putEvents2({ events: [reviewEvent] });

// 4. Fetch updated task
const { items } = await client.getTasks2([taskID]);
const task = items[0];

console.log("Task:", task);
console.log("Next due:", new Date(task.componentStates.main.dueTimestampMillis));
```

### Pagination Example

```typescript
async function fetchAllEvents() {
  const allEvents: Event[] = [];
  let afterID: EventID | undefined;

  while (true) {
    const response = await client.listEvents2({
      limit: 100,
      afterID,
    });

    allEvents.push(...response.items);

    if (!response.hasMore) {
      break;
    }

    // Get last event ID for next page
    afterID = response.items[response.items.length - 1].id;
  }

  return allEvents;
}
```

### Upload Image Attachment

```typescript
async function uploadImage(imagePath: string): Promise<AttachmentID> {
  const attachmentID = generateAttachmentID();

  // Read image file
  const imageBytes = await fs.promises.readFile(imagePath);

  // Upload to Orbit
  await client.putAttachment2(
    attachmentID,
    "image/png",
    imageBytes
  );

  return attachmentID;
}

// Use in task
const attachmentID = await uploadImage("./diagram.png");

const task: Task = {
  // ...
  spec: {
    type: TaskSpecType.Memory,
    content: {
      type: TaskContentType.QA,
      body: {
        text: "What does this diagram show?",
        attachments: [
          {
            id: attachmentID,
            mimeType: "image/png",
          },
        ],
      },
      answer: {
        text: "React component lifecycle",
        attachments: [],
      },
    },
  },
  // ...
};
```

---

## TypeScript Support

All API types are available from `@withorbit/api` and `@withorbit/core`:

```typescript
import {
  Event,
  Task,
  TaskID,
  EventID,
  AttachmentID,
  EventType,
  TaskSpecType,
  TaskContentType,
} from "@withorbit/core";

import { OrbitAPI } from "@withorbit/api";

// Request type
type EventsGetQuery = OrbitAPI.Spec["/events"]["GET"]["query"];

// Response type
type EventsGetResponse = OrbitAPI.Spec["/events"]["GET"]["response"];
```

**Type-safe client:**

```typescript
const client = new OrbitAPIClient(authenticateRequest);

// TypeScript knows exact types
const response = await client.listEvents2({ limit: 10 });
// response: { type: "list", hasMore: boolean, items: Event[] }
```

---

## Summary

**Core Endpoints:**

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/events` | GET | List events |
| `/events` | PATCH | Store events |
| `/attachments/:id` | GET | Download attachment |
| `/attachments/:id` | POST | Upload attachment |
| `/attachments/ingestFromURLs` | POST | Batch download attachments |
| `/tasks/bulkGet` | POST | Get multiple tasks |

**Key Concepts:**
- ✅ All endpoints require authentication
- ✅ Events are immutable facts
- ✅ Use cursor-based pagination
- ✅ Type-safe with TypeScript
- ✅ Rate limited to prevent abuse

---

## Next Steps

**Learn more:**
- [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md) - Integration patterns
- [BACKEND_ARCHITECTURE.md](./BACKEND_ARCHITECTURE.md) - Server implementation
- [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md) - Practical recipes

**Try it:**
- Use the API client library
- Build a custom integration
- Explore with Postman/Insomnia

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**API Version:** v1
