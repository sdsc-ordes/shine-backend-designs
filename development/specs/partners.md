# Partners

## Table of Contents

- [Tables](#tables)
- [Frontend Functionality](#frontend-functionality)
- [Backend Endpoints](#backend-endpoints)
- [Retrieve all partners](#sec:all-partners)
  - [Frontend](#sec:frontend-all-partners)
  - [Backend](#sec:backend-all-partners)
- [Retrieve project partners](#sec:project-partners)
  - [Frontend](#sec:frontend-project-partners)
  - [Backend](#sec:backend-project-partners)
- [Add a new partner](#sec:add-partner)
  - [Frontend](#sec:frontend-add-partner)
  - [Backend](#sec:backend-add-partner)
- [Edit a partner](#sec:edit-partner)
  - [Frontend](#sec:frontend-edit-partner)
  - [Backend](#sec:backend-edit-partner)

Partner institutions are organisations that participate in SHINE projects. 

This document uses three access levels: (see [`Members`](members.md) for more details)

- **Unauthenticated Users** — no `Authorization` header required.
- **Authenticated Members** — valid `token` (Bearer token); requesting user is a registered SHINE member.
- **Admin** — requesting user holds the `admin` role.

Partner listing and project–partner views are unauthenticated. Creating and editing a partner is admin-only.

## Tables

- Partners are stored in the [partners table](data-structures.md#sec:partners).
- Project–partner links are stored in the [partnership table](data-structures.md#sec:partnership).

## Frontend Functionality

- [Users can view all SHINE partners on the landing page](#sec:frontend-all-partners).
- [Users can view all partners of a specific project](#sec:frontend-project-partners).
- [Admins can add a new partner institution](#sec:frontend-add-partner).
- [Admins can edit an existing partner institution](#sec:frontend-edit-partner).

## Backend Endpoints

- [Retrieve all partners](#sec:backend-all-partners).
- [Retrieve project partners](#sec:backend-project-partners).
- [Add a new partner](#sec:backend-add-partner).
- [Edit a partner](#sec:backend-edit-partner).

<a id="sec:all-partners"></a>
## Retrieve all partners

Unauthenticated user feature.

<a id="sec:frontend-all-partners"></a>
### Frontend

Used on the landing page and the create-project form (`projects/new`).

- Route: `partners`
- Task: **show all partners on landing page**: Here any user can see all institutions involved in the SHINE collaborative interface.
- Type: Read

- Navigation:
  - The user loads the SHINE landing page.
  - The partners section is visible directly on the landing page without additional navigation.

- Page:
  - Shows a list or grid of all partner institutions.
  - Each entry displays: partner name and logo.
  - Clicking a partner filters the landing project list to show only that partner's projects.

- Processing:
  - The [endpoint to retrieve all partners](#sec:backend-all-partners) is called on landing page load.
  - Retrieve Partner `name` for each Partner UUID to display.
  - On success, the partner grid is rendered.
  - On error, an inline load-error notice is shown.

<a id="sec:backend-all-partners"></a>
### Backend

- Endpoint: `GET /partners`
- Content-Type: `application/json`
- Usage: `frontend`

- Input: none.

- Processing:
  1. Query the partners table for all records.
  2. Return `Partner[]` (`id`, `name`, `logo`, `link`, `type`).

<a id="sec:project-partners"></a>
## Retrieve project partners

Unauthenticated user feature.

<a id="sec:frontend-project-partners"></a>
### Frontend

- Route: `projects/{Project.id}/partners`
- Task: **show all project partners**: Here any user can see all partner institutions associated with a specific project.
- Type: Read

- Navigation:
  - The user navigates to a project page.
  - The partners section is visible in the project overview.

- Page:
  - Shows a list of partner institutions for the project.
  - Each entry displays: partner name and logo.
  - If no partners are associated, an empty-state notice is shown.

- Processing:
  - The [endpoint to retrieve project partners](#sec:backend-project-partners) is called with `Project.id`.
  - Retrieve Partner `name` for each Partner UUID to display.
  - On success, the partner list is rendered in the project page.
  - On error, an inline error notice is shown.

<a id="sec:backend-project-partners"></a>
### Backend

- Endpoint: `GET /projects/{Project.id}/partners`
- Content-Type: `application/json`
- Usage: `frontend`

- Input:
  - `Project.id`: UUID of the corresponding Project.

- Processing:
  1. Query the [partnership](data-structures.md#sec:partnership) table for all partners associated with `Project.id`.
  2. Join with the partners table to resolve full partner records.
  3. Return `Partner[]` (`id`, `name`, `logo`, `link`, `type`).

<a id="sec:add-partner"></a>
## Add a new partner

Admin feature.

<a id="sec:frontend-add-partner"></a>
### Frontend

- Route: `admin/partners/add`
- Task: **add partner**: Here an admin registers a new partner institution so it can be assigned to projects.
- Type: Create

- Navigation:
  - The admin navigates to the admin panel and clicks `Add partner`.
  - If not authenticated, the user is redirected to the identity provider login page.

- Page:
  - Shows a form with:
    - `Partner name` (required): display name.
    - `Logo` (optional): file upload for the partner logo asset (PNG / SVG).
    - `Link` (required): URL to the partner institution's website.
    - `Projects` (optional, picklist, multi-select)
  - On submission, a loading state is shown.
  - On success, the partner is visible on the landing page and available for project assignment.
  - On error, a descriptive error message is shown inline.

- Processing:
  - The [endpoint to add a partner](#sec:backend-add-partner) is called.

<a id="sec:backend-add-partner"></a>
### Backend

- Endpoint: `POST /partners`
- Content-Type: `multipart/form-data` (to support logo)

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header.
  - `name`: human-readable short name. Required, non-empty.
  - `logo`: optional logo file or base64-encoded image.
  - `link`: optional URL string.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user holds the `admin` role.
  2. Assert: `name` is non-empty.

- Processing:
  1. Generate a UUID as the partner's internal primary key.
  2. Store the logo asset if provided.
  3. Insert the partner record into the partners table.
  4. Return `201 Created` with `Partner` including generated `id` (UUID).

<a id="sec:edit-partner"></a>
## Edit a partner

Admin feature.

<a id="sec:frontend-edit-partner"></a>
### Frontend

- Route: `admin/partners/{Partner.id}/edit`
- Task: **edit partner**: Here an admin updates an existing partner institution's metadata or logo.
- Type: Update

- Navigation:
  - The admin navigates to the admin panel, selects a partner, and clicks `Edit`.
  - If not authenticated, the user is redirected to the identity provider login page.

- Page:
  - Shows a pre-filled form with:
    - `Partner name` (required): display name.
    - `Logo` (optional): file upload to replace the partner logo asset (PNG / SVG).
    - `Link` (optional): URL to the partner institution's website.
    - `Type` (optional): partner category.
  - On submission, a loading state is shown.
  - On success, the updated partner is reflected on the landing page and project pages.
  - On error, a descriptive error message is shown inline.

- Processing:
  - On form load: call [retrieve all partners](#sec:backend-all-partners) (or a project-partner fetch) to pre-fill.
  - The [endpoint to edit a partner](#sec:backend-edit-partner) is called.

<a id="sec:backend-edit-partner"></a>
### Backend

- Endpoint: `PATCH /partners/{Partner.id}`
- Content-Type: `multipart/form-data` (to support logo replacement)

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header.
  - `Partner.id`: UUID of the partner to update.
  - `name`, `logo`, `link`, `type`: optional fields to update (at least one required).

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user holds the `admin` role.
  2. Assert: `Partner.id` exists.
  3. Assert: at least one updatable field is provided.
  4. If `name` is provided: assert it is non-empty.

- Processing:
  1. Store the new logo asset if provided.
  2. Update the partner record with the provided fields.
  3. Return `200 OK` with the updated `Partner`.
