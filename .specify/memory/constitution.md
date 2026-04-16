<!--
SYNC IMPACT REPORT
==================
Version Change: [template/unversioned] → 1.0.0
Bump Type: MINOR — Initial constitution authored from blank template (new principles + all sections added)

Modified Principles: None (initial authoring)
Added Sections:
  - I. Security-First
  - II. Service Layer Architecture
  - III. Interface-Abstracted Infrastructure
  - IV. Offline-First, Cloud-Ready
  - V. Spec-Driven Development (SDD)
  - Technology Standards
  - Development Workflow & Quality Gates
  - Governance
Removed Sections: None (template placeholders replaced)

Templates Reviewed:
  - .specify/templates/plan-template.md  ✅ No changes required — Constitution Check gate
                                            defers to this document at runtime
  - .specify/templates/spec-template.md  ✅ No changes required
  - .specify/templates/tasks-template.md ✅ No changes required
  - README.md                            ✅ Architecture Principles already aligned

Deferred TODOs: None
-->

# ContosoDashboard Constitution

## Core Principles

### I. Security-First

All Blazor pages and Razor Pages MUST be protected with `[Authorize]` attributes and the
appropriate role policy. Services MUST enforce authorization checks at the service layer to
prevent Insecure Direct Object Reference (IDOR) and privilege escalation, regardless of what
the UI permits. The role hierarchy (Employee → TeamLead → ProjectManager → Administrator)
MUST be respected at every enforcement point. New features MUST NOT introduce routes, pages,
or service methods that bypass these checks.

**Rationale**: Multiple roles share a single database. UI-only authorization is insufficient;
defense-in-depth across middleware, page attributes, and service layer is required.

### II. Service Layer Architecture

Business logic MUST reside in services that implement a declared interface (e.g.,
`ITaskService`, `IProjectService`). Blazor components and Razor Pages MUST interact with
data exclusively through injected service interfaces; they MUST NOT inject or reference
`ApplicationDbContext` directly. Every new domain area introduced by a feature MUST have a
corresponding service interface registered in `Program.cs`.

**Rationale**: Clean separation ensures IDOR protection at the service boundary, supports
independent testability of business logic, and provides the abstraction point required for
cloud migration.

### III. Interface-Abstracted Infrastructure

All infrastructure dependencies (file storage, external APIs, authentication providers) MUST
be accessed through interfaces. The concrete implementation registered in `Program.cs`
determines whether a local/offline or cloud/production backend is active. Swapping
implementations MUST require no changes to consuming services or Blazor components — only
the registration in `Program.cs` changes.

**Rationale**: The application is a training tool today and a production migration candidate
tomorrow. The `IFileStorageService` pattern (local filesystem → Azure Blob Storage) exemplifies
this principle. Every infrastructure interface MUST document its intended production equivalent.

### IV. Offline-First, Cloud-Ready

The application MUST function fully without any external service dependency at runtime (no
internet, no Azure, no third-party API calls required). Every feature plan MUST include a
"Production Migration Path" section describing how local implementations map to cloud services.
Connection strings, storage paths, and auth provider settings MUST be configurable via
`appsettings.json` without code changes.

**Rationale**: Offline operation maximizes training availability (classroom environments without
reliable internet). The architecture MUST NOT be a dead end — every design decision should have
a clear path to a production-grade equivalent.

### V. Spec-Driven Development (SDD)

Every feature of meaningful scope MUST follow the full SDD cycle:
`speckit.specify` → `speckit.plan` → `speckit.tasks` → `speckit.implement`. Skipping phases
is prohibited. Each user story in a spec MUST be independently testable and deliverable as an
MVP increment. The Constitution Check gate in each `plan.md` MUST be verified and passed before
implementation tasks are executed.

**Rationale**: SDD is the primary learning objective of this training project. Consistent
enforcement of the process is itself a project requirement, not optional practice.

## Technology Standards

The following choices are fixed for all ContosoDashboard features. Deviations require a
constitution amendment.

- **Framework**: ASP.NET Core 8.0, Blazor Server
- **Language**: C# with `<Nullable>enable</Nullable>` and implicit usings enabled
- **Database**: SQL Server LocalDB (development); Entity Framework Core 8 via
  `ApplicationDbContext`; `EnsureCreated()` for training, EF migrations for production
- **Authentication**: Cookie-based mock auth (training); production path is Microsoft Entra ID
  via `Microsoft.Identity.Web`
- **UI**: Bootstrap 5.3 and Bootstrap Icons; no additional CSS frameworks or component libraries
- **Authorization**: Claims-based RBAC; policies MUST be declared in `Program.cs` using the
  four defined roles: `Employee`, `TeamLead`, `ProjectManager`, `Administrator`
- **Data Access**: All persistence MUST use LINQ/EF Core; raw SQL requires written justification
  in the feature plan and MUST be reviewed before implementation

## Development Workflow & Quality Gates

- All feature work MUST be developed on a dedicated feature branch created by
  `speckit.git.feature` before specification begins
- `spec.md` MUST be reviewed and approved before `plan.md` generation
- `plan.md` MUST pass the Constitution Check gate before implementation tasks execute
- Each phase in `tasks.md` MUST be verified complete before advancing to the next phase
- `speckit.analyze` SHOULD be run after `tasks.md` generation to verify cross-artifact
  consistency
- Commits MUST be made at SDD phase boundaries via `speckit.git.commit`

## Governance

This constitution supersedes all other practices for ContosoDashboard development. All feature
specifications, implementation plans, and task lists MUST be validated against these principles.

**Amendments**: Any change to a principle requires: (1) documented justification for why the
change is necessary, (2) a version bump following semantic versioning rules (MAJOR for removals
or redefinitions, MINOR for additions, PATCH for clarifications), (3) propagation of changes
to all affected templates, (4) a `speckit.git.commit` recording the amendment with the new
version in the commit message.

**Compliance Review**: The Constitution Check section of each `plan.md` serves as the
per-feature compliance gate. Reviewers MUST confirm all five principles are addressed before
a plan is approved.

**Version**: 1.0.0 | **Ratified**: 2026-04-15 | **Last Amended**: 2026-04-15
