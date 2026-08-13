# Reviews

## Table of Contents

- [Reviews](#reviews)
  - [Table of Contents](#table-of-contents)
  - [Tables](#tables)
  - [Frontend Functionality](#frontend-functionality)
  - [Backend Endpoints](#backend-endpoints)
  - [Submit a review](#submit-a-review)
    - [Frontend](#frontend)
    - [Backend](#backend)
    - [Sequence Diagram](#sequence-diagram)

Authenticated member feature. Only platform members who hold the `semantic_expert` or `domain_expert` role, are members of the project, and are assigned as reviewer on the target row may submit reviews.

## Tables

- Review submissions are stored in the [review table](data-structures.md#sec:review) (`id`, `createdAt`, `createdBy`, nested `reviews[]`).
- Live per-row outcomes are also written on the [workbench table](data-structures.md#sec:workbench) (`reviewSemanticExpert`, `reviewDomainExpert` fields).

## Frontend Functionality

- [Reviewers can submit a review for one or more workbench rows](#sec:frontend-submit-review).

## Backend Endpoints

- [Submit a review](#sec:backend-submit-review).

<a id="sec:submit-review"></a>
## Submit a review

<a id="sec:frontend-submit-review"></a>
### Frontend

- Route: `projects/{Project.id}/workbenches` (review actions triggered in-page)
- Task: **submit review**: Here an authenticated reviewer (semantic or domain expert) accepts or
  denies one or more workbench rows assigned to them.
- Type: Update

- Navigation:
  - The reviewer navigates to the project workbench.
  - If not authenticated, the reviewer is redirected to the identity provider login page.
  - **Single row**: the reviewer clicks `Accept` or `Deny` on an individual row in the workbench table.
  - **Batch**: the reviewer opens the review queue (rows assigned to them), processes multiple
    rows, and submits all outcomes at once.

- Page:
  - Shows the workbench table filtered to rows where `reviewerSemanticExpert` or `reviewerDomainExpert` matches the reviewer's UUID from token.
  - Each row has `Accept` and `Deny` action buttons.
  - Batch mode shows a review queue panel with a `Submit all` button.
  - On submission, a loading state is shown.
  - On success, the reviewed rows update their status in the workbench table.
  - On error, a descriptive error message is shown inline.

- Processing:
  - Retrieve Member `username` for each `reviewer*` UUID to display.
  - The [submit review endpoint](#sec:backend-submit-review) is called with a `reviews` array.
  - A single-row action sends `[{ workbenchId, outcome }]`; a batch action sends multiple entries.
  - `workbenchId` is the workbench row UUID (`Workbench.id`).
  - A success is when the backend returns `200 OK` with the created `Review` envelope and the affected rows reflect the new review outcomes.

<a id="sec:backend-submit-review"></a>
### Backend

- Endpoint: `POST /projects/{Project.id}/workbenches/review`
- Content-Type: `application/json` with:

  ```json
  {
    "reviews": [
      { "workbenchId": "666e7700-e29b-41d4-a716-446655446666", "outcome": "accept" },
      { "workbenchId": "777e8800-e29b-4554-a716-446655e4477e",   "outcome": "deny"   }
    ]
  }
  ```

  Each element is a `ReviewInput` — see [Data structures](data-structures.md#sec:workbench-goa-types).
  A single-row review is a one-element array; batch reviews send multiple elements.
  The backend wraps the submission in a [Review](data-structures.md#sec:review) envelope (`id`, `createdAt`, `createdBy`) for audit tracking.

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header, carrying the requesting user's identity.
  - `Project.id`: UUID of the corresponding Project.
  - `reviews`: non-empty array of `ReviewInput` objects. Each must contain:
    - `workbenchId`: UUID of the target `Workbench` row (`Workbench.id`).
    - `outcome`: one of `accept` or `deny`.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user is a member of `Project.id`.
  2. Assert: the requesting user holds the `semantic_expert` or `domain_expert` role.
  3. Assert: `reviews` is non-empty and each entry contains a `workbenchId` and a valid `outcome`.
  4. Assert: each `workbenchId` exists in the workbench table and belongs to `Project.id` (reject the request if any key is missing or stale).
  5. Assert: token member UUID matches `reviewerSemanticExpert` or `reviewerDomainExpert` on each row (by role).

- Processing:
  1. Resolve the requesting user's role for this project:
     - user is a member of `Project.id`
     - `semantic_expert` → write to `reviewSemanticExpert`.
     - `domain_expert` → write to `reviewDomainExpert`.
  2. Generate a review submission UUID and timestamp; set `createdBy` to the reviewer UUID from the token.
  3. Insert a REVIEW record:

     ```json
     {
       "id": "uuid",
       "createdAt": "2026-01-15T10:00:00Z",
       "createdBy": "550e8400-e29b-41d4-a716-446655440001",
       "reviews": [
         { "workbenchId": "666e7700-e29b-41d4-a716-446655446666", "outcome": "accept" },
         { "workbenchId": "777e8800-e29b-4554-a716-446655e4477e",   "outcome": "deny"   }
       ]
     }
     ```

  4. For each entry in `reviews` (after re-checking that `workbenchId` still exists and belongs to `Project.id`):
     - Update the appropriate review outcome field on the `WorkbenchRows`.
     - Set `lastModifiedDate` to now and `author` to reviewer UUID from token.
     - After one reviewer acts, the row remains `Pending` until both review outcome fields are set; the second reviewer's action then sets `validationStatus` to `Validated` or `Rejected`.
     - If both `reviewSemanticExpert` and `reviewDomainExpert` are now set:
       - Both `accept` → `validationStatus = Validated`.
       - Either `deny` → `validationStatus = Rejected`.
  5. Return `200 OK` with the created `Review` envelope and a summary:

     ```json
     {
       "id": "uuid",
       "createdAt": "2026-01-15T10:00:00Z",
       "createdBy": "550e8400-e29b-41d4-a716-446655440001",
       "reviews": [
         { "workbenchId": "666e7700-e29b-41d4-a716-446655446666", "outcome": "accept" },
         { "workbenchId": "777e8800-e29b-4554-a716-446655e4477e",   "outcome": "deny"   }
       ],
       "reviewed": 5,
       "validated": 3,
       "rejected": 2
     }
     ```

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Reviewer
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database

    Reviewer->>FE: Accepts or denies one or more rows, clicks Submit
    FE->>BE: POST /projects/{id}/workbenches/review<br/>Authorization: Bearer {token}<br/>body: { reviews: ReviewInput[] }
    BE->>BE: Validate token, extract member UUID
    BE->>DB: Check member UUID is a member of Project.id
    BE->>DB: Check member UUID has semantic_expert or domain_expert role
    DB-->>BE: Role confirmed
    BE->>BE: Validate each ReviewInput (workbenchId exists, outcome valid, user is assigned reviewer)
    BE->>DB: INSERT REVIEW record (id, createdAt, createdBy, reviews[])
    loop For each ReviewInput
        BE->>DB: Re-check workbenchId exists for Project.id
        BE->>DB: UPDATE WorkbenchRows — set review outcome field
        DB-->>BE: Row updated
        BE->>BE: Check if both review fields are now set
        alt Both set — both accept
            BE->>DB: UPDATE validationStatus = Validated
        else Both set — at least one deny
            BE->>DB: UPDATE validationStatus = Rejected
        end
    end
    BE-->>FE: 200 OK { Review envelope + reviewed, validated, rejected }
    FE-->>Reviewer: Workbench table refreshes with updated row statuses
```
