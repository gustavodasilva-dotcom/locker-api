# locker-api

Backend API for a cloud-style file storage service.

The application provides user authentication, file upload and download, file metadata management, versioning, signed download URLs, sharing links, and access control. File metadata is stored in PostgreSQL, while binary content is stored in MinIO or another S3-compatible object storage service.

## Tech Stack

- Java 21
- Spring Boot
- PostgreSQL
- MinIO/S3-compatible object storage
- JWT authentication
- Docker Compose
- Testcontainers
