---
name: remix-react-router-route-architecture
description: Implement or refactor Remix and React Router route modules with strict architecture rules. Use when creating route files, loaders, actions, nested route folders, page metadata, and route-scoped UI composition. Apply when business logic must stay outside route modules (services/core), when deferred loader data is preferred for responsiveness, and when component reuse decisions are required across project and route-level components folders.
---

# Remix React Router Route Architecture

## Execution Contract

Treat Remix and React Router route modules as orchestration layers.
Keep business logic outside the route file.
Always set a page title.
Compose route UI from smaller custom components.

## Route Module Rules

For `loader` and `action`:
- Parse and validate incoming data.
- Enforce auth/permission guards.
- Call dedicated functions from `core`, `services`, or equivalent modules.
- Return structured results only.

Do not place business rules directly inside `loader` or `action`.
Do not place large query-building logic directly inside route files.

## Page Metadata Rules

Always define a page title for each route.
Prefer route metadata APIs (`meta`) when available in the project setup.
If the project uses another mechanism for title management, apply the project standard consistently.

## UI Composition Rules

Keep the main route component thin.
Move UI complexity into smaller custom React components.
Store route-specific pieces in a `components` folder tied to the route.

Example target structure:

```text
routes/
  admin.users/
    route.tsx
    components/
      users-table.tsx
      user-filters.tsx
```

Before creating a new component:
1. Check existing shared/project `components` folders.
2. Reuse existing component when possible.
3. Extend existing component if a small change unlocks reuse.
4. Create a new shared component only when cross-route reuse is likely.
5. Keep purely local components inside the route-level `components` folder.

## Data Loading Rules

Prefer deferred loader data for non-critical or slower payloads to improve first render speed.
Render immediately with critical data, then stream or resolve deferred parts.
Use project-standard suspense/await UI patterns for deferred data.

Do not defer data that is required to render safe route guards or core page identity.

## Route Folder Organization Rules

Group thematic route domains into dedicated folders.
For admin surfaces, prefer a dedicated admin route directory with one subfolder per route concern.

Example:

```text
routes/
  admin/
    users/
      route.tsx
      components/
    settings/
      route.tsx
      components/
```

Apply project naming conventions (dot routes, flat files, or folder routes) without mixing styles arbitrarily.

## Implementation Workflow

1. Identify route responsibility and URL contract.
2. Define `loader`/`action` input schema and validation strategy.
3. Extract or create service/core functions for business logic.
4. Wire route module to orchestration only.
5. Add page title metadata.
6. Split main route UI into route-scoped components.
7. Reuse or extend existing components before creating new ones.
8. Apply deferred loading to non-critical slow data.
9. Verify folder placement and thematic route organization.

## Delivery Checklist

- `loader` and `action` contain no direct business logic.
- Data validation is explicit before service calls.
- Page title is defined.
- Main route component is composition-focused, not monolithic.
- Route-level `components` folder is used for local UI pieces.
- Existing components were checked before creating new ones.
- Deferred data strategy is used where it improves perceived performance.
- Thematic route domains (for example `admin`) are grouped in dedicated folders.
