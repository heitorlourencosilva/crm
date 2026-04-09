# CRM Client Management System Constitution

## Core Principles

### I. Domain-Driven Design (DDD) Approach
Model the business domain explicitly with bounded contexts, entities, value objects, and aggregates. The CRM must reflect real-world concepts: Clients, Groups, Systems, Service Records, and Knowledge Base. Maintain a rich domain model that encapsulates business rules and behaviors, separating concerns between the WebAPI (.NET 10/EF Core) and client (React/TypeScript) layers.

### II. Test-Driven Development (TDD) Mandatory
Write tests before implementation: unit tests for domain logic and services, integration tests for API endpoints and database interactions, and component tests for React UI. Follow the Red-Green-Refactor cycle strictly. No feature is considered complete without failing tests that pass after implementation. Test coverage must validate both happy paths and edge cases.

### III. SOLID Principles & Clean Code
Apply Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion principles in all code. Write clean, readable code with meaningful names, small functions, and minimal nesting. Eliminate code duplication through abstraction and reuse. Enforce consistent formatting and linting standards across both backend and frontend.

### IV. Technology Stack Standards
Backend: .NET 10 with Entity Framework Core for PostgreSQL access, JWT for authentication, RESTful API design. Frontend: React with TypeScript, Vite for bundling, Tailwind CSS for styling. Enforce type safety, proper error handling, and separation of concerns. Use environment-specific configurations and secure secret management. **All documentation, code comments, and user interface text must be in Portuguese (pt-br).**

### V. Component Reusability & Minimalism
Create few, highly reusable components following atomic design principles. Maximize reuse of UI components, styles, and utility functions. Prefer composition over inheritance. Maintain a consistent design system with Tailwind utility classes. Avoid over-engineering; implement only what is necessary to satisfy current requirements (YAGNI).

### VI. Small, Testable Tasks
Break work into small, focused tasks that are independently testable and reviewable. Each task should represent a complete, vertical slice of functionality that can be developed, tested, and reviewed in isolation. This enables faster feedback cycles, easier code reviews, and more frequent integration points.

## Technical Standards and Stack
All development must adhere to the specified technology stack: 
- Backend: .NET 10, EF Core, PostgreSQL, JWT authentication
- Frontend: React, TypeScript, Vite, Tailwind CSS
- API contracts must be versioned and backward-compatible
- Database migrations must be managed through EF Core
- Error handling must be centralized and consistent
- Logging must follow structured formats for observability
- Security practices must include input validation, authentication, and authorization
- All documentation, code comments, and user interface text must be in Portuguese (pt-br)

## Development Workflow and Quality Gates
1. Feature branches must be created from main for all work
2. Pull requests require automated test passes and at least one approval
3. Code must comply with linting rules before merging
4. TDD is non-negotiable: tests must be written and approved before implementation
5. Integration tests must cover service boundaries and database interactions
6. Deployment requires successful build, test execution, and staging validation
7. Documentation must accompany significant architectural decisions
8. Tasks must be small, focused, and independently testable to facilitate easy review

## Governance
This constitution supersedes all other practices and guidelines within the project. Amendments require:
- Clear documentation of proposed changes
- Rationale explaining the necessity and impact
- Migration plan for existing code if applicable
- Approval through pull request review process
- Version bump according to semantic versioning principles
All pull requests and reviews must verify compliance with these principles. Complexity must be justified with clear business or technical value. Refer to runtime development guidance for implementation specifics.

**Version**: 1.1.0 | **Ratified**: 2026-04-09 | **Last Amended**: 2026-04-09
