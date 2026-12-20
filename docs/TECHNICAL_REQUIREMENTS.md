# Technical Requirements

## 1. Target stack

Use the following target technologies:

- Frontend: React with TypeScript
- Frontend scaffolding and development: Vite
- Backend: Node.js with TypeScript
- API: REST
- Database: SQLite
- ORM: Prisma

Choose compatible versions based on the current tooling and official documentation available in the environment.

## 2. Project structure

The project should maintain a clear separation between frontend and backend responsibilities.

The agent is expected to investigate and propose an appropriate repository structure before implementation. Do not prescribe a directory tree in advance.

## 3. API behavior

The API must support the operations needed by the user stories:

- Retrieve tasks
- Create tasks
- Update a task
- Change completion status
- Delete a task

Use appropriate HTTP methods and status codes. Validate incoming data on the server. Keep error responses consistent and avoid leaking internal details.

The API contract should be documented in the project once it is established.

## 4. Persistence

- Persist tasks in SQLite.
- Use Prisma for schema and database access.
- Database schema changes must be managed through migrations.
- Do not rely on in-memory persistence for application functionality.
- Provide a documented way to initialize the database in a development environment.

## 5. Frontend behavior

- Use TypeScript.
- Keep UI components and data-access concerns reasonably separated.
- Provide loading, empty, error, and success states where appropriate.
- Avoid duplicating API or validation logic unnecessarily.
- Prefer accessible native controls when suitable.

## 6. Validation

- Validate user input on the client for usability.
- Validate user input on the server for correctness and security.
- Keep validation rules consistent across layers where appropriate.
- Reject blank or whitespace-only titles.

## 7. Testing

The project should include appropriate tests for:

- Validation rules
- API behavior
- Database interactions, where appropriate
- UI behavior and user interactions
- Integration between frontend and backend where practical

Tests should be deterministic and should not depend on an external service.

## 8. Tooling and project commands

Use official framework and tool commands to initialize and generate framework-managed files whenever possible.

The agent must inspect the selected tools' documentation and available commands rather than assume commands or versions.

Document useful development, testing, linting, type-checking, database, and build commands in the project README as they become established.

## 9. Quality constraints

- Keep implementation straightforward and maintainable.
- Avoid unnecessary dependencies.
- Avoid premature abstractions.
- Do not implement out-of-scope product features.
- Use consistent error handling.
- Ensure TypeScript checks pass.
- Ensure the application can be run locally using documented instructions.
