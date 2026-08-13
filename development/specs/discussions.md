# Discussions

## Table of Contents

- [Tables](#tables)
- [Frontend Functionality](#frontend-functionality)
- [Backend Endpoints](#backend-endpoints)
- [List discussions for a project](#sec:list-discussions)
  - [Frontend](#sec:frontend-list-discussions)
  - [Backend](#sec:backend-list-discussions)
- [Create a discussion](#sec:create-discussion)
  - [Frontend](#sec:frontend-create-discussion)
  - [Backend](#sec:backend-create-discussion)
  - [Sequence Diagram](#sequence-diagram)
- [Add a comment to an existing discussion](#sec:add-comment)
  - [Frontend](#sec:frontend-add-comment)
  - [Backend](#sec:backend-add-comment)
  - [Sequence Diagram](#sequence-diagram-1)

Authenticated member feature. Only authenticated project members may view, open, or comment on discussion threads.

Discussions are anchored to individual workbench rows via `workbenchId` (= `Workbench.id`, a UUID generated for each row on insert — see [Workbench](data-structures.md#sec:workbench)). Discovery and participation happen on a dedicated discussions page rather than by scrolling the full workbench table.

## Tables

- Discussion threads are stored in the [discussion table](data-structures.md#sec:discussion).
- Discussion comments are stored in the [comment table](data-structures.md#sec:comment).

## Frontend Functionality

- [Members can view all discussions for a project](#sec:frontend-list-discussions).
- [Members can create a new discussion](#sec:frontend-create-discussion).
- [Members can add a comment to an existing discussion](#sec:frontend-add-comment).

## Backend Endpoints

- [List discussions for a project](#sec:backend-list-discussions).
- [Create a discussion](#sec:backend-create-discussion).
- [Add a comment to an existing discussion](#sec:backend-add-comment).

<a id="sec:list-discussions"></a>
## List discussions for a project

<a id="sec:frontend-list-discussions"></a>
### Frontend

- Route: `projects/{Project.id}/discussions`
- Task: **view discussions**: Here an authenticated project member views all discussion threads
  for the project, optionally filtered to a specific workbench row.
- Type: Read

- Navigation:
  - The member navigates to the project page and opens `Discussions`, or follows a direct link.
  - If not authenticated, the member is redirected to the identity provider login page.
  - From the workbench, a `Discuss` action on a row navigates here with that row pre-selected (`?workbenchId={Workbench.id}`).

- Page:
  - Shows a list of discussion threads for the project (not the full workbench table).
  - Each thread summary shows: linked source/target concept labels, comment count, last activity, and `username` of the creator.
  - Selecting a thread opens it inline (comments nested) and highlights the linked workbench row summary.
  - An empty-state notice is shown if no threads exist yet.
  - A filter control can narrow the list to a single `workbenchId`.
  - On error, an inline error notice is shown.

- Processing:
  - The [list discussions endpoint](#sec:backend-list-discussions) is called with `Project.id` (and optional `workbenchId`).
  - Retrieve Member `username` for each `createdBy` UUID to display.
  - On success, the discussions page renders the threads.

<a id="sec:backend-list-discussions"></a>
### Backend

- Endpoint: `GET /projects/{Project.id}/discussions`
- Content-Type: `application/json`
- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header, carrying the requesting user's identity.
  - `Project.id`: UUID of the corresponding Project.
  - `workbenchId` *(optional query param)*: UUID of a `Workbench` row (`Workbench.id`). When provided, only threads anchored to that row are returned.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user is a member of `Project.id`.
  2. If `workbenchId` is provided: assert it exists in the workbench table and belongs to `Project.id`.

- Processing:
  1. Query the discussion table for all threads where `projectId = Project.id` (and `workbenchId` matches the filter when provided).
  2. For each thread, query the comment table and nest the comments inline.
  3. Return the ordered array of discussion threads, each with its comments:

     ```json
     [
       {
         "id": "uuid",
         "workbenchId": "666e7700-e29b-41d4-a716-446655446666",
         "createdAt": "2026-01-15T10:00:00Z",
         "createdBy": "550e8400-e29b-41d4-a716-446655440001",
         "comments": [
           {
             "id": "uuid",
             "body": "This mapping looks correct to me.",
             "createdAt": "2026-01-15T10:05:00Z",
             "createdBy": "550e8400-e29b-41d4-a716-446655440002"
           }
         ]
       }
     ]
     ```

<a id="sec:create-discussion"></a>
## Create a discussion

<a id="sec:frontend-create-discussion"></a>
### Frontend

- Route: `projects/{Project.id}/discussions` (new-discussion form on the discussions page)
- Task: **open discussion**: Here an authenticated project member opens a new discussion thread
  on a specific workbench row.
- Type: Create

- Navigation:
  - The member is on the discussions page (optionally with a `workbenchId` already selected).
  - The member clicks `New discussion`, picks a workbench row if none is selected, and types an opening message.
  - The member clicks `Submit`.

- Page:
  - Shows a form: workbench-row picker (searchable by source/target concept) and a text input for the opening comment.
  - On submission, a loading state is shown.
  - On success, the new thread appears at the top of the discussion list.
  - On error, a descriptive error message is shown inline.

- Processing:
  - The [open discussion endpoint](#sec:backend-create-discussion) is called with `workbenchId` and `body`.
  - A success is when the backend returns `201 Created` and the new thread is visible.

<a id="sec:backend-create-discussion"></a>
### Backend

- Endpoint: `POST /projects/{Project.id}/workbenches/{workbenchId}/discussions`
- Content-Type: `application/json` with:

  ```json
  {
    "body": "Should this map to SNOMED 233604007 instead?"
  }
  ```

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header, carrying the requesting user's identity.
  - `Project.id`: UUID of the corresponding Project.
  - `workbenchId`: UUID of the target `Workbench` row (`Workbench.id`).
  - `body`: opening comment text. Required, non-empty.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user is a member of `Project.id`.
  2. Assert: `workbenchId` exists in the workbench table and belongs to `Project.id`.
  3. Assert: `body` is non-empty.

- Processing:
  1. Generate a UUID as the discussion's internal primary key.
  2. Insert a DISCUSSION record (`projectId`, `workbenchId`, `createdBy` = member UUID from token).
  3. Insert a COMMENT record with `body` as the opening message (`createdBy` = member UUID from token).
  4. Return `201 Created` with the created discussion including its first comment.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Member
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database

    Member->>FE: Types opening message, clicks Submit
    FE->>BE: POST /projects/{id}/workbenches/{workbenchId}/discussions<br/>Authorization: Bearer {token}<br/>body: { body }
    BE->>BE: Validate token, extract user identity
    BE->>DB: Check user is a member of Project.id
    DB-->>BE: Membership confirmed
    BE->>DB: Check workbenchId exists and belongs to Project.id
    DB-->>BE: Row confirmed
    BE->>DB: INSERT DISCUSSION record
    DB-->>BE: Discussion created
    BE->>DB: INSERT COMMENT record (opening message)
    DB-->>BE: Comment created
    BE-->>FE: 201 Created { discussion with first comment }
    FE-->>Member: New thread appears on discussions page
```

<a id="sec:add-comment"></a>
## Add a comment to an existing discussion

<a id="sec:frontend-add-comment"></a>
### Frontend

- Route: `projects/{Project.id}/discussions` (reply input within a thread)
- Task: **add comment**: Here an authenticated project member posts a reply to an existing
  discussion thread on a workbench row.
- Type: Create

- Navigation:
  - The member has a thread open on the discussions page.
  - The member types a reply in the thread's comment input and clicks `Post`.

- Page:
  - Shows a reply input at the bottom of each discussion thread.
  - On submission, a loading state is shown.
  - On success, the new comment appears at the end of the thread.
  - On error, a descriptive error message is shown inline.

- Processing:
  - The [add comment endpoint](#sec:backend-add-comment) is called.
  - A success is when the backend returns `201 Created` and the comment is visible in the thread.

<a id="sec:backend-add-comment"></a>
### Backend

- Endpoint: `POST /discussions/{Discussion.id}/comments`
- Content-Type: `application/json` with:

  ```json
  {
    "body": "I agree, the match score of 0.95 supports this choice."
  }
  ```

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header, carrying the requesting user's identity.
  - `Discussion.id`: The ID of the target Discussion thread.
  - `body`: comment text. Required, non-empty.

- Pre-Condition Checks:
  1. Assert: `token` is valid.
  2. Assert: `Discussion.id` exists; resolve `projectId` and `workbenchId` from the discussion record.
  3. Assert: the requesting user is a member of the resolved `projectId`.
  4. Assert: the resolved `workbenchId` still exists in the workbench table and belongs to that project.
  5. Assert: `body` is non-empty.

- Processing:
  1. Generate a UUID as the comment's internal primary key.
  2. Insert a COMMENT record (`discussionId = Discussion.id`, `body`, `createdBy` = member UUID from token).
  3. Return `201 Created` with the created comment.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Member
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database

    Member->>FE: Types reply, clicks Post
    FE->>BE: POST /discussions/{discussionId}/comments<br/>Authorization: Bearer {token}<br/>body: { body }
    BE->>BE: Validate token, extract user identity
    BE->>DB: Load Discussion; resolve projectId and workbenchId
    DB-->>BE: Discussion found
    BE->>DB: Check user is a member of projectId
    DB-->>BE: Membership confirmed
    BE->>DB: Check workbenchId still exists for projectId
    DB-->>BE: Workbench confirmed
    BE->>DB: INSERT COMMENT record
    DB-->>BE: Comment created
    BE-->>FE: 201 Created { comment }
    FE-->>Member: New comment appears at the end of the thread
```
