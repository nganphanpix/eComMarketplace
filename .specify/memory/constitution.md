# Speckit Monorepo Constitution

## Core Principles

### I. Feature-Driven Development (FDD)
Every feature is developed as a cohesive unit across backend, mobile, web, and admin.  
- Features must be self-contained, independently testable, and documented.  
- Shared logic resides in `/shared` libraries.  
- Feature slices enforce separation of concerns and clean architecture.

### II. Clean Code Practices
Code must be readable, maintainable, and consistent across all applications.  
- Strict TypeScript usage across backend and frontend.  
- TailwindCSS + Shadcn UI for styling consistency.  
- Reusable UI components documented in Storybook.  
- No duplication: shared utilities and types live in `/shared`.

### III. Test-First (NON-NEGOTIABLE)
Testing is mandatory before implementation.  
- Jest + Testing Library for unit and integration tests.  
- Red-Green-Refactor cycle enforced.  
- Coverage thresholds enforced in CI/CD pipelines.  
- Contract tests required for API changes.

### IV. Integration Testing
Integration tests are required for:  
- New library contracts.  
- Contract changes between backend and frontend.  
- Inter-service communication.  
- Shared schemas and data models.  

### V. Observability & Versioning
- Sentry integrated across backend and frontend for error tracking.  
- Structured logging required for backend services.  
- Semantic Release enforces automated versioning and publishing.  
- Conventional Commits required for commit messages.  
- Simplicity first: YAGNI principles guide feature scope.

---

## Technology Stack Requirements
- **Backend**: NestJS + Docker Compose  
- **Mobile**: React Native (Expo)  
- **Web**: Next.js  
- **Admin**: React + Vite  
- **Language**: TypeScript everywhere  
- **State Management**: Axios + Zustand + TanStack Query  
- **Forms**: Zod + React Hook Form  
- **Testing**: Jest + Testing Library  
- **Linting & Formatting**: ESLint + Prettier  
- **Pre-commit Hooks**: Husky + Lint-staged  
- **Commit Standards**: Commitlint + Conventional Commits  
- **Versioning**: Semantic Release  
- **Error Tracking**: Sentry  
- **API Documentation**: Swagger  
- **UI Documentation**: Storybook  
- **Containerization**: Docker  
- **Version Control**: GitHub  
- **CI/CD**: GitHub Actions  

---

## Development Workflow
- **Branching Strategy**:  
  - `main`: stable production-ready code  
  - `develop`: integration branch for new features  
  - `feature/*`: feature-driven branches  
  - `hotfix/*`: urgent fixes  

- **Pull Requests & Reviews**:  
  - Mandatory code reviews before merging.  
  - Automated checks (lint, tests, type-checks) must pass.  
  - Documentation updates required for new features.  

- **Quality Gates**:  
  - Linting, formatting, and commit message validation enforced via CI.  
  - Test coverage thresholds enforced.  
  - Swagger and Storybook must be updated for new APIs/components.  

---

## Governance
- This constitution supersedes all other practices.  
- Amendments require documentation, approval, and a migration plan.  
- All PRs/reviews must verify compliance with this constitution.  
- Complexity must be justified with clear rationale.  
- Runtime development guidance must follow documented best practices.  

**Version**: 1.0.0 | **Ratified**: 2026-01-09 | **Last Amended**: 2026-01-09
