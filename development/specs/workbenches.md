# Workbenches

## Table of Contents

- [Tables](#tables)
- [Frontend Functionality](#frontend-functionality)
- [Backend Endpoints](#backend-endpoints)
- [Workbench](#sec:get-workbench)
  - [Frontend](#sec:frontend-get-workbench)
  - [Backend — browse](#sec:backend-get-workbench)
  - [Backend — download](#sec:backend-download-workbench)
- [Upload a mapping](#sec:upload-mapping)
  - [Frontend](#sec:frontend-upload-mapping)
  - [Backend](#sec:backend-upload-mapping)
  - [Sequence Diagram](#sequence-diagram)
- [Compare a mapping](#sec:compare-mapping)
  - [Frontend](#sec:frontend-compare-mapping)
  - [Backend](#sec:backend-compare-mapping)

## Tables

- Workbench rows are stored in the [workbench table](data-structures.md#sec:workbench)

## Frontend Functionality

- [Users can browse and download the workbench](#sec:frontend-get-workbench).
- [Members can upload a mapping to the workbench](#sec:frontend-upload-mapping).
- [Members can compare a mapping before uploading](#sec:frontend-compare-mapping).

## Backend Endpoints

- [Browse the workbench (cursor-paginated)](#sec:backend-get-workbench).
- [Download the workbench](#sec:backend-download-workbench).
- [Upload a mapping](#sec:backend-upload-mapping).
- [Compare a mapping (dry-run diff)](#sec:backend-compare-mapping).

<a id="sec:get-workbench"></a>
## Workbench

Unauthenticated user feature.

The workbench **browse** and **download** are separate backend endpoints. The table is
virtualized with cursor-based pagination: the frontend loads only a chunk of rows at a time
and fetches more as the user scrolls. Cursor pagination is preferred over offset pagination
for infinite-scroll UIs because it remains stable when rows are inserted or removed while
the user scrolls. Download always requests the full workbench from a dedicated endpoint and
must not reuse the partially loaded table state (which may be incomplete).

For an authenticated member, view and download include reviewer information. For an unauthenticated user, the view and download do not include the reviewer information.

<a id="sec:frontend-get-workbench"></a>
### Frontend

- Routes:
  - `projects/{Project.id}/workbenches` — interactive workbench table view.
  - Download is triggered from within this page via a separate backend call.
- Task: **browse and download workbench**: Here any user can browse the project workbench
  and optionally download it as JSON.
- Type: Read

- Navigation:
  - The user navigates to the project workbench.
  - The user clicks the `Download` button in the workbench toolbar to export.

- Page:
  - Shows a searchable, filterable, virtualized workbench table. Only the visible window of
    rows is held in memory; further chunks load on scroll via the previous page's `nextCursor`.
    If an unauthenticated user, then the `Reviewer` tab is not active (greyed-out).
  - Has a toolbar with export options including a `Download` button that triggers a dedicated
    download request for the full workbench.
  - On error loading rows or downloading, a failure notice is shown inline.

- Processing:
  - On page load (and as the user scrolls): the [cursor-paginated workbench browse endpoint](#sec:backend-get-workbench) is called with `limit` and, for subsequent pages, `cursor` from the previous response's `nextCursor`.
  - On `Download`: the [workbench download endpoint](#sec:backend-download-workbench) is called. The frontend must not build the download from table-loaded chunks.
  - If an unauthenticated user is requesting the download, then — before download — the information about reviews (`username` for each `author` and the review statuses) is removed (or the backend omits it for unauthenticated requests).
  - An empty-state notice is shown if no rows exist for the project.

<a id="sec:backend-get-workbench"></a>
### Backend — browse

- Endpoint: `GET /projects/{Project.id}/workbenches`
- Content-Type: `application/json`
- Usage: `frontend`

- Input:
  - `Project.id`: UUID of the corresponding Project.
  - `cursor` *(optional)*: opaque cursor returned as `nextCursor` from a previous page. Omit for the first page.
  - `limit`: positive integer. Maximum number of rows to return in this chunk. Default and maximum are implementation-defined (e.g. default `100`, max `500`).
  - `token` *(optional)*: access token in the `Authorization: Bearer` header.

- Processing:
  1. Query the workbench table for rows belonging to `Project.id`, ordered by a stable sort key (e.g. `(lastModifiedDate, id)`). When `cursor` is present, continue strictly after that cursor.
  2. If the request is unauthenticated, omit reviewer fields from each row.
  3. Return a page of `WorkbenchRows` (`"default"` view, including `hasConflict`), plus cursor metadata. Member UUID fields returned as-is when authenticated. Each row includes its `id` (= `workbenchId`):

     ```json
     {
       "items": [...],
       "nextCursor": "opaque-cursor-or-null",
       "hasMore": true
     }
     ```

     `nextCursor` is `null` (and `hasMore` is `false`) when there are no further rows.

<a id="sec:backend-download-workbench"></a>
### Backend — download

- Endpoint: `GET /projects/{Project.id}/workbenches/download`
- Content-Type: `application/json`
- Usage: `frontend`

- Input:
  - `Project.id`: UUID of the corresponding Project.
  - `token` *(optional)*: access token in the `Authorization: Bearer` header.

- Processing:
  1. Query the workbench table for **all** rows belonging to `Project.id`.
  2. If the request is unauthenticated, omit reviewer fields from each row.
  3. Return the full `WorkbenchRows[]` array (`"default"` view, including `hasConflict`).
     This response is intended for file download only; it is not used to populate the
     virtualized table.

<a id="sec:upload-mapping"></a>
## Upload a mapping

Authenticated member feature.

<a id="sec:frontend-upload-mapping"></a>
### Frontend

- Route: `projects/{Project.id}/workbenches`
- Task: **upload mapping**: Here an authenticated project member uploads new mappings to the workbench.
- Type: Create

- Navigation:
  - The user navigates to the project workbench.
  - The user clicks the `Upload mapping` button.
  - If not authenticated, the user is redirected to the identity provider login page, then returned to the workbench upload modal.
  - The user provides a mapping JSON payload and assigns reviewer roles.
  - The user clicks `Submit`.

- Page:
  - Has the workbench table.
  - Has an `Upload mapping` button in the toolbar that opens the upload modal.
  - The modal shows:
    - A JSON input or file picker for the mapping payload.
    - Reviewer dropdowns (required): show `username`.
  - On submission, a loading state is shown.
  - On success, the workbench table refreshes to include the merged rows.
  - Rows with `hasConflict = true` are highlighted (multiple `Pending` mappings for the same source).
  - On error, a descriptive error message is shown inline.

- Processing:
  1. On submit: retrieve Member `id` for each selected reviewer `username`.
  2. Call [upload endpoint](#sec:backend-upload-mapping) with UUIDs.

<a id="sec:backend-upload-mapping"></a>
### Backend

- Endpoint: `POST /projects/{Project.id}/mappings`
- Content-Type: `application/json` with:

  ```json
  {
    "mappings": [
      {
        "sourceVocabularyId": "ICD10GM",
        "sourceCode": "J18.9",
        "sourceName": "Pneumonia, unspecified",
        "targetVocabularyId": "SNOMED",
        "targetConceptCode": "233604007",
        "targetConceptName": "Pneumonia",
        "matchScore": 0.95
      }
    ],
    "reviewerSemanticExpert": "550e8400-e29b-41d4-a716-446655440001",
    "reviewerDomainExpert": "550e8400-e29b-41d4-a716-446655440002"
  }
  ```

  Each item in `mappings` is a `Mapping`.
  `matchScore` is optional on each mapping (omit when the source dataset does not provide scores).
  Review-workflow fields (`validationStatus`, `author`, reviewer outcomes, etc.) are set by the backend on insert; they must not be included in the upload payload.
  See [Workbench](data-structures.md#sec:workbench) for the full `WorkbenchRows` type.

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header, carrying the requesting user's identity.
  - `Project.id`: UUID of the corresponding Project .
  - `mappings`: array of `Mapping` objects. Each must contain `sourceVocabularyId`, `sourceCode`, `sourceName`, `targetVocabularyId`, `targetConceptCode`, and `targetConceptName`. `matchScore` is optional.
  - `reviewerSemanticExpert`: Member UUID of the semantic expert.
  - `reviewerDomainExpert`: Member UUID of the domain expert.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user is a member of `Project.id`.
  2. Assert: `mappings` is non-empty and each row contains all required `Mapping` fields with valid value types (`matchScore` may be omitted).
  3. Assert: `reviewerSemanticExpert` holds the `semantic_expert` platform role and is a member of `Project.id`; assert `reviewerDomainExpert` holds the `domain_expert` platform role and is a member of `Project.id`.

- Processing:
  1. For each `Mapping`, keyed by **mapping key** (see [Workbench](data-structures.md#sec:workbench)):
     - Row with same mapping key already exists → skip (no change); `Rejected` rows stay `Rejected`.
     - Otherwise → `INSERT` new row with a generated UUID (`id` / `workbenchId`), `validationStatus = Pending`, assigned reviewers, `author` = uploader UUID from token.
  2. Compute **conflict sources**: all source keys with 2+ `Pending` rows in the project (after merge).
  3. Return `200 OK`:

     ```json
     { "newRows": 12, "skippedRows": 3, "conflicts": [{ "sourceVocabularyId": "ICD10GM", "sourceCode": "J18.9", "sourceName": "Pneumonia, unspecified" }] }
     ```

     `conflicts` lists every source currently in conflict, not only those touched by this upload.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Member
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database

    Member->>FE: Select reviewers (usernames), mapping JSON, Submit
    FE->>FE: Retrieve Member id for each reviewer username
    FE->>BE: POST /projects/{id}/mappings<br/>Authorization: Bearer {token}
    BE->>BE: Validate token, extract member UUID
    BE->>DB: Check user is a member of Project.id
    DB-->>BE: Membership confirmed
    BE->>DB: Check reviewers have required role and are members of Project.id
    DB-->>BE: Reviewers confirmed
    BE->>BE: Validate each Mapping row (required fields, value types)
    loop For each Mapping row
        BE->>DB: Lookup by mapping key
        alt Mapping key exists
            BE->>BE: Skip (no change)
        else New mapping
            BE->>DB: INSERT WorkbenchRows (UUID workbenchId, Pending, reviewers, author)
        end
    end
    BE->>BE: Compute conflicts (sources with 2+ Pending rows)
    BE-->>FE: 200 OK { newRows, skippedRows, conflicts }
    FE-->>Member: Workbench table refreshes with merged WorkbenchRows results
```

<a id="sec:compare-mapping"></a>
## Compare a mapping

Authenticated member feature.

<a id="sec:frontend-compare-mapping"></a>
### Frontend

- Route: `projects/{Project.id}/workbenches/compare`
- Task: **compare mapping**: Here an authenticated project member uploads a local mapping file and inspects a diff against the current workbench without committing any changes.
- Type: Read

- Navigation:
  - The user navigates to the project workbench.
  - The user clicks `Upload mapping` to open the upload modal.
  - If not authenticated, the user is redirected to the identity provider login page, then returned to the modal.
  - The user selects a mapping file and clicks `Compare` before clicking `Submit`.

- Page:
  - Shows the upload modal with a `Compare` step.
  - Displays four sections after compare loads:
    - **New rows**: mappings that would be inserted.
    - **Skipped rows**: mappings that already exist with status other than `Rejected`.
    - **Rejected rows**: mappings that match an existing row with `validationStatus = Rejected` (no upload change; this is presented separately).
    - **Conflict sources**: sources that would have 2+ `Pending` rows after merge.
  - The member can proceed to submit or cancel without any change to the workbench.
  - On error, a descriptive error message is shown inline.

- Processing:
  - The [compare endpoint](#sec:backend-compare-mapping) is called with the selected mapping data.
  - A success is when the backend returns `200 OK` with the diff result.
  - No workbench state is modified by this call.

<a id="sec:backend-compare-mapping"></a>
### Backend

- Endpoint: `POST /projects/{Project.id}/mappings/compare`
- Content-Type: `application/json` with the same body structure as
  [Upload a mapping](workbenches.md#sec:backend-upload-mapping):

  ```json
  {
    "mappings": [
      {
        "sourceVocabularyId": "ICD10GM",
        "sourceCode": "J18.9",
        "sourceName": "Pneumonia, unspecified",
        "targetVocabularyId": "SNOMED",
        "targetConceptCode": "233604007",
        "targetConceptName": "Pneumonia",
        "matchScore": 0.95
      }
    ],
    "reviewerSemanticExpert": "550e8400-e29b-41d4-a716-446655440001",
    "reviewerDomainExpert": "550e8400-e29b-41d4-a716-446655440002"
  }
  ```

  `matchScore` is optional on each mapping, same as upload.

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header, carrying the requesting user's identity.
  - `Project.id`: UUID of the corresponding Project .
  - `mappings`: array of `Mapping` objects. Same validation rules as the upload endpoint (`matchScore` optional).
  - `reviewerSemanticExpert`: Member UUID.
  - `reviewerDomainExpert`: Member UUID.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user is a member of `Project.id`.
  2. Assert: `mappings` is non-empty and each row contains all required `Mapping` fields with valid value types (`matchScore` may be omitted).
  3. Assert: `reviewerSemanticExpert` holds the `semantic_expert` platform role and is a member of `Project.id`; assert `reviewerDomainExpert` holds the `domain_expert` platform role and is a member of `Project.id`.

- Processing:
  1. For each `Mapping`, classify read-only using the same rules as [upload](#sec:backend-upload-mapping), except:
     - Mapping key exists, `validationStatus = Rejected` → `rejectedRows`.
     - Mapping key exists, other status → `skippedRows`.
     - Otherwise → `newRows`.
  2. Compute `conflicts` as all source keys with 2+ `Pending` rows after the hypothetical merge.
  3. Return `200 OK`:

     ```json
     {
       "newRows": [...Mapping],
       "skippedRows": [...Mapping],
       "rejectedRows": [...Mapping],
       "conflicts": [{ "sourceVocabularyId": "...", "sourceCode": "...", "sourceName": "..." }]
     }
     ```
