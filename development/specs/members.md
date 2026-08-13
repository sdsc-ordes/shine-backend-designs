# Members

## Table of Contents

- [Tables](#tables)
- [Frontend Functionality](#frontend-functionality)
- [Backend Endpoints](#backend-endpoints)
- [List all members](#sec:list-members)
  - [Frontend](#sec:frontend-list-members)
  - [Backend](#sec:backend-list-members)
- [Look up member by username](#sec:get-member-by-username)
  - [Frontend](#sec:frontend-get-member-by-username)
  - [Backend](#sec:backend-get-member-by-username)
- [Add a new member](#sec:add-member)
  - [Frontend](#sec:frontend-add-member)
  - [Backend](#sec:backend-add-member)
- [Edit a member](#sec:edit-member)
  - [Frontend](#sec:frontend-edit-member)
  - [Backend](#sec:backend-edit-member)

Some platform features are publicly accessible. We refer to people using SHINE public features as **users** (unauthenticated). 

Features gated by authentication are used by SHINE **members** — users with an account and at least one role assigned in the platform. SHINE **members** are authenticated users with at least one platform role. 

Profile data (`name`, and complementary identity fields) is stored in an identity provider such as Keycloak. SHINE stores a platform member record keyed by `username` **or** `email` and retrieves the remaining profile fields from the IdP when listing or displaying members.

This document uses three access levels:

- **Unauthenticated Users** — no `Authorization` header required.
- **Authenticated Members** — valid `token` (Bearer token); requesting user is a registered SHINE member.
- **Admin** — requesting user holds the `admin` role.

## Tables

- Member records are stored in the [members table](data-structures.md#sec:members).
- Member role assignments are stored in the [role-assignment table](data-structures.md#sec:role-assignment).
- Project–member links are stored in the [membership table](data-structures.md#sec:membership).

## Frontend Functionality

- [Authenticated members can list platform members](#sec:list-members).
- [Authenticated members can look up a member by username](#sec:get-member-by-username).
- [Admins can add a new member to the platform](#sec:add-member).
- [Admins can edit an existing member](#sec:edit-member).

## Backend Endpoints

- [List all members](#sec:backend-list-members).
- [Look up member by username](#sec:backend-get-member-by-username).
- [Add a new member](#sec:backend-add-member).
- [Edit a member](#sec:backend-edit-member).

<a id="sec:list-members"></a>
## List all members

Authenticated member feature.

<a id="sec:frontend-list-members"></a>
### Frontend

Used on the create-project form (`projects/new`) and the admin panel (`admin/`).

- Processing:
  - On form/panel load: call [list members](#sec:backend-list-members).

<a id="sec:backend-list-members"></a>
### Backend

- Endpoint: `GET /members`
- Content-Type: `application/json`
- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user is a registered SHINE member.

- Processing:
  1. Query all member records (platform keys: `id` plus `username` or `email`).
  2. Join with the role-assignment table to resolve `roles[]` for each member.
  3. For each member, query the identity provider (e.g. Keycloak) by `username` or `email` to resolve display profile fields (`name`, and whichever of `username` / `email` is not the stored key).
  4. Return `Member[]` (`id`, `username`, `email`, `name`, `roles[]`).

<a id="sec:get-member-by-username"></a>
## Look up member by username

Authenticated member feature.

<a id="sec:frontend-get-member-by-username"></a>
### Frontend

Used when a `username` must be resolved to a `Member.id` and the full member list is not already available (e.g. typed username on create-project submit).

- Processing:
  - Call [look up member](#sec:backend-get-member-by-username) with the target `username`.

<a id="sec:backend-get-member-by-username"></a>
### Backend

- Endpoint: `GET /members/{username}`
- Content-Type: `application/json`
- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header.
  - `username`: path parameter.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user is a registered SHINE member.

- Processing:
  1. Look up member by `username` (or by `email` if that is the stored lookup key).
  2. Join with the role-assignment table to resolve `roles[]`.
  3. Query the identity provider for profile fields (`name`, complementary identity fields).
  4. Return `Member` (`id`, `username`, `email`, `name`, `roles[]`) or `404`.

<a id="sec:add-member"></a>
## Add a new member

Admin feature.

<a id="sec:frontend-add-member"></a>
### Frontend

- Route: `admin/members/add`
- Task: **add member**: Here an admin adds a new user to the SHINE platform by assigning them one or more roles.
- Type: Create

- Navigation:
  - The admin navigates to the admin panel and clicks `Add member`.
  - If not authenticated, the user is redirected to the identity provider login page.

- Page:
  - Shows a form with:
    - `Username` **or** `Email` (required — exactly one identity lookup key)
    - `Roles` (required, multi-select): `admin`, `semantic_expert`, `domain_expert`.
    - `Projects` (optional, multi-select)
  - Profile fields such as `name` are not collected here; they are resolved from the identity provider after the member is linked.
  - On submission, a loading state is shown.
  - On success, the new member is available for project assignment and review.
  - On error, a descriptive error message is shown inline.

- Processing:
  - On panel load: [list members](#sec:backend-list-members).
  - The [endpoint to add a member](#sec:backend-add-member) is called.
  - On success: [list members](#sec:backend-list-members) again.

<a id="sec:backend-add-member"></a>
### Backend

- Endpoint: `POST /members`
- Content-Type: `application/json` with:

  ```json
  {
    "roles": ["semantic_expert", "domain_expert"],
    "username": "jdoe",
    "projects": ["888e8400-e29b-41d4-a716-446655440001"]
  }
  ```

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header.
  - `username` **or** `email`: exactly one identity-provider lookup key. Non-empty, no whitespace in `username`.
  - `roles`: non-empty list of roles to assign. Each value must be one of `admin`, `semantic_expert`, `domain_expert`.
  - `projects` *(optional)*: project UUIDs to create [membership](data-structures.md#sec:membership) rows for.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user holds the `admin` role.
  2. Assert: exactly one of `username` or `email` is provided and is non-empty / valid.
  3. Assert: the identity provider has a matching user profile for that key.
  4. Assert: at least one valid role is provided.
  5. Assert: none of the `(lookupKey, role)` pairs already exist in the role-assignment table.

- Processing:
  1. Query the identity provider (e.g. Keycloak) by `username` or `email` to confirm the user exists and to retrieve profile fields for the response.
  2. Generate unique member ID.
  3. Create a member record storing the provided lookup key (`username` or `email`).
  4. Insert one role-assignment row per entry in `roles`.
  5. If `projects` is provided, insert [membership](data-structures.md#sec:membership) rows.
  6. Return `201 Created` with `Member` including generated `id` (UUID) and IdP-resolved profile fields.

<a id="sec:edit-member"></a>
## Edit a member

Admin feature.

Profile attributes (`name`, email/username as managed by the IdP) are edited in the identity provider, not in SHINE. This endpoint updates platform-owned fields: roles and the stored lookup key.

<a id="sec:frontend-edit-member"></a>
### Frontend

- Route: `admin/members/{Member.id}/edit`
- Task: **edit member**: Here an admin updates an existing member's identity lookup key and/or role assignments.
- Type: Update

- Navigation:
  - The admin navigates to the admin panel, selects a member, and clicks `Edit`.
  - If not authenticated, the user is redirected to the identity provider login page.

- Page:
  - Shows a pre-filled form with:
    - `Username` **or** `Email` (identity lookup key)
    - `Roles` (required, multi-select): `admin`, `semantic_expert`, `domain_expert`.
    - `Projects` (optional, multi-select)
  - Display-only IdP profile fields (`name`, complementary identity fields) may be shown for context.
  - On submission, a loading state is shown.
  - On success, the updated member is reflected in the admin panel and member picklists.
  - On error, a descriptive error message is shown inline.

- Processing:
  - On form load: call [look up member](#sec:backend-get-member-by-username) (or list members) to pre-fill.
  - The [endpoint to edit a member](#sec:backend-edit-member) is called.

<a id="sec:backend-edit-member"></a>
### Backend

- Endpoint: `PATCH /members/{Member.id}`
- Content-Type: `application/json` with (all fields optional; at least one required):

  ```json
  {
    "username": "jdoe",
    "roles": ["semantic_expert"]
  }
  ```

- Usage: `frontend`

- Input:
  - `token`: access token in the `Authorization: Bearer` header.
  - `Member.id`: UUID of the member to update.
  - `username` or `email`, `roles`: optional fields to update.

- Pre-Condition Checks:
  1. Assert: `token` is valid and the requesting user holds the `admin` role.
  2. Assert: `Member.id` exists.
  3. Assert: at least one updatable field is provided.
  4. If `username` or `email` is provided: assert it is non-empty, valid, not taken by another member, and exists in the identity provider.
  5. If `roles` is provided: assert it is non-empty and each value is a valid role.

- Processing:
  1. If a new lookup key is provided: confirm it in the identity provider, then update the member record.
  2. If `roles` is provided: replace role-assignment rows for this member with the new set.
  3. Return `200 OK` with the updated `Member` (profile fields resolved from the IdP).
