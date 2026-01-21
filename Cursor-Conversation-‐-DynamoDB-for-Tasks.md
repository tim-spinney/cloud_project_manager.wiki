# Tasks service DynamoDB schema
_Exported on 1/21/2026 at 15:26:07 PST from Cursor (2.3.41)_

---

**User**

Let's set up the tasks service to use DynamoDB as its data store. Before writing any code, I'd like to come up with the schema for the database tables. What primary indexes and GSIs will we need for tasks, task links, and comments? 

---

**Cursor**


Reviewing the current data models and access patterns to design the DynamoDB schema.



DynamoDB schema design based on the access patterns:

## Tasks Table

**Primary Key:**
- Partition Key: `id` (string)
  - Direct lookups by task ID

**GSI1: ProjectIndex**
- Partition Key: `projectId` (string)
  - Query all tasks for a project (`findByProjectId`)

**Optional GSI2: AssigneeIndex** (if needed later)
- Partition Key: `assigneeId` (string)
  - Query tasks by assignee

## Task Links Table

**Primary Key:**
- Partition Key: `id` (string)
  - Direct lookups by link ID

**GSI1: FromTaskIndex**
- Partition Key: `fromTaskId` (string)
  - Query outgoing links (`findByFromTaskId`)

**GSI2: ToTaskIndex**
- Partition Key: `toTaskId` (string)
  - Query incoming links (`findByToTaskId`)
  - For `findByTaskId`, query both GSIs and merge results

## Comments Table

**Primary Key:**
- Partition Key: `id` (string)
  - Direct lookups by comment ID

**GSI1: TaskCommentsIndex**
- Partition Key: `taskId` (string)
- Sort Key: `createdAt` (string, ISO 8601)
  - Query comments for a task, sorted by creation time (`findByTaskId`)

## Summary

| Table | Primary Key | GSI1 | GSI2 |
|-------|-------------|------|------|
| **Tasks** | `id` | `projectId` (ProjectIndex) | `assigneeId` (AssigneeIndex) - optional |
| **Task Links** | `id` | `fromTaskId` (FromTaskIndex) | `toTaskId` (ToTaskIndex) |
| **Comments** | `id` | `taskId` + `createdAt` (TaskCommentsIndex) | - |

This supports:
- Direct lookups by ID
- Querying tasks by project
- Querying task links by direction (from/to)
- Querying comments by task with chronological sorting

Should I proceed with implementing the DynamoDB repositories using this schema?

---

**User**

Let's create a Terraform script to set up those DynamoDB tables. We're only working on the test environment now, so we can keep provisioned throughput to 2 reads and 2 writes per second. Let's also install the AWS client SDK in the tasks service and implement repositories backed by the DynamoDB client. We can use dotenv to read in client credentials.

---

**Cursor**


Creating Terraform for the DynamoDB tables, then implementing DynamoDB-backed repositories. Checking the infrastructure structure and tasks service setup.



Creating the Terraform script for DynamoDB tables, then implementing the repositories.



Adding DynamoDB table outputs, then installing dependencies and implementing the repositories.



Creating DynamoDB repository implementations:



Updating `index.ts` to use DynamoDB repositories with environment variable configuration:



Creating a `.env.example` file documenting required environment variables and checking for issues:



Verifying the implementation by checking for type issues:



Checking the interface and fixing the issue:



Adding `findAll` to the interface:



Checking the in-memory repository:



Adding the missing `findAll` method to the in-memory repository:



## Summary

### 1. **Terraform DynamoDB Tables** (`infrastructure/dynamodb.tf`)
   - **Tasks Table**: Primary key `id`, GSI `ProjectIndex` (projectId), optional GSI `AssigneeIndex` (assigneeId)
   - **Task Links Table**: Primary key `id`, GSI `FromTaskIndex` (fromTaskId), GSI `ToTaskIndex` (toTaskId)
   - **Comments Table**: Primary key `id`, GSI `TaskCommentsIndex` (taskId + createdAt sort key)
   - All tables configured with 2 read/write capacity units for test environment
   - Added outputs for table names in `outputs.tf`

