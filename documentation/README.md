# Rent-Ease Documentation

Welcome to the documentation for **Rent-Ease**, a full-stack property rental and booking platform.

## Overview

Rent-Ease connects three types of users:

- **Tenants** (renters)
- **Owners** (property listers)
- **Admins** (platform moderators)

The platform is built using a two-repository architecture: a Next.js (App Router) frontend and an Express.js backend, connected to a MongoDB database.

## Documentation Navigation

| Section                                               | Description                                                                                    |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **[Architecture](./architecture/overview.md)**        | High-level system design, frontend and backend structures, and authentication patterns.        |
| **[Roles & Permissions](./roles/readme.md)**          | The definitive guide to Role-Based Access Control (RBAC), capabilities, and status lifecycles. |
| **[Features](./features/overview.md)**                | End-to-end workflows organized by user role (Public, Tenant, Owner, Admin).                    |
| **[Data Models](./data-models/overview.md)**          | MongoDB collection schemas, relationships, and fields.                                         |
| **[API Reference](./api/overview.md)**                | Endpoints, request/response shapes, and authentication requirements.                           |
| **[Setup & Deployment](./setup/prerequisites.md)**    | How to configure, run, and deploy both repositories.                                           |
| **[Maintenance](./maintenance/writing-standards.md)** | Guidelines for keeping this documentation updated.                                             |

## Quick Links for Developers

- **[Frontend Architecture](./architecture/frontend.md)**
- **[Backend Architecture](./architecture/backend.md)**
- **[Authentication Setup](./features/authentication/auth-workflows.md)**

## Architecture Note

This project is split across two codebases:

1. `rent-ease/` (Next.js frontend)
2. `rent-ease-server/` (Express backend)

This documentation suite lives in the frontend repository but covers the entire system as a single cohesive product.
