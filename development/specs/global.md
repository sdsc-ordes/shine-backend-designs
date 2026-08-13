# Global Layer

## Table of Contents

- [Tables](#tables)
- [Frontend Functionality](#frontend-functionality)
- [Backend Endpoints](#backend-endpoints)
- [Global search](#sec:global-search)
  - [Frontend](#sec:frontend-global-search)
  - [Backend](#sec:backend-global-search)

Note: the global search layer provides cross-entity keyword search over the full SHINE catalog.
It is an unauthenticated feature available from the landing page. Search covers projects,
partner institutions, and concept codes (source and target codes from all project workbenches).

## Tables

- Searchable entity types are defined in the [Entity table](data-structures.md#sec:entity).
- Concept codes are drawn from all [Workbench](data-structures.md#sec:workbench) rows across all projects.

## Frontend Functionality

- [Users can search across all entities from the landing page](#sec:frontend-global-search).

## Backend Endpoints

- [Search entities by keyword](#sec:backend-global-search).

<a id="sec:global-search"></a>
## Global search

Unauthenticated user feature.

<a id="sec:frontend-global-search"></a>
### Frontend

- Route: `/` (landing page)
- Task: **search SHINE entities**: Here any user can search across projects, partners, and concept codes by entering a keyword in the landing page search bar.
- Type: Read

- Navigation:
  - The user loads the SHINE landing page.
  - The user types a keyword into the search bar.
  - Results update as the user types (debounced).

- Page:
  - Displays a unified search bar at the top of the landing page.
  - While the query is empty:
    - Shows the full project list and full partner list.
    - Concept code results are hidden.
  - While the query is non-empty, three result sections are shown:
    - **Projects**: filtered by project name, data model, vocabulary list, tool list, and partner names.
    - **Partners**: filtered by institution name.
    - **Concept codes**: workbench rows whose `sourceVocabularyId`, `sourceCode`, `sourceName`,
      `targetVocabularyId`, `targetConceptCode`, or `targetConceptName` match the query. Each result
      shows the source concept, target concept, and the originating project name.
  - Results appear inline below the search bar without navigating away.
  - Clicking a project result navigates to `projects/{Project.id}` (UUID from the search result).
  - Clicking a concept result navigates to the workbench of the originating project.

- Processing:
  - The [search endpoint](#sec:backend-global-search) is called with the debounced query string.
  - Retrieve Partner `name` for each Partner UUID in project and search results to display.
  - On success, the three result sections are rendered.
  - On error, an inline error notice is shown and the unfiltered landing state is preserved.

<a id="sec:backend-global-search"></a>
### Backend

- Endpoint: `GET /search`
- Content-Type: `application/json`
- Usage: `frontend`

- Params:
  - `q`: The keyword query string. Must be non-empty (minimum 1 character).

- Input: none.

- Processing:
  1. Normalise `q`: trim whitespace, lowercase.
  2. Search **projects**: match against `name`, `dataModels`, `vocabulary` list, `tool` list, and affiliated `partner` names. Return project cards with `partners[]` (`id`, `name`).
  3. Search **partners**: match against `name`. Return `Partner[]` (`id`, `name`, `logo`).
  4. Search **concept codes**: match against `sourceVocabularyId`, `sourceCode`, `sourceName`, `targetVocabularyId`, `targetConceptCode`, `targetConceptName` across all project workbench rows. Return matching rows with `projectId` and `projectName` appended.
  5. Return a unified result object:

     ```json
     {
       "projects": [...],
       "partners": [...],
       "concepts": [...]
     }
     ```

- Future development: if per-entity pagination becomes necessary (especially for concept
  results), consider splitting this into three endpoints — e.g. `GET /search/projects`,
  `GET /search/partners`, and `GET /search/concepts` — so each entity type can paginate
  independently rather than fitting three result sets into one response.
