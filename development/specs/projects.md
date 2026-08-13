# Projects

## Table of Contents

- [Tables](#tables)
- [Frontend Functionality](#frontend-functionality)
- [Backend Endpoints](#backend-endpoints)
- [List All Projects](#sec:list-projects)
  - [Frontend](#sec:frontend-list-projects)
  - [Backend](#sec:backend-list-projects)
- [Project Information Retrieval](#sec:project-info)
  - [Frontend](#sec:frontend-project-info)
  - [Backend](#sec:backend-project-info)
- [Consensus Mapping (Codebook)](#sec:consensus)
  - [Frontend](#sec:frontend-consensus)
  - [Backend — browse](#sec:backend-consensus)
  - [Backend — download](#sec:backend-consensus-download)
- [Create New Project](#sec:create-project)
  - [Frontend](#sec:frontend-create-project)
  - [Backend](#sec:backend-create-project)
  - [Sequence Diagram](#sequence-diagram)
- [Edit a Project](#sec:edit-project)
  - [Frontend](#sec:frontend-edit-project)
  - [Backend](#sec:backend-edit-project)

## Tables

- Projects are stored in the [projects table](data-structures.md#sec:projects)

## Frontend Functionality

- [Users can view SHINE projects on the landing page](#sec:frontend-list-projects).
- [Users can view a project page](#sec:frontend-project-info).
- [Users can browse and download the consensus mapping (codebook)](#sec:frontend-consensus).
- [Members can create a new project](#sec:frontend-create-project).
- [Members can edit an existing project](#sec:frontend-edit-project).

## Backend Endpoints

- [List all projects](#sec:backend-list-projects).
- [Project information retrieval](#sec:backend-project-info).
- [Browse consensus mapping (paginated)](#sec:backend-consensus).
- [Download consensus mapping](#sec:backend-consensus-download).
- [Create new project](#sec:backend-create-project).
- [Edit a project](#sec:backend-edit-project).

<a id="sec:list-projects"></a>
## List All Projects

Unauthenticated user feature.

<a id="sec:frontend-list-projects"></a>
### Frontend

- Route: `projects/`
- Task: **show all projects**: Here any user can see all SHINE projects.
- Type: Read

- Navigation:
  - The user loads the SHINE landing page.
  - The project list is visible directly on the landing page.

- Page:
  - Shows all projects as cards or list rows.
  - Each entry shows: project name, description, data model, vocabulary list, partner names.
  - Projects can be filtered via the global search bar (see [global search](global.md#sec:frontend-global-search)).

- Processing:
  - The [endpoint to list all projects](#sec:backend-list-projects) is called on landing page load.
  - Retrieve Partner `name` for each Partner UUID in project summaries to display.
  - On success, the project list is rendered.
  - On error, an inline load-error notice is shown.

<a id="sec:backend-list-projects"></a>
### Backend

- Endpoint: `GET /projects`
- Content-Type: `application/json`
- Usage: `frontend`

- Input: none.

- Processing:
  1. Query the projects table for all records.
  2. Join with the [partnership](data-structures.md#sec:partnership) table to resolve partner names for each project.
  3. Return project summaries (`id`, `name`, `description`, `dataModels`, `vocabularies`, `collections`, `tools`, `partners[]` as `Partner` with `id` and `name`).

<a id="sec:project-info"></a>
## Project Information Retrieval

Unauthenticated user feature.

<a id="sec:frontend-project-info"></a>
### Frontend

- Route: `projects/{Project.id}`
- Task: **show project information**: Here any user can see the project overview page.
- Type: Read

- Navigation:
  - The user clicks a project card on the landing page.

- Page:
  - Shows all project metadata: name, description, data model, vocabularies, collections, tools.
  - Shows project statistics: total mapping rows, validated (consensus) row count, vocabulary count.
  - Shows the list of partner institutions with logos.
  - When authenticated: shows project members with roles.
  - Provides navigation links to the workbench, codebook, and [discussions](discussions.md#sec:frontend-list-discussions) views.
  - When authenticated as a project member: provides an `Edit project` action.

- Processing:
  - The [endpoint to retrieve project info](#sec:backend-project-info) is called with `Project.id` and `token` when the user is logged in.
  - Retrieve Member `username` for each Member UUID in `members[]` to display.
  - Retrieve Partner `name` for each Partner UUID in `partners[]` to display.
  - On success, the project page is rendered.
  - On error (project not found), a 404 message is shown.

<a id="sec:backend-project-info"></a>
### Backend

- Endpoint: `GET /projects/{Project.id}`
- Content-Type: `application/json`
- Usage: `frontend`

- Input:
  - `Project.id`: UUID of the corresponding Project.
  - `token` *(optional)*: access token in the `Authorization: Bearer` header.

- Processing:
  1. Query the projects table for the record matching `Project.id` (UUID).
  2. Join with the [partnership](data-structures.md#sec:partnership) table.
  3. If `token` is valid: join the [membership](data-structures.md#sec:membership) table, include `members[]` (`id`, `username`, `name`, `roles[]`).
  4. Compute workbench statistics: total rows, validated rows, distinct vocabulary count.
  5. Derive `vocabularies`: query `DISTINCT sourceVocabularyId ∪ targetVocabularyId` from the project's workbench rows.
  6. Return the full project record with metadata, statistics, `partners[]` (`id`, `name`, `logo`, `link`, `type`), and `members[]` when authenticated.

<a id="sec:consensus"></a>
## Consensus Mapping (Codebook)

Unauthenticated user feature.

The codebook **browse** and **download** are separate backend endpoints. The table is
virtualized: the frontend loads only a chunk of rows at a time and fetches more as the
user scrolls. Download always requests the full validated set from a dedicated endpoint
and must not reuse the partially loaded table state (which may be incomplete).

<a id="sec:frontend-consensus"></a>
### Frontend

- Routes:
  - `projects/{Project.id}/codebook` — interactive codebook table view.
  - Download is triggered from within this page via a separate backend call.
- Task: **browse and download consensus mapping**: Here any user can browse the validated
  mappings for a project and optionally download them as JSON.
- Type: Read

- Navigation:
  - The user navigates to a project page and clicks `Codebook`, or follows a direct link.
  - From the codebook page, the user clicks `Download consensus` to export.

- Page:
  - Shows a searchable, filterable, virtualized table of `Validated` workbench rows
    (`WorkbenchRows` `"mapping"` view: core fields only). Only the visible window of rows
    is held in memory; further chunks load on scroll.
  - Has a `Download consensus` button that triggers a dedicated download request for the
    full consensus set.
  - On error loading rows or downloading, a failure notice is shown inline.

- Processing:
  - On page load (and as the user scrolls): the [paginated consensus browse endpoint](#sec:backend-consensus) is called with `offset` and `limit`.
  - On `Download consensus`: the [consensus download endpoint](#sec:backend-consensus-download) is called. The frontend must not build the download from table-loaded chunks.
  - An empty-state notice is shown if no validated rows exist for the project.

<a id="sec:backend-consensus"></a>
### Backend — browse

- Endpoint: `GET /projects/{Project.id}/codebook`
- Content-Type: `application/json`
- Usage: `frontend`

- Input:
  - `Project.id`: UUID of the corresponding Project.
  - `offset`: non-negative integer. Number of validated rows to skip. Default `0`.
  - `limit`: positive integer. Maximum number of rows to return in this chunk. Default and maximum are implementation-defined (e.g. default `100`, max `500`).

- Processing:
  1. Query the workbench table for rows belonging to `Project.id` where `validationStatus = Validated`, applying a stable sort, then `OFFSET` / `LIMIT`.
  2. Return a page of `WorkbenchRows` using the `"mapping"` view
     (fields: `sourceVocabularyId`, `sourceCode`, `sourceName`, `targetVocabularyId`,
     `targetConceptCode`, `targetConceptName`, and optional `matchScore`), plus paging metadata:

     ```json
     {
       "items": [...],
       "offset": 0,
       "limit": 100,
       "total": 1250
     }
     ```

<a id="sec:backend-consensus-download"></a>
### Backend — download

- Endpoint: `GET /projects/{Project.id}/codebook/download`
- Content-Type: `application/json`
- Usage: `frontend`

- Input:
  - `Project.id`: UUID of the corresponding Project.

- Processing:
  1. Query the workbench table for **all** rows belonging to `Project.id` where `validationStatus = Validated`.
  2. Return the full `WorkbenchRows[]` array using the `"mapping"` view
     (same fields as the browse endpoint). This response is intended for file download only;
     it is not used to populate the virtualized table.

<a id="sec:create-project"></a>
## Create New Project

<a id="sec:frontend-create-project"></a>
### Frontend

- Route: `projects/new`
- Task: **create project**: Here an authenticated SHINE member creates a new mapping project.
- Type: Create

- Navigation:
  - The user clicks `New project` on the landing page.
  - If not authenticated, the user is redirected to the identity provider login page, then returned to the create-project form after successful authentication.

- Page:
  - Shows a form with:
    - `Project name` (required): free text.
    - `Description` (required): short free-text description.
    - `Members` (required, multi-select): pick by `username`. Options from [list members](members.md#sec:backend-list-members).
    - `Partners` (required, multi-select): pick by `name`. Options from [retrieve all partners](partners.md#sec:backend-all-partners).
    - `Contact` (required): short free-text for a name or a URL to a contact page.
    - `Base mapping` (optional): provide a base mapping JSON array to seed the workbench at creation.
    - When `Base mapping` is provided: `Semantic expert` and `Domain expert` reviewer dropdowns (required), populated from the selected **Members** list.
    - `Data Models` (multi-select): select one or more data models for the project.
    - `Tools` (multi-select): select one or more tools for the project.
    - `Collections` (multi-select): select one or more collections for the project.
  - The `Create` button is disabled until all required fields are filled.
  - On submission, a loading state is shown.
  - On success, the user is navigated to the new project page (`projects/{Project.id}` using the UUID returned in the `201 Created` response).
  - On error, a descriptive error message is shown inline.

- Processing:
  1. On form load: call [list members](members.md#sec:backend-list-members) and [retrieve all partners](partners.md#sec:backend-all-partners).
  2. On submit: retrieve Member `id` for each selected `username`; retrieve Partner `id` for each selected `name`; if `baseMapping` is set, retrieve reviewer `id`s from the selected Members list.
  3. [Create project](#sec:backend-create-project) with `memberIds`, `partnerIds`, and reviewers when applicable.
  - Errors: unknown username or partner name, missing required fields, insufficient permissions, invalid base mapping format.

<a id="sec:backend-create-project"></a>
### Backend

- Endpoint: `POST /projects`
- Content-Type: `application/json` with:

  ```json
  {
    "name": "My Project",
    "description": "Short description.",
    "contact": "John Doe",
    "collections": ["Measurements", "Condition"],
    "tools": ["Usagi"],
    "dataModels": ["OMOP CDM"],
    "memberIds": ["550e8400-e29b-41d4-a716-446655440001", "550e8400-e29b-41d4-a716-446655440002"],
    "partnerIds": ["660e8400-e29b-41d4-a716-446655440001", "660e8400-e29b-41d4-a716-446655440002"],
    "baseMapping": [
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

  `baseMapping` is optional. When provided, `reviewerSemanticExpert` and `reviewerDomainExpert` are required (same as [upload a mapping](workbenches.md#sec:backend-upload-mapping)).
  Within `baseMapping`, `matchScore` is optional on each `Mapping` (omit when the source dataset does not provide scores).

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header, carrying the requesting user's identity.
  - `name`: human-readable project title. Required, non-empty.
  - `description`: short description. Required, non-empty.
  - `contact`: contact reference. Required, non-empty.
  - `collections`: non-empty list of clinical data domain values. Each must be a valid `Enum` value (`Measurements`, `Observations`, `Condition`, `Drug`, `Procedure`, `Device`, etc).
  - `tools`: non-empty list of mapping tool values. Each must be a valid `Enum` value (`Usagi`, `Athena`, etc).
  - `dataModels`: non-empty list of data models values. Each must be a valid `Enum` value (`OMOP CDM`, etc).
  - `memberIds`: non-empty list of member UUIDs.
  - `partnerIds`: non-empty list of partner UUIDs.
  - `baseMapping`: optional JSON array of `Mapping` objects to seed the project workbench at creation time.
  - `reviewerSemanticExpert`: required when `baseMapping` is provided. Member UUID.
  - `reviewerDomainExpert`: required when `baseMapping` is provided. Member UUID.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user is a registered SHINE member (holds any platform role).
  2. Assert: `name` and `description` are non-empty.
  3. Assert: `collections` is non-empty and all values are valid enum values.
  4. Assert: `tools` is non-empty and all values are valid enum values.
  5. Assert: `dataModels` is non-empty and all values are valid enum values.
  6. Assert: each `memberId` is a valid member UUID.
  7. Assert: each `partnerId` is a valid partner UUID.
  8. If `baseMapping` is provided: assert it is a valid JSON array where each element conforms to the `Mapping` schema (`matchScore` optional); assert `reviewerSemanticExpert` and `reviewerDomainExpert` are present; assert each is in `memberIds`; assert `reviewerSemanticExpert` holds the `semantic_expert` platform role; assert `reviewerDomainExpert` holds the `domain_expert` platform role.

- Processing:
  1. Generate a UUID as the project's internal primary key.
  2. Insert the project record into the projects table.
  3. Insert [membership](data-structures.md#sec:membership) rows for each `memberId`, and auto-add the creator's UUID if not already in `memberIds`.
  4. Insert [partnership](data-structures.md#sec:partnership) rows for each `partnerId`.
  5. If `baseMapping` is provided, insert each as `WorkbenchRows` with a generated UUID (`id` / `workbenchId`), `validationStatus = Pending`, assigned reviewers, and `author` = creator UUID from token.
  6. Return `201 Created` with the created project record.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Member
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database

    Member->>FE: Fills create project form
    FE->>BE: GET /members<br/>Authorization: Bearer {token}
    BE-->>FE: Member[]
    FE->>BE: GET /partners
    BE-->>FE: Partner[]
    Member->>FE: Submit (usernames and partner names selected)
    FE->>FE: Retrieve Member id for each username
    FE->>FE: Retrieve Partner id for each name
    FE->>BE: POST /projects<br/>Authorization: Bearer {token}
    BE->>BE: Validate token, extract member UUID
    BE->>DB: Check user is a registered SHINE member
    DB-->>BE: Membership confirmed
    BE-->>BE: Generate project UUID
    BE->>DB: INSERT project record
    DB-->>BE: Project created
    BE->>DB: INSERT membership rows
    BE->>DB: INSERT partnership rows
    alt Base mapping provided
        BE->>BE: Validate baseMapping and reviewer role asserts
        BE->>DB: INSERT WorkbenchRows (UUID workbenchId, Pending, reviewers, author)
        DB-->>BE: Rows inserted
    end
    BE-->>FE: 201 Created { project }
    FE-->>Member: Navigate to new project page
```

<a id="sec:edit-project"></a>
## Edit a Project

Authenticated member feature. Only members of the project may edit it.

<a id="sec:frontend-edit-project"></a>
### Frontend

- Route: `projects/{Project.id}/edit`
- Task: **edit project**: Here an authenticated project member updates project metadata, membership, or partners.
- Type: Update

- Navigation:
  - The member navigates to the project page and clicks `Edit project`.
  - If not authenticated, the member is redirected to the identity provider login page, then returned to the edit form.

- Page:
  - Shows a pre-filled form with the same fields as [create project](#sec:frontend-create-project), excluding `Base mapping` (mappings are managed via the workbench upload flow).
  - Members and partners use the same picklists (`username` / partner `name`).
  - The `Save` button is disabled until all required fields are filled.
  - On submission, a loading state is shown.
  - On success, the user is navigated back to `projects/{Project.id}`.
  - On error, a descriptive error message is shown inline.

- Processing:
  1. On form load: call [project info](#sec:backend-project-info), [list members](members.md#sec:backend-list-members), and [retrieve all partners](partners.md#sec:backend-all-partners).
  2. On submit: retrieve Member `id` for each selected `username`; retrieve Partner `id` for each selected `name`.
  3. Call [edit project](#sec:backend-edit-project).

<a id="sec:backend-edit-project"></a>
### Backend

- Endpoint: `PATCH /projects/{Project.id}`
- Content-Type: `application/json` with (all fields optional; at least one required):

  ```json
  {
    "name": "My Project (updated)",
    "description": "Updated description.",
    "contact": "Jane Doe",
    "collections": ["Measurements", "Condition", "Procedure"],
    "tools": ["Usagi", "Athena"],
    "dataModels": ["OMOP CDM"],
    "memberIds": ["550e8400-e29b-41d4-a716-446655440001", "550e8400-e29b-41d4-a716-446655440003"],
    "partnerIds": ["660e8400-e29b-41d4-a716-446655440001"]
  }
  ```

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header, carrying the requesting user's identity.
  - `Project.id`: UUID of the project to update.
  - `name`, `description`, `contact`, `collections`, `tools`, `dataModels`, `memberIds`, `partnerIds`: optional fields to update.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user is a member of `Project.id`.
  2. Assert: `Project.id` exists.
  3. Assert: at least one updatable field is provided.
  4. If list fields are provided: assert they are non-empty and values are valid (same rules as create).
  5. If `memberIds` / `partnerIds` are provided: assert each ID exists.

- Processing:
  1. Update provided project metadata fields.
  2. If `memberIds` is provided: replace [membership](data-structures.md#sec:membership) rows with the new set (always retain at least one member; ensure the requesting user remains a member unless another admin path applies).
  3. If `partnerIds` is provided: replace [partnership](data-structures.md#sec:partnership) rows with the new set.
  4. Return `200 OK` with the updated project record.
