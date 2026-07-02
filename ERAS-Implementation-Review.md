# ERAS Implementation Review
## Complete Feature & Baseline Analysis

**Project**: Early Risk Assistance Solution (ERAS)  
**Date**: April 17, 2026 · **Last updated**: June 30, 2026 (Evaluation Import refactor)  
**Review Scope**: Full-Stack Implementation Analysis

> **Update — Evaluation Import (Cosmic Latte) refactor (Fases 0–5).** The synchronous, blocking
> import flow was rearchitected into an **asynchronous, per-student background pipeline** with
> **extraction + confirmation phases**, progress polling, and selective retry. See the dedicated
> technical reference **[IMPORT_EVALUATIONS_REFACTOR.md](IMPORT_EVALUATIONS_REFACTOR.md)**.
> Sections touched below: [Recent Changes](#0-recent-changes--evaluation-import-refactor),
> Core Entities, Backend Feature 16, Frontend Import module, Data Flow §5, Infrastructure.

---

## TABLE OF CONTENTS
0. [Recent Changes — Evaluation Import Refactor](#0-recent-changes--evaluation-import-refactor)
1. [Project Overview](#project-overview)
2. [Architecture Baselines](#architecture-baselines)
3. [Core Entities & Domain Model](#core-entities--domain-model)
4. [Backend Features (API Endpoints)](#backend-features-api-endpoints)
5. [Frontend Features (UI Modules)](#frontend-features-ui-modules)
6. [Infrastructure & DevOps](#infrastructure--devops)
7. [Data Flow & Integration Points](#data-flow--integration-points)
8. [Feature Matrix & Status](#feature-matrix--status)

---

## 0. RECENT CHANGES — EVALUATION IMPORT REFACTOR

The **evaluation import from Cosmic Latte** was rebuilt end-to-end. Full technical reference:
**[IMPORT_EVALUATIONS_REFACTOR.md](IMPORT_EVALUATIONS_REFACTOR.md)**.

| Before | After |
|--------|-------|
| `GET polls` extracted **all** answers synchronously (~11 s, ~2.3 MB); UI blocked | Extraction runs in a **background job** with **live progress** (polling) |
| "Save" **re-sent** the whole payload (caused `413`) | "Confirm" sends **only selected item IDs**; server persists from already-extracted data |
| One **all-or-nothing** transaction → orphaned data on failure | **One transaction per student** → isolated, **retryable** failures |
| Full table scans, triple `O(n³)` loop, `SaveChanges` per item | Filtered queries, `O(n)` lookups, **set-based** updates (`ExecuteUpdateAsync`) |
| 533-line orchestrator with mutable state | Orchestrator split into collaborators + explicit `ImportContext` |

**New building blocks (backend):** `ImportJob` / `ImportJobItem` entities (state machine), an
in-process queue (`Channel<int>`) + `ImportQueueBackgroundService`, `ImportJobService`
(extract / confirm / status / items / retry), `IUnitOfWork` (ambient transaction), the split
importers (`PollStructureImporter` / `StudentImporter` / `PollInstanceImporter`), and
`CosmicLatteAPIService.ExtractRespondentsAsync` (incremental, bounded-parallel).

**New building blocks (frontend):** unified `ImportStatusComponent` (phases: Extracting → Ready →
Importing) with `mat-progress-bar`, selection + confirm, retry; `import-job.model.ts`;
`CosmicLatteService.startExtraction/confirmImport/getImportStatus/getImportItems/retryImportItems`.

**Job lifecycle:** `Extracting → Ready → Importing → Completed | PartiallyCompleted | Failed`.
**Item lifecycle:** `Extracting → Extracted → (Skipped | Queued) → Running → Completed | Failed`.

**Migrations added (hand-written to avoid pre-existing `poll_instances` drift):**
`AddAnswersHashToPollInstance`, `AddImportJobs`, `AddImportJobItems`, `AddExtractionFields`.

---

## PROJECT OVERVIEW

### Purpose
ERAS is a web-based risk assessment and early intervention system designed for Jala University to identify students at risk and provide targeted support services.

### Technology Stack

#### Backend
- **Framework**: ASP.NET 8.0
- **Architecture**: Onion Architecture (Clean Architecture)
- **ORM**: Entity Framework Core
- **Database**: PostgreSQL
- **Authentication**: Keycloak (OAuth2/OpenID Connect)
- **Messaging**: MediatR (CQRS Pattern)
- **Logging**: Serilog
- **Testing**: xUnit
- **API Documentation**: Swagger/OpenAPI

#### Frontend
- **Framework**: Angular 19
- **Component Library**: Angular Material
- **State Management**: NgRx Signals
- **HTTP Client**: Angular HttpClient
- **Authentication**: Keycloak Angular
- **Charts**: ApexCharts (ng-apexcharts)
- **PDF Export**: jsPDF + html2canvas-pro
- **Testing**: Karma
- **Code Quality**: ESLint, Prettier

#### Infrastructure & DevOps
- **Containerization**: Docker
- **Orchestration**: Docker Compose
- **Authentication Service**: Keycloak (port 18080)
- **Database Service**: PostgreSQL (port 5432)
- **Reverse Proxy**: Nginx
- **Backend Port**: 8080
- **Frontend Port**: 4200

---

## ARCHITECTURE BASELINES

### Backend Architecture (Onion/Clean Architecture)

```mermaid
flowchart TD
    API["Eras.Api — Presentation<br/>Controllers · Filters · Middleware · Program.cs"]
    APP["Eras.Application<br/>Features (CQRS) · DTOs · Mappers · Services · Contracts"]
    DOM["Eras.Domain<br/>Entities · Common · Constants"]
    INF["Eras.Infrastructure<br/>Persistence (EF/PostgreSQL) · External · Cryptography"]
    ERR["Eras.Error — cross-cutting<br/>Business · Critical exceptions"]

    API --> APP
    APP --> DOM
    INF --> APP
    INF --> DOM
    API -.-> ERR
    APP -.-> ERR
    INF -.-> ERR
```
> Dependencias apuntan hacia el dominio (Onion). Línea punteada = uso transversal de `Eras.Error`.

### Communication Pattern: CQRS via MediatR
- **Commands**: State-changing operations (Create, Update, Delete)
- **Queries**: Read-only operations (GetAll, GetById)
- **Handlers**: Business logic implementation
- **Response Pattern**: `CreateCommandResponse<T>` & `BaseResponse`

### Frontend Structure (Smart/Dumb Components)

```mermaid
flowchart TD
    APP["app/"]
    CORE["core/<br/>auth · models · services · interceptors · components · utilities"]
    MOD["modules/ (feature modules)<br/>home · imports · lists · reports<br/>risk-students · settings · student-monitoring · supports-referrals"]
    SH["shared/<br/>components · directives · pipes"]
    ENV["environments/"]
    STY["styles/"]

    APP --> CORE
    APP --> MOD
    APP --> SH
    APP --> ENV
    APP --> STY
```

### Security Baselines
- **Authentication**: Keycloak OAuth2/OpenID Connect
- **Authorization**: JWT Tokens with Bearer scheme
- **API Security**: 
  - Swagger authorization scheme configured
  - Controllers marked with `[Authorize]` attribute
  - CORS policy enabled
- **Data Encryption**: 
  - Encryption key & IV configured in appsettings
  - Used for sensitive data at rest
- **Input Sanitization**: XSS prevention measures in frontend

---

## CORE ENTITIES & DOMAIN MODEL

### Primary Domain Entities (20 Total)

| Entity | Purpose | Key Attributes |
|--------|---------|-----------------|
| **Student** | Core subject of monitoring | Id, Cohort, Demographics |
| **StudentDetail** | Extended student information | StudentId, DetailedInfo |
| **Cohort** | Group of students | Name, AcademicYear, Students |
| **Poll** | Assessment questionnaire | UUID, Name, Variables, Components |
| **PollInstance** | Specific poll execution | PollId, StartDate, EndDate, Status |
| **Answer** | Response to poll question | StudentId, VariableId, Value |
| **StudentAnswer** | Join table | StudentId, AnswerId |
| **Variable** | Poll question/item | Component, VariableType, PollId |
| **Component** | Assessment category | Name (Risk categories) |
| **ComponentsAvg** | Aggregated metrics | ComponentId, Average |
| **Evaluation** | Student risk evaluation | Name, Status, Criteria |
| **EvaluationConstants** | Evaluation thresholds | Threshold values |
| **JUIntervention** | Support intervention | Type, StudentId, Status |
| **JURemission** | Academic remission | StudentId, Type, Status |
| **JURemissionsConstants** | Remission rules | Rule definitions |
| **JUService** | University service | Name, Description |
| **Professional** | Support staff | Name, Role, Department |
| **ServiceProviders** | Service provider org | Name, ContactInfo |
| **Configurations** | System settings | Key, Value pairs |
| **HeatMap** (Computed) | Risk visualization | Grid-based risk data |
| **ImportJob** *(new)* | Async evaluation-import job | EvaluationId, Status, Total/Processed/ExtractedCount, EvaluationSetName, ConfigurationId, StartDate, EndDate |
| **ImportJobItem** *(new)* | Per-student unit of an import | ImportJobId, StudentEmail/Name/Cohort, Status, RetryCount, IsAlreadyImported, PollPayload (jsonb) |

> **Also:** `PollInstance` gained a persisted, indexed `answers_hash` (dedup by SHA-256 without
> loading all instances in memory). `ImportJob 1─N ImportJobItem`.

### Entity Relationships
```mermaid
erDiagram
    Cohort ||--o{ Student : has
    Cohort ||--o{ Poll : has
    Student ||--o{ StudentDetail : has
    Student ||--o{ StudentAnswer : has
    Student ||--o{ JUIntervention : has
    Student ||--o{ JURemission : has
    Poll ||--o{ Variable : contains
    Poll ||--o{ PollInstance : has
    Component ||--o{ Variable : groups
    Variable ||--o{ Answer : has
    Evaluation ||--o{ Poll : links
    Professional ||--o{ JUService : provides
    ServiceProviders ||--o{ JUService : offers
```

### Key Constants & Enums
- **CommandEnums**: CommandResultStatus (Success, AlreadyExists, etc.)
- **JURemissionsConstants**: Remission types and rules
- **EvaluationConstants**: Risk calculation thresholds

---

## BACKEND FEATURES (API ENDPOINTS)

### 1. **Students Management** 
**Controller**: `StudentsController`

#### Endpoints:
- **POST** `/api/v1/students` - Bulk import students from CSV
  - Request: `StudentImportDto[]`
  - Response: Success status & imported count
  - Creates: Student records + StudentDetail records

- **GET** `/api/v1/students` - Paginated student list
  - Query params: `Pagination` (pageNumber, pageSize)
  - Response: `PagedResult<GetAllStudentsQueryResponse>`

- **GET** `/api/v1/students/{Id}` - Student details
  - Response: `CreateCommandResponse<Student>`
  - Includes: Student + StudentDetail information

- **GET** `/api/v1/students/poll/{Uuid}` - Students by poll
  - Query: `Pagination`, `pollUuid`, `days`
  - Response: Risk-ranked student list for specific poll

- **GET** `/api/v1/students/poll/{Uuid}/average` - Average risk by poll
  - Query: `Pagination`, `pollUuid`, `days`
  - Response: Cohort-level aggregated metrics

**Feature Status**: ✅ **IMPLEMENTED**

---

### 2. **Polls & Assessment Questionnaires**
**Controller**: `PollsController`

#### Endpoints:
- **GET** `/api/v1/polls` - List all polls
  - Optional filters: `cohortId`, `studentId`
  - Response: Poll list with metadata

- **GET** `/api/v1/polls/{Id}` - Poll variables by cohort
  - Query: `cohortId`
  - Response: Variables linked to specific poll+cohort

- **GET** `/api/v1/polls/{Uuid}/variables` - Variables by component
  - Query: `component[]`, `lastVersion`
  - Response: Variables filtered by component and version

**Feature Status**: ✅ **IMPLEMENTED** (Read-only in current API)

---

### 3. **Poll Instances & Executions**
**Controller**: `PollInstancesController` (References found in code)

#### Commands:
- **CreatePollInstanceCommandHandler**: Create new poll instance
- **UpdatePollInstanceByIdCommandHandler**: Update poll instance status/dates

#### Queries:
- Get poll instances by poll
- Get active poll instances

**Feature Status**: ✅ **IMPLEMENTED** (Backend only)

---

### 4. **Answers & Poll Responses**
**Controllers**: `PollInstancesController`, Embedded in `StudentsController`

#### Commands:
- **CreateAnswerCommand**: Single answer submission
- **CreateAnswerListCommand**: Bulk answers from poll responses
  - Handles integration with CosmicLatte (External API)

#### Queries:
- **GetAnswersQuery**: Retrieve stored responses
- **GetAnswersByStudentAndPoll**: Specific student responses

**Feature Status**: ✅ **IMPLEMENTED** (Backend + Frontend forms)

---

### 5. **Evaluations & Risk Assessment**
**Controller**: `EvaluationsController`

#### Endpoints:
- **POST** `/api/v1/evaluations/{ParentId}` - Create evaluation
  - Body: `EvaluationDTO` (Name, Status, Criteria)
  - Response: Created evaluation with Id

- **GET** `/api/v1/evaluations` - Paginated evaluation list
  - Response: `PagedResult<Evaluation>`

- **GET** `/api/v1/evaluations/{Id}` - Evaluation details & summary
  - Response: Includes calculation summary

- **PUT** `/api/v1/evaluations/{Id}` - Update evaluation
  - Body: `EvaluationDTO`
  - Returns: Success status

- **DELETE** `/api/v1/evaluations/{Id}` - Delete evaluation
  - Returns: Deletion status

#### Calculation View:
- **vErasCalculationByPoll** (SQL View): Pre-computed risk calculations
  - Aggregates scores by poll, student, component
  - Used for dashboard & reports

**Feature Status**: ✅ **IMPLEMENTED** (CRUD + Calculations)

---

### 6. **Cohorts Management**
**Controller**: `CohortsController` (References found)

#### Commands:
- **CreateCohortCommand**: Create student cohort (semester/year grouping)

#### Queries:
- **GetCohortStudentsRiskByPoll**: Students in cohort with risk scores
- **GetCohortTopRiskStudents**: Top N risk students in cohort
- **GetCohortTopRiskStudentsByComponent**: Risk breakdown by component

**Feature Status**: ✅ **IMPLEMENTED**

---

### 7. **Students Risk Ranking & HeatMaps**
**Controller**: `HeatMapController` (References found)

#### Features:
- **HeatMapEntity**: Risk grid visualization data
- Query handlers for risk matrix generation
- Component-based risk analysis

**Feature Status**: ✅ **IMPLEMENTED** (Backend computed)

---

### 8. **Reports & Analytics**
**Controller**: `ReportsController`

#### Capabilities:
- Aggregated risk statistics
- Poll response summaries
- Student progression tracking
- Cohort-level metrics

**Feature Status**: ✅ **IMPLEMENTED** (Backend queries available)

---

### 9. **JU Interventions**
**Controller**: `JUInterventionsController`

#### Commands:
- **CreateInterventionCommand**: Record intervention for at-risk student
  - Links: Student + Intervention Type
  - Validates: Student existence & intervention type

#### Data Model:
- `JUIntervention` entity: Type, DateCreated, Status
- Links to: Student, Professional, Service

**Feature Status**: ✅ **IMPLEMENTED**

---

### 10. **JU Professional Services**
**Controller**: `JUProfessionalController`

#### Entities:
- `Professional`: Staff member record
- `JUService`: Service offered (Counseling, Academic Support, etc.)
- `ServiceProviders`: Organization providing services

#### Operations:
- CRUD operations on professional records
- Service type management
- Provider registration

**Feature Status**: ✅ **IMPLEMENTED**

---

### 11. **JU Remissions (Academic Relief)**
**Controller**: `JURemissionsController`

#### Features:
- **CreateRemissionCommand**: Record academic relief decision
- **JURemissionsConstants**: Rule definitions
- Audit trail: CreatedBy, CreatedDate, etc.

#### Use Cases:
- Record when student gets course remission
- Track remission approvals
- Generate remission reports

**Feature Status**: ✅ **IMPLEMENTED**

---

### 12. **Service Providers & External Organizations**
**Controller**: `ServiceProvidersController`

#### Commands:
- **CreateServiceProviderCommand**: Register new provider org

#### Data:
- Organization details
- Contact information
- Services offered

**Feature Status**: ✅ **IMPLEMENTED**

---

### 13. **Components (Risk Categories)**
**Controller**: `ConfigurationsController` (Component management)

#### Commands:
- **CreateComponentCommand**: Define assessment component
  - Examples: Academic, Social, Mental Health, Financial

#### Queries:
- List components
- Component details

**Feature Status**: ✅ **IMPLEMENTED**

---

### 14. **Variables (Assessment Items)**
**Controller**: `PollsController` (Variable retrieval)

#### Features:
- Define individual assessment questions
- Link to components
- Version control support
- Language/translation support

#### Queries:
- **GetVariablesByPollUuidAndComponent**: Filter by component
- Version history tracking

**Feature Status**: ✅ **IMPLEMENTED**

---

### 15. **System Configurations**
**Controller**: `ConfigurationsController`

#### Commands:
- **CreateConfigurationCommand**: Set system parameters
  - Key-Value pairs
  - Used for thresholds, toggles, settings

#### Endpoints:
- Create/Read configurations
- Update system settings

**Feature Status**: ✅ **IMPLEMENTED**

---

### 16. **External Integration — Cosmic Latte (Async Evaluation Import)** 🔄 *Refactored*
**Controller**: `CosmicLatteController` · **Reference**: [IMPORT_EVALUATIONS_REFACTOR.md](IMPORT_EVALUATIONS_REFACTOR.md)

The evaluation import is an **asynchronous, per-student background pipeline** with two phases
(extraction from Cosmic Latte, then confirmed persistence). The client never blocks; it polls.

#### Endpoints (`/api/v1/cosmic-latte`)
- **POST** `imports/extract` — start background extraction → `202 { importJobId, status:"Extracting" }`
  - Body: `{ evaluationSetName, configurationId, startDate, endDate, evaluationId }`
- **GET** `imports/{id}` — job status (`status`, `totalCount`, `processedCount`, `extractedCount`)
- **GET** `imports/{id}/items` — per-student status (incl. `isAlreadyImported`)
- **POST** `imports/{id}/confirm` — body `{ itemIds }`; selected → import, rest → `Skipped` → `202`
- **POST** `imports/{id}/retry` — body `{ itemIds }`; re-queue failed items → `202`
- **GET** `polls`, `polls/names`, `health`; **POST** `polls/{evaluationId}` — *legacy* (kept, unused by new FE)

#### Processing
- `ImportJobService` creates the `ImportJob` and enqueues its id; `ImportQueueBackgroundService`
  (a `BackgroundService` over `Channel<int>`) advances the job by phase.
- **Extraction:** `CosmicLatteAPIService.ExtractRespondentsAsync` fetches respondent detail (identity +
  answers) with **bounded parallelism** and a **serialized persistence callback**, creating
  `ImportJobItem`s incrementally.
- **Import:** `PollOrchestratorService.SetupImportStructureAsync` (once) + `ProcessStudentAsync`
  (**one transaction per student** via `IUnitOfWork`), persisting student + poll instance + answers
  from the stored payload. Duplicate detection uses the persisted `answers_hash`.
- Encrypted Cosmic Latte config (Key & IV) resolved by `ConfigurationId`.

**Feature Status**: ✅ **IMPLEMENTED** (async job, progress polling, selective confirm & retry)

---

### 17. **Authentication & Authorization**
**Controller**: `AuthControllers`

#### Features:
- Keycloak integration (OAuth2/OpenID Connect)
- JWT token validation
- Role-based access control (RBAC)
- Bearer token scheme in Swagger

**Feature Status**: ✅ **IMPLEMENTED**

---

### 18. **Data Migration & Database Setup**
**Program.cs Startup Logic**:
- Automatic EF Core migrations on startup
- SQL view creation for `vErasCalculationByPoll`
- Database initialization with seed data

**Feature Status**: ✅ **IMPLEMENTED**

---

### 19. **Error Handling & Logging**
**Infrastructure**:
- **ErrorFilter**: Global exception handling
- **Serilog**: Structured logging (Console + File)
- **Custom Exceptions**: Business, Critical layers
- **Response Wrapping**: `CreateCommandResponse<T>`, `BaseResponse`

**Feature Status**: ✅ **IMPLEMENTED**

---

### 20. **Pagination & Query Optimization**
**Utilities**:
- `Pagination` class: pageNumber, pageSize, sorting
- `PagedResult<T>`: Results + metadata
- Database views for pre-computed aggregations

**Feature Status**: ✅ **IMPLEMENTED**

---

## FRONTEND FEATURES (UI MODULES)

### 1. **Home / Dashboard Module**
**Path**: `src/app/modules/home/`

#### Features:
- Welcome/landing page
- Quick stats overview
- Recent activity summary
- Navigation hub

**Status**: ✅ **IMPLEMENTED**

---

### 2. **Imports Module** (Student CSV + Evaluation Import)
**Path**: `src/app/modules/imports/`

This module now hosts **two distinct import flows**:

#### 2a. Student CSV import (unchanged)
- **ImportStudentsComponent** / **ImportPreviewStudentsComponent**: CSV upload, preview, bulk create.
- CSV validation (`CsvCheckerService`), error handling & rollback.

#### 2b. Evaluation import from Cosmic Latte 🔄 *Refactored — unified async view*
- **ImportStatusComponent** (`.../import-status/`): single view for the whole lifecycle.
  - **Extracting**: `mat-progress-bar` + live "extracted N" count as respondents appear.
  - **Ready**: select respondents (pre-deselects already-imported/invalid) → **Import selected**.
  - **Importing/terminal**: per-student status; **Retry selected** for failed items.
  - Polling only during active phases (`timer + switchMap + takeWhile`); non-blocking / navigable.
- **ImportStatusBadgeComponent**: state badge; reuses the shared **TableWithActionsComponent** grid.
- Trigger: `EvaluationProcessListComponent.goToImport` → `startExtraction` → navigate to
  `evaluation-process/import-status/:importJobId`.
- **Removed (legacy)**: synchronous `import-preview` / `import-answers-preview` components + route.

**Status**: ✅ **IMPLEMENTED**

---

### 3. **Student Monitoring Module**
**Path**: `src/app/modules/student-monitoring/`

#### Components:
- **StudentMonitoringCohortsComponent**: Cohort selection & listing
- **StudentMonitoringPollsComponent**: Active polls for cohort
- **StudentMonitoringDetailsComponent**: Individual student detailed view

#### Features:
- Student search & filtering
- Poll assignment tracking
- Risk score visualization
- Historical data review
- Student details editor

**Status**: ✅ **IMPLEMENTED** (Core features)

---

### 4. **Risk Students Module**
**Path**: `src/app/modules/risk-students/`

#### Features:
- **RiskStudentsComponent**: List at-risk students ranked by severity
- Risk level indicators (High, Medium, Low)
- Drill-down to intervention options
- Cohort filtering

#### Data Visualization:
- Risk ranking tables
- Color-coded severity levels
- Export to PDF

**Status**: ✅ **IMPLEMENTED**

---

### 5. **Reports Module**
**Path**: `src/app/modules/reports/`

#### Components:
- **SummaryChartsComponent**: Overall system metrics (dashboards)
- **PollsAnsweredComponent**: Completion rates & submission stats
- **DynamicChartsComponent**: Custom filtered reporting

#### Chart Types (ApexCharts):
- Bar charts (risk distribution)
- Pie charts (completion rates)
- Time-series (trends)
- Area charts (aggregations)

#### Export Functionality:
- PDF generation (jsPDF + html2canvas-pro)
- Chart export as image

**Status**: ✅ **IMPLEMENTED**

---

### 6. **Lists Module**
**Path**: `src/app/modules/lists/`

#### Components:
- **EvaluationProcessListComponent**: Active evaluation processes
- **ListStudentsByPollComponent**: Students who answered specific poll

#### Features:
- Paginated data tables
- Filtering & sorting
- Search functionality
- Status indicators

**Status**: ✅ **IMPLEMENTED**

---

### 7. **Supports & Referrals Module**
**Path**: `src/app/modules/supports-referrals/`

#### Features:
- Refer at-risk students for support services
- Track intervention referrals
- Professional assignment
- Service provider selection

#### Resolvers:
- **referralsResolver**: Load referral list
- **referralsDetailsResolver**: Load specific referral details

**Status**: ✅ **IMPLEMENTED**

---

### 8. **Settings / Configuration Module**
**Path**: `src/app/modules/settings/`

#### Components:
- **CosmicLatteComponent**: External API configuration
- System settings management
- Threshold/parameter configuration

**Status**: ✅ **IMPLEMENTED** (Partial)

---

### 9. **Core Services (Business Logic)**
**Path**: `src/app/core/services/`

#### HTTP Services:
- **api/** folder: Typed HTTP client wrappers
- RESTful endpoint wrappers
- Error handling
- Request/response transformation

#### Specialized Services:
- **access/**: User permission checks
- **exports/**: PDF export logic
- **NotifyService**: Toast/notification handling
- **DialogService**: Modal/dialog management
- **RouteDataService**: Navigation state
- **BreadcrumbsService**: Navigation breadcrumbs
- **CSVCheckerService**: CSV validation for imports

**Status**: ✅ **IMPLEMENTED** (Comprehensive)

---

### 10. **Authentication & Security**
**Path**: `src/app/core/auth/`

#### Features:
- Keycloak Angular integration
- **authGuard**: Route protection
- Login/logout flow
- Token management
- Role-based access (RBAC)

#### Implementation:
- Routes protected with `canActivate: [authGuard]`
- Token refresh handling
- Automatic logout on expiration

**Status**: ✅ **IMPLEMENTED**

---

### 11. **Layout & Navigation**
**Path**: `src/app/core/layout/`, `src/app/core/components/`

#### Components:
- **LayoutComponent**: Master layout wrapper
- Navigation bar/sidebar
- Breadcrumb trail
- Footer

#### Features:
- Responsive design (Mobile, Tablet, Desktop)
- Angular Material theming
- Dynamic breadcrumbs

**Status**: ✅ **IMPLEMENTED**

---

### 12. **Shared Components**
**Path**: `src/app/shared/`

#### Reusable Components:
- Buttons, dialogs, forms
- Data tables with pagination
- Charts containers
- Alert/notification components

#### Directives:
- Custom form validators
- DOM manipulation helpers

#### Pipes:
- Date formatting
- Number formatting
- Text transformation

**Status**: ✅ **IMPLEMENTED** (Core set)

---

### 13. **Data Models / Types**
**Path**: `src/app/core/models/`

#### Domain Models (TypeScript Interfaces):
- StudentModel
- CohortModel
- PollModel
- EvaluationModel
- InterventionModel
- ServiceModel
- ReportMetrics

**Status**: ✅ **IMPLEMENTED**

---

### 14. **Interceptors & HTTP Middleware**
**Path**: `src/app/core/interceptors/`

#### Interceptors:
- Authorization header injection
- Error response handling
- Request/response logging
- CORS handling

**Status**: ✅ **IMPLEMENTED**

---

### 15. **Routing & Navigation**
**File**: `src/app/app.routes.ts`

#### Routes (Protected by authGuard):
```
/home                                    → HomeComponent
/reports/summary-charts                 → SummaryChartsComponent
/reports/polls-answered                 → PollsAnsweredComponent
/reports/dynamic-charts                 → DynamicChartsComponent
/cosmic-latte                           → CosmicLatteComponent
/evaluation-process                     → EvaluationProcessListComponent
/evaluation-process/import-status/:importJobId → ImportStatusComponent  (async evaluation import)
/lists/students-by-poll                 → ListStudentsByPollComponent
/risk-students                          → RiskStudentsComponent
/student-monitoring/cohorts             → StudentMonitoringCohortsComponent
/student-monitoring/polls               → StudentMonitoringPollsComponent
/student-monitoring/details/:id         → StudentMonitoringDetailsComponent
/supports-referrals                     → SupportReferralsComponent
/students (import)                      → Student CSV import (ImportStudentsComponent)
```
> The legacy `evaluation-process/import-preview` route (synchronous answers preview) was **removed**.

**Status**: ✅ **IMPLEMENTED**

---

### 16. **Environment Configuration**
**Files**: 
- `src/environments/environment.ts`
- `src/environments/environment.prod.ts`
- `src/environments/environment.development.ts` (sample)

#### Configurable Items:
- API base URL
- Keycloak endpoints
- Feature flags
- Log levels

**Status**: ✅ **IMPLEMENTED**

---

### 17. **Forms & Validation**
**Throughout Components**:
- Reactive Forms (FormBuilder)
- Custom validators
- Real-time validation feedback
- Error message display

**Status**: ✅ **IMPLEMENTED**

---

### 18. **Testing Setup**
**Framework**: Karma + Jasmine

#### Test Files:
- Component unit tests (`.spec.ts`)
- Service tests
- Integration tests

**Status**: ✅ **FRAMEWORK READY** (Tests may need completion)

---

### 19. **Responsive Design & Accessibility**
**Framework**: Angular Material

#### Features:
- Mobile-first design
- Material Design components
- Accessibility (ARIA labels)
- Dark/light theme support

**Status**: ✅ **IMPLEMENTED**

---

### 20. **Build & Deployment**
**Configuration**:
- Angular CLI configuration (angular.json)
- TypeScript configuration (tsconfig.json)
- ESLint & Prettier setup
- Production optimizations (AOT, tree-shaking)

**Status**: ✅ **IMPLEMENTED**

---

## INFRASTRUCTURE & DEVOPS

### 1. **Docker Containerization**

#### Backend Container
- **Image**: Built from `./ERAS-BE/src/Eras.Api/Dockerfile`
- **Port**: 8080 (configurable via `BACKEND_PORT`)
- **Environment**: Development mode by default
- **Volumes**: 
  - `/app/Logs` → `./backend-logs` (host)
  - Node modules excluded
- **Dependencies**: Waits for database service health check

#### Frontend Container
- **Image**: Built from `./ERAS-FE/dockerfile`
- **Port**: 4200 (configurable)
- **Built from**: Production Angular build
- **Volumes**: Node modules excluded

#### Supporting Containers
- **PostgreSQL**: Database (port 5432)
  - Image: PostgreSQL (configurable version)
  - Volumes: Data persistence
  - Health check: SQL query validation

- **Keycloak**: Authentication (port 18080)
  - Image: Keycloak
  - Realm: ERAS
  - Initial setup: realm-export.json

- **Nginx**: Reverse proxy
  - Configuration: `./nginx/nginx.conf`
  - Routes requests to backend/frontend

**Status**: ✅ **IMPLEMENTED**

---

### 2. **Docker Compose Orchestration**

#### Network
- **eras_network**: Custom bridge network connecting all services

#### Service Dependencies
```mermaid
flowchart LR
    DB[("database<br/>healthcheck")] -->|"service_healthy"| BE["backend"]
    BE -->|"implicit"| FE["frontend"]
    KC["keycloak"]
```

#### Environment Variables
- PostgreSQL credentials
- Backend/Frontend ports
- API base URLs
- Keycloak configuration

#### Local testing stack (`docker-compose.local.yml`) *(new)*
Dedicated compose for **native Docker inside WSL** (no Docker Desktop), used to validate the import
refactor end-to-end:
- FE **nginx** serves the SPA and **proxies `/api`** same-origin (avoids the app's `WithOrigins("*")`
  CORS limitation) — `nginx/nginx.local.conf` (with a raised `client_max_body_size`).
- Backend on **host networking** so the browser and the backend share `localhost:18080` for Keycloak
  (consistent JWT issuer). Migrations auto-apply on startup (`Database.Migrate()`).

#### Background processing *(new)*
`ImportQueueBackgroundService` (a hosted `BackgroundService`, registered alongside
`EvaluationStatusSyncJob`) drains an in-process `Channel<int>` queue and processes import jobs by phase.
Failures are isolated per job and never stop the host.

**Status**: ✅ **IMPLEMENTED**

---

### 3. **Database Setup**

#### Schema
- PostgreSQL database: `eras_db` (default)
- Created user: `eras_user` (default)

#### Migrations
- Entity Framework Core migrations
- Auto-applied on backend startup
- Migrations folder: `Eras.Infrastructure/Persistence/PostgreSQL/Migrations/`

#### Views
- **vErasCalculationByPoll**: Pre-computed risk scores
- Created during Program.cs initialization
- Dropped and recreated on each startup (for consistency)

#### Configuration
- Connection string built from environment variables
- Pooling configured for performance
- SSL option: Disabled in dev

**Status**: ✅ **IMPLEMENTED**

---

### 4. **CI/CD Pipeline Setup**

#### Configuration Files Found:
- `deploy/` folder with scripts:
  - **containers.sh**: Docker build/run scripts
  - **setVersions.sh**: Version management
  - **compose.prod.yml**: Production Docker Compose

#### Git Workflow
- Branching strategy: Feature Branching + Release Branching
- Submodule structure (ERAS-BE, ERAS-FE as submodules)
- Husky pre-commit hooks (commit-lint configured)

#### Automated Tasks
- ESLint + Prettier (frontend)
- Code formatting on commit

**Status**: ⚠️ **PARTIALLY IMPLEMENTED** (Foundation ready, CI/CD provider not configured)

---

### 5. **Logging & Monitoring**

#### Backend Logging (Serilog)
- Console output (all levels in dev)
- File output: `Logs/log-YYYY-MM-DD.log`
- Rolling interval: Daily
- Minimum level:
  - Development: Debug
  - Production: Warning
- Request logging: Serilog middleware

#### Frontend Logging
- Console logs
- Network request logs (via interceptor)
- Error tracking ready (no provider configured)

**Status**: ✅ **IMPLEMENTED** (Local only)

---

## DATA FLOW & INTEGRATION POINTS

### 1. **Student Import Workflow**
```mermaid
sequenceDiagram
    participant U as Usuario
    participant FE as ImportStudentsComponent
    participant API as StudentsController
    participant H as CreateStudentsCommandHandler
    participant DB as PostgreSQL
    U->>FE: sube CSV
    FE->>API: POST /api/v1/students
    API->>H: StudentImportDto[]
    loop por estudiante
        H->>DB: INSERT Student + StudentDetail
    end
    API-->>FE: 200 (status, count)
```

---

### 2. **Poll Assessment Workflow**
```mermaid
sequenceDiagram
    participant U as Usuario
    participant FE as StudentMonitoringPollsComponent
    participant API as PollsController
    participant Q as GetPollsByStudentQuery
    participant DB as PostgreSQL
    U->>FE: abre polls del estudiante
    FE->>API: GET /api/v1/polls?studentId=id
    API->>Q: query
    Q->>DB: polls + PollInstances activas (cohorte)
    API-->>FE: Poll[] · PollInstance[] · Variable[]
    FE->>U: muestra formulario (Variables)
    U->>FE: envía respuestas
    Note over FE,API: A) POST API local guarda answers · B) origen Cosmic Latte (ver §5)
```

---

### 3. **Risk Calculation Pipeline**
```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as Backend · Query Handler
    participant V as vErasCalculationByPoll · SQL view
    participant DB as PostgreSQL
    FE->>API: GetCohortStudentsRiskByPoll
    API->>V: consulta vista
    V->>DB: agrega Answer→Variable→Component→Student
    API-->>FE: [StudentId, RiskScore, ComponentScores]
    FE->>FE: ranking + heatmap
```

---

### 4. **Intervention Recording Flow**
```mermaid
sequenceDiagram
    participant U as Usuario
    participant FE as ReferralDialogComponent
    participant API as JUInterventionsController
    participant H as CreateInterventionCommandHandler
    participant DB as PostgreSQL
    U->>FE: Risk Students → Refer
    FE->>API: POST /api/v1/ju-interventions (StudentId, Type, ServiceId, ProfessionalId)
    API->>H: command
    H->>H: valida Student · Service · Professional
    H->>DB: INSERT JUIntervention
    API-->>FE: 200 (status, JUIntervention)
```

---

### 5. **Cosmic Latte Evaluation Import (async, two-phase)** 🔄 *Refactored*
```mermaid
sequenceDiagram
    autonumber
    participant U as Usuario
    participant FE as Import Status View
    participant API as CosmicLatteController
    participant SVC as ImportJobService
    participant W as Worker
    participant CL as CosmicLatteAPIService
    participant ORC as PollOrchestrator
    participant DB as PostgreSQL

    U->>FE: Evaluation Process → import
    FE->>API: POST imports/extract
    API->>SVC: StartExtractionAsync
    SVC->>DB: ImportJob(status=Extracting) + enqueue
    API-->>FE: 202 (importJobId)

    Note over W,CL: Fase 1 — Extracción
    W->>CL: ExtractRespondentsAsync (paralelo acotado)
    loop por respondiente
        CL-->>W: onExtracted (payload, alreadyImported)
        W->>DB: ImportJobItem(Extracted) + extractedCount++
    end
    W->>DB: job → Ready

    loop polling
        FE->>API: GET imports/:id (+items)
        API-->>FE: progreso + lista
    end

    U->>FE: selecciona → Import selected
    FE->>API: POST imports/:id/confirm (itemIds)
    SVC->>DB: seleccionados=Queued · resto=Skipped · job=Importing

    Note over W,ORC: Fase 2 — Importación
    W->>ORC: SetupImportStructureAsync (1 tx)
    loop por item Queued
        W->>ORC: ProcessStudentAsync (1 tx/estudiante)
        ORC->>DB: student + poll instance + answers
        W->>DB: item → Completed | Failed
    end
    W->>DB: job → Completed | PartiallyCompleted
```
*El confirm NO reenvía el payload — el servidor persiste desde los items ya extraídos.*

---

### 6. **Authentication Flow**
```mermaid
sequenceDiagram
    participant U as Usuario
    participant FE as Frontend
    participant KC as Keycloak 18080
    participant API as Backend
    U->>FE: accede
    FE->>KC: redirige a login
    U->>KC: credenciales
    KC-->>FE: JWT token
    FE->>FE: almacena token
    FE->>API: request + Authorization Bearer token
    API->>KC: valida firma / JWKS
    alt token válido
        API-->>FE: 200 (procede al controller)
    else inválido
        API-->>FE: 401 Unauthorized
    end
```

---

## FEATURE MATRIX & STATUS

### Summary Table

| Category | Feature | Component | Status | Priority |
|----------|---------|-----------|--------|----------|
| **Student Mgmt** | Student Import | StudentsController | ✅ | Critical |
| | Student CRUD | StudentsController | ✅ | Critical |
| | Student Details | StudentsController | ✅ | Critical |
| | Student Cohort Link | StudentsController | ✅ | High |
| **Assessment** | Poll Creation | Backend Service | ✅ | Critical |
| | Poll Distribution | PollInstancesController | ✅ | Critical |
| | Poll Response | AnswerController | ✅ | Critical |
| | Poll Queries | PollsController | ✅ | Critical |
| **Evaluation** | Risk Calculation | vErasCalculationByPoll | ✅ | Critical |
| | Evaluation CRUD | EvaluationsController | ✅ | High |
| | Risk Ranking | HeatMapController | ✅ | High |
| | Component Scoring | Backend Service | ✅ | High |
| **Intervention** | Create Intervention | JUInterventionsController | ✅ | High |
| | Track Interventions | JUInterventionsController | ✅ | High |
| | Assign Professional | JUProfessionalController | ✅ | Medium |
| | Record Remission | JURemissionsController | ✅ | Medium |
| **Reporting** | Summary Dashboard | ReportsController | ✅ | High |
| | Poll Analytics | ReportsController | ✅ | High |
| | Dynamic Reports | ReportsController | ✅ | High |
| | PDF Export | Frontend | ✅ | Medium |
| **Evaluation Import** 🔄 | Async extraction (progress) | CosmicLatteController · Worker | ✅ | Critical |
| | Confirm by IDs (no re-send) | ImportJobService | ✅ | Critical |
| | Per-student retry | ImportJobItem · Worker | ✅ | High |
| | Unified progress UI | ImportStatusComponent | ✅ | High |
| | Duplicate detection (hash) | PollInstance.answers_hash | ✅ | High |
| **Frontend UI** | Home Page | HomeComponent | ✅ | High |
| | Student Monitoring | StudentMonitoringModule | ✅ | Critical |
| | Risk Students List | RiskStudentsComponent | ✅ | High |
| | Student Import UI | ImportStudentsComponent | ✅ | Critical |
| | Report Charts | ReportsModule | ✅ | High |
| | Navigation | LayoutComponent | ✅ | High |
| **Auth & Security** | Keycloak Integration | AuthService | ✅ | Critical |
| | Role-Based Access | authGuard | ✅ | Critical |
| | Data Encryption | Eras.Infrastructure | ✅ | High |
| **DevOps** | Docker Containers | docker-compose.yml | ✅ | Critical |
| | Database Migrations | EF Core | ✅ | Critical |
| | Environment Config | .env | ✅ | Critical |
| | Logging | Serilog | ✅ | High |
| **Testing** | Unit Test Framework | xUnit (Backend), Karma (Frontend) | ✅ | Medium |
| | Sample Tests | Test projects | ⚠️ | Medium |
| **Code Quality** | ESLint | Frontend | ✅ | Medium |
| | Prettier | Frontend | ✅ | Medium |
| | Commit Linting | Husky | ✅ | Low |

---

## BASELINE COMPONENTS CHECKLIST

### ✅ Foundation / Baselines Implemented

- [x] **Database Layer**
  - PostgreSQL with EF Core
  - Schema migrations
  - Custom SQL views for calculations

- [x] **API Layer**
  - RESTful endpoints (15+ controllers)
  - CQRS pattern via MediatR
  - Global error handling & filtering
  - Request/response wrapping
  - Swagger/OpenAPI documentation

- [x] **Business Logic Layer**
  - Service classes for core operations
  - Command handlers for state changes
  - Query handlers for reads
  - Domain entity validation

- [x] **Data Access Layer**
  - Repository pattern
  - Entity mappings
  - Query optimization (views, pagination)

- [x] **Frontend Layer**
  - Angular routing (15+ routes)
  - Component hierarchy
  - Service injection pattern
  - Reactive forms

- [x] **Authentication & Authorization**
  - Keycloak integration
  - JWT validation
  - Route guards
  - Role-based access control

- [x] **Infrastructure**
  - Docker containerization
  - Docker Compose orchestration
  - Environment variable management
  - Volume management

- [x] **Cross-Cutting Concerns**
  - Structured logging (Serilog)
  - Exception handling
  - Request logging middleware
  - CORS policies

- [x] **Development Tools**
  - Source control (Git submodules)
  - Pre-commit hooks (Husky)
  - Code formatting (Prettier, ESLint)
  - Testing frameworks

---

## KEY FINDINGS & RECOMMENDATIONS

### Strengths
1. ✅ **Well-Organized Architecture**: Clean separation of concerns with Onion Architecture
2. ✅ **CQRS Pattern**: Excellent scalability with MediatR
3. ✅ **Comprehensive API**: 15+ endpoints covering all major features
4. ✅ **Security**: Keycloak + JWT + encryption implementation
5. ✅ **Data Integrity**: Database views for consistent calculations
6. ✅ **Modern Frontend**: Angular 19 with Material Design
7. ✅ **Containerized**: Full Docker support for local & production

### Addressed by the Import refactor (Jun 2026)
- ✅ **Transactional integrity**: per-student transactions via `IUnitOfWork` (no more orphaned data).
- ✅ **Performance**: removed full table scans, `O(n³)` loop and per-item `SaveChanges`; set-based updates.
- ✅ **Long-running work off the request**: background worker + queue + progress polling (no timeouts/blocking).
- ✅ **Resilience**: failures isolated per student and **retryable**; worker never stops the host.
- ⚠️ *Follow-up*: automated tests for the async import phases (validated E2E manually so far); a
  dedicated migration for the pre-existing `poll_instances` `EvaluationId` drift.

### Areas for Enhancement (general)
1. ⚠️ **Comprehensive Testing**: Test frameworks in place but sample tests incomplete
2. ⚠️ **API Documentation**: Swagger configured but DTOs/endpoints need API docs
3. ⚠️ **Frontend E2E Testing**: No evidence of Cypress/Playwright setup
4. ⚠️ **Error Handling**: Could benefit from custom error codes/messages
5. ⚠️ **Caching Strategy**: No caching layer (Redis) configured
6. ⚠️ **Monitoring/Alerting**: No APM tool integrated (e.g., New Relic, Datadog)

### Quick Wins
- [ ] Generate Swagger documentation for all endpoints
- [ ] Add comprehensive Postman/Insomnia collection
- [ ] Complete unit test coverage (target >70%)
- [ ] Add API versioning documentation
- [ ] Create deployment guide for production

---

## APPENDIX: FILE INVENTORY

### Backend Solution (`Eras.sln`)
- **Eras.Api**: Presentation layer (Controllers, Filters, Middleware)
- **Eras.Application**: Application layer (Features, DTOs, Services, Mappers)
- **Eras.Domain**: Domain layer (Entities, Common classes)
- **Eras.Infrastructure**: Infrastructure layer (Persistence, External services)
- **Eras.Error**: Error handling (Custom exceptions)
- **Eras.Api.Tests**: API tests
- **Eras.Application.Tests**: Application/Business logic tests
- **Eras.Domain.Tests**: Domain entity tests
- **Eras.Infrastructure.Tests**: Infrastructure/Database tests

### Frontend Project (`ERAS-FE`)
- **src/app/modules**: Feature modules (home, imports, reports, etc.)
- **src/app/core**: Core services, models, auth, utilities
- **src/app/shared**: Reusable components, directives, pipes
- **src/environments**: Configuration files
- **src/styles**: Global SCSS/CSS

### Infrastructure
- **docker-compose.yml**: Service orchestration
- **docker-compose.local.yml** *(new)*: Local testing stack for native Docker in WSL (host-net backend, `/api` proxy)
- **Dockerfile** (Backend): API container definition
- **dockerfile** (Frontend): Web server container definition
- **nginx/nginx.conf**: Reverse proxy configuration · **nginx/nginx.local.conf** *(new)*: same-origin `/api` proxy
- **Keycloak/realm-export.json**: Authentication realm configuration
- **deploy/**: Deployment scripts and production configurations

### Documentation
- **IMPLEMENTATION_REVIEW.md**: This baseline & feature analysis
- **IMPORT_EVALUATIONS_REFACTOR.md** *(new)*: Technical reference for the evaluation-import refactor (with diagrams)

---

**Review Completed**: This document provides comprehensive baseline identification and feature enumeration for the ERAS Early Risk Assistance Solution.

