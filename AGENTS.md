# Agent Instructions

## Project Overview

This project is a backend API for a cloud-style file storage service. Treat it as a production-oriented Java 21 and Spring Boot application that uses PostgreSQL for metadata, MinIO/S3-compatible storage for file contents, JWT authentication, signed URLs, Docker Compose, and integration tests with Testcontainers.

The expected backend scope includes:

- User accounts and authentication
- File upload
- File download
- File listing
- File deletion
- File rename
- Folders or tags
- File metadata stored in PostgreSQL
- Binary content stored in MinIO
- Signed download URLs
- File versioning
- Sharing links
- Access control
- Integration tests with Testcontainers

## Language

Write the entire application in English. This applies to:

- Package names
- Class names
- Method names
- Domain concepts
- Repository names
- DTO names
- Database naming decisions
- Exception messages
- Validation messages
- Logs
- Test names
- Comments and documentation

Do not mix Portuguese and English in source code or user-facing API responses.

## Architecture

Keep the architecture simple and explicit. Prefer this package structure unless a feature clearly needs an additional package:

- `controller`
- `service`
- `repository`
- `domain`

Additional folders may be introduced when they make the code clearer, such as `dto`, `config`, `exception`, or `security`.

Prefer straightforward Spring Boot conventions over premature abstractions. Do not introduce complex layered, hexagonal, CQRS, event-driven, or framework-heavy architecture unless the codebase clearly needs it.

## Domain Modeling

Use rich domain models for core business concepts. Domain entities should expose methods that represent meaningful state changes instead of letting services freely mutate entity fields.

For example:

- Renaming a file should call a method on the file entity.
- Creating a new file version should call a method on the file entity.
- Changing access or sharing state should go through domain behavior when it belongs to the entity.

Services should orchestrate use cases, transactions, repositories, storage clients, authentication context, and cross-entity coordination. They should not become the place where all business rules are hidden in procedural code.

Avoid anemic domain models for important concepts like users, stored files, file versions, folders/tags, sharing links, and access rules.

## Bounded Contexts

The application can begin with a small number of practical bounded contexts, such as:

- User
- File
- Access Control

Do not force domain events where they do not add clear value. Prefer simple transactional use cases first.

If domain events are introduced later, they should represent real business facts and solve a concrete need, such as audit, notification, asynchronous processing, or cross-context coordination.

## Persistence and Storage

Store file metadata in PostgreSQL. Store binary file content in MinIO or another S3-compatible object store.

Keep database entities and object storage concerns cleanly separated. PostgreSQL should not store binary file payloads except for very small test fixtures if absolutely necessary.

Repositories should be responsible for persistence access only. They should not contain business rules or object storage operations.

## Security

Authentication should be based on JWT. Authorization and access control should be explicit in service-level use cases and domain behavior where appropriate.

Signed URLs should be treated as controlled access grants. Their expiration, ownership, and permissions should be modeled deliberately.

Never assume that possession of a file identifier is enough to access a file.

## Testing

Use integration tests with Testcontainers for infrastructure-backed behavior such as PostgreSQL and MinIO interactions.

Use-case unit tests are required. They should verify service-level orchestration, business decisions, validation, authorization checks, repository interactions, and storage boundaries without requiring real infrastructure.

Prefer integration tests that verify real use cases through services or controllers over tests that only exercise isolated implementation details. Unit tests are also required for domain behavior and validation rules.

Tests should be written in English and named after the behavior they verify.

## Coding Guidelines

- Use Java 21 language features where they improve clarity.
- Follow Spring Boot conventions unless there is a strong reason not to.
- Keep exception messages clear, specific, and in English.
- Keep DTOs separate from domain entities.
- Do not expose internal persistence details in API contracts.
- Do not put business rules in controllers.
- Use dependency injection. A class should not create instances of collaborators it depends on; receive them through constructors or Spring configuration.
- Do not make fields publicly mutable.
- Prefer explicit validation over implicit assumptions.
- Keep methods small enough to read, but avoid unnecessary abstraction.
- Add comments only when they explain non-obvious business or technical decisions.

## Change Discipline

Before making changes, read the surrounding code and follow the existing style when it is reasonable. Keep changes scoped to the requested behavior.

When adding a feature, consider the full use case path:

- API contract
- Request validation
- Service orchestration
- Domain behavior
- Persistence
- Object storage
- Security and access control
- Tests

Do not silently change unrelated behavior or reformat unrelated files.