### 2. **AWS SDK Installation**
   - Installed `@aws-sdk/client-dynamodb`, `@aws-sdk/lib-dynamodb`, and `dotenv`

### 3. **DynamoDB Repository Implementations**
   - **`dynamodb-client.ts`**: Centralized DynamoDB client configuration with environment variable support
   - **`dynamodb-task-repository.ts`**: Full CRUD operations with project-based queries
   - **`dynamodb-task-link-repository.ts`**: Task link operations with bidirectional queries
   - **`dynamodb-comment-repository.ts`**: Comment operations with chronological sorting

### 4. **Service Integration**
   - Updated `index.ts` to support both in-memory and DynamoDB repositories via `USE_DYNAMODB` environment variable
   - Fixed missing `findAll()` method in the in-memory repository

### Environment Variables
The service uses these environment variables (via dotenv):
- `USE_DYNAMODB`: Set to `true` to use DynamoDB (defaults to in-memory)
- `AWS_REGION`: AWS region (defaults to `us-east-1`)
- `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`: AWS credentials (optional if using IAM roles on EC2)
- `TASKS_TABLE`, `TASK_LINKS_TABLE`, `COMMENTS_TABLE`: Table names (optional, defaults to test environment names)

To use DynamoDB, set `USE_DYNAMODB=true` in your environment or `.env` file. The implementation is ready to use once the Terraform tables are deployed.

---

**User**

Let's use uuidv4s for item ids in DynamoDB.

---

**Cursor**


Updating DynamoDB repositories to use UUID v4 for IDs. Checking if Bun has built-in UUID support or if we need a package:



Updating all three DynamoDB repositories to use UUID v4 for IDs:



Updated all three DynamoDB repositories to use UUID v4 for IDs.

1. Installed `uuid` and `@types/uuid`
2. Updated repositories:
   - `dynamodb-task-repository.ts` — uses `uuidv4()` for task IDs
   - `dynamodb-task-link-repository.ts` — uses `uuidv4()` for link IDs
   - `dynamodb-comment-repository.ts` — uses `uuidv4()` for comment IDs

All repositories now generate UUID v4 IDs instead of timestamp-based IDs. Type checking passes. IDs are now standard UUIDs (e.g., `550e8400-e29b-41d4-a716-446655440000`) instead of prefixed timestamp strings.

---

**User**

Listing all tasks in the database will be too expensive an operation. Please remove the ability to find all tasks and require a project id instead. Additionally, now that we know we're going to use DynamoDB, let's add pagination settings to the get requests for tasks, task links, and comments. We should default to 20 per page and a max of 100 per page and use the last fetched id as the page id to match DynamoDB's natural pagination.

---

**Cursor**


Removing the "find all tasks" functionality and adding pagination. Reviewing the current implementation:



Implementing pagination and removing the "find all" functionality:



Updating interfaces and adding pagination support:



Updating DynamoDB repositories to support pagination. Creating a utility for encoding/decoding pagination tokens:



Updating the DynamoDB task repository to support pagination:



Updating the task link repository:



Updating controllers to require projectId and handle pagination:



Updating routes to validate pagination query parameters:



Updating in-memory repositories to match the new interface signatures:



Verifying the schema change and checking for any remaining issues:



## Summary of Changes

### 1. **Removed "Find All" Functionality**
   - Removed `findAll()` from `ITaskRepository` interface
   - Removed implementation from DynamoDB and in-memory repositories
   - Updated `projectIdQuerySchema` to require `projectId` (no longer optional)

### 2. **Added Pagination Support**
   - Created `PaginatedResult<T>` interface with `items` and optional `nextPageToken`
   - Created `PaginationOptions` interface with `limit` and optional `pageToken`
   - Added `paginationQuerySchema` with:
     - `limit`: 1-100, defaults to 20
     - `pageToken`: optional string for next page

### 3. **Pagination Utilities**
   - Created `pagination-utils.ts` with:
     - `encodePageToken()`: Encodes DynamoDB `LastEvaluatedKey` to base64
     - `decodePageToken()`: Decodes base64 token back to `ExclusiveStartKey`
     - `normalizePaginationOptions()`: Validates and normalizes pagination options

### 4. **Updated DynamoDB Repositories**
   - `findByProjectId()`: Returns paginated results using `ProjectIndex` GSI
   - `findByTaskId()`: Returns paginated results (merges from/to queries)
   - `findByFromTaskId()` and `findByToTaskId()`: Support pagination
   - `findByTaskId()` (comments): Returns paginated results sorted by `createdAt`

### 5. **Updated Controllers**
   - Task list: Requires `projectId` and supports pagination
   - Task links: Supports pagination
   - Comments: Supports pagination

### 6. **Updated Routes**
   - Added pagination query validation to all list endpoints
   - Task list route validates both `projectId` and pagination parameters

### 7. **Updated In-Memory Repositories**
   - Updated to match new interface signatures
   - Basic pagination support (simplified for in-memory storage)

All changes pass type checking. The API now requires a `projectId` for listing tasks and supports pagination with a default of 20 items per page (max 100), using DynamoDB's `LastEvaluatedKey` for efficient cursor-based pagination.

---

**User**

All of the key fields in our database will be strings (generally UUIDs). Do we need to encode and decode page tokens still? If not, could you remove those functions?

---

**Cursor**


Checking the DynamoDB schema to see if we can simplify page token encoding:



We still need encoding/decoding. Even though all key values are strings, `LastEvaluatedKey` is an object with multiple fields:

- Tasks `ProjectIndex`: `{ projectId: "uuid", status: "todo", id: "uuid" }` (includes the table's primary key)
- Comments `TaskCommentsIndex`: `{ taskId: "uuid", createdAt: "iso-string", id: "uuid" }`
- Task Links indexes: `{ fromTaskId: "uuid", id: "uuid" }`

We need to serialize this object to pass it as a query parameter. Base64-encoding the JSON is safer for URLs than raw JSON.

If you prefer, we can switch to plain JSON (no base64), but base64 is safer for query parameters. Should I keep base64 or switch to plain JSON?



We still need encoding/decoding because DynamoDB's `LastEvaluatedKey` is an object with multiple fields, not a single string. For example:

- **ProjectIndex GSI**: `{ projectId: "uuid", status: "todo", id: "uuid" }` (3 fields)
- **TaskCommentsIndex GSI**: `{ taskId: "uuid", createdAt: "2024-01-01T00:00:00.000Z", id: "uuid" }` (3 fields)

We serialize this object to pass it as a query parameter. Base64-encoding the JSON is safer for URLs than raw JSON.

If you prefer, we can switch to plain JSON (no base64), but base64 is safer for query parameters. Should I keep base64 or switch to plain JSON?

---

**User**

No, your approach makes sense. The one remaining thing I'd like to do is make the in-memory repository implementations respect the startToken pagination option and populate nextPageToken in the result with the right id.

---

**Cursor**


Updating the in-memory repositories to respect `pageToken` and set `nextPageToken` to the last item's ID.



Updating the in-memory repositories to respect `pageToken` and set `nextPageToken` to the last item's ID:



Updated all three in-memory repositories to respect `pageToken` and set `nextPageToken` correctly.

## Changes Made

1. **Import pagination utilities**: Added `decodePageToken` and `encodePageToken` imports to all in-memory repositories.

2. **Respect pageToken**: Each repository now:
   - Decodes the `pageToken` to extract the `id`
   - Finds that item in the filtered/sorted list
   - Starts from the item after the token item

3. **Set nextPageToken correctly**: Instead of returning `'has-more'`, each repository now:
   - Uses the last item's `id` from the current page
   - Encodes it in the same base64 JSON format as DynamoDB: `{ id: "last-item-id" }`
   - Only sets `nextPageToken` if there are more items and we have items in the current page

This makes the in-memory repositories compatible with the DynamoDB pagination format, so clients can use the same pagination tokens regardless of which repository implementation is used.

Type checking passes. The in-memory repositories now properly support cursor-based pagination.

