
<div align="center">

# LangApp

### Language Learning Platform

A modular language learning platform combining an ASP.NET Core backend, a WPF administration dashboard and personalised vocabulary learning workflows.

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge)
![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet)
![WPF](https://img.shields.io/badge/WPF-XAML-0078D4?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

![Status](https://img.shields.io/badge/Status-Active_Development-orange?style=flat-square)

</div>

## About the Project

LangApp is an independently developed software project designed to provide structured, personalised language learning through vocabulary management, automated translation, configurable learning stages and individual progress tracking.

The platform separates content administration, application logic and data persistence, allowing different client applications to communicate with a central REST API.

## Repositories

| Repository | Description | Status |
|---|---|---|
| [LangApp API](https://github.com/LangsApp/langsApp-api) | ASP.NET Core REST API, application logic and database persistence | Active development |
| [LangApp Admin](https://github.com/LangsApp/langsApp-admin) | WPF desktop content-management application | Advanced development |

## System Architecture

```mermaid
flowchart TD
    Admin["WPF Admin Dashboard"]
    Web["Web Client - Planned"]
    Mobile["Mobile Client - Planned"]

    Admin -->|REST API / JSON / JWT| API
    Web -.-> API
    Mobile -.-> API

    API["ASP.NET Core Web API"]
    API --> BLL["Business Logic / MediatR"]
    BLL --> Core["Domain Entities and Contracts"]
    BLL --> DAL["Data Access Layer"]
    DAL --> DB[("PostgreSQL")]
    BLL --> Translation["LibreTranslate"]
```

## Backend API

The backend provides centralised application logic, authentication, content management, translation processing and learning workflows.

### Technology Stack

| Technology | Purpose |
|---|---|
| C# / .NET 8 | Application development |
| ASP.NET Core Web API | RESTful endpoints |
| Entity Framework Core | ORM, relationships and migrations |
| PostgreSQL / Npgsql | Relational database persistence |
| MediatR | CQRS-style commands and queries |
| ASP.NET Core Identity | Account and role management |
| JWT Bearer Authentication | API authentication and authorisation |
| LibreTranslate | Automated translation integration |
| Swagger / OpenAPI | API documentation |
| Docker | Multi-stage API containerisation |
| GitHub Actions | Continuous integration |

### Implemented Functionality

- Vocabulary, category, language and learning-stage management.
- Individual and batch vocabulary creation.
- Content review and publication workflows.
- Protection of published content against destructive modifications.
- Automated translation generation through LibreTranslate.
- Translation synchronisation following vocabulary updates.
- Lesson preparation based on individual learning progress.
- Answer checking and learning-stage advancement.
- Persistent user progress tracking.
- User registration, authentication and role-based authorisation.

### Backend Architecture

The API follows a four-project layered architecture.

| Layer | Responsibility |
|---|---|
| **API** | Controllers, middleware, authentication and application configuration |
| **BLL** | Commands, queries, validation and application workflows |
| **Core** | Domain entities, interfaces and shared abstractions |
| **DAL** | EF Core repositories, database configuration and migrations |

### Engineering Practices

- CQRS-style command and query separation.
- Repository Pattern.
- Dependency Injection and Constructor Injection.
- Service abstraction through interfaces.
- DTO-based API contracts.
- Middleware-based exception handling.
- Options Pattern for typed configuration.
- Structured logging through ILogger.
- Database integrity through unique indexes and foreign keys.
- Unicode-aware multilingual text validation.

## WPF Admin Dashboard

The administration dashboard is a Windows desktop application providing a centralised interface for managing learning content through the LangApp REST API.

The desktop application does not access the database directly.

### Technology Stack

| Technology | Purpose |
|---|---|
| C# / .NET 8 | Desktop application development |
| WPF / XAML | User interface, styling and data binding |
| MVVM | Presentation architecture |
| .NET Generic Host | Application hosting and service management |
| Microsoft Dependency Injection | Dependency management |
| Typed HttpClient | REST API integration |
| System.Text.Json | JSON dataset processing |
| GitHub Actions | Windows-based continuous integration |

### Implemented Functionality

- Administrator authentication.
- JWT-based communication with protected API endpoints.
- Dedicated management pages for vocabulary, categories, languages, translations and learning stages.
- Entity creation, editing and deletion.
- Review and publication controls.
- Protection of published entities against editing and deletion.
- Reusable pagination across administrative collections.
- Translation generation through backend endpoints.
- Modal editors and confirmation dialogues.
- Asynchronous API operations with cancellation support.
- Batch vocabulary entry and JSON dataset import on the active feature branch.

### Desktop Architecture

```mermaid
flowchart LR
    View["WPF Views / XAML"]
    VM["ViewModels"]
    Commands["ICommand"]
    Services["Service Interfaces"]
    HTTP["Typed HTTP Clients"]
    API["LangApp REST API"]

    View -->|Data Binding| VM
    VM --> Commands
    VM --> Services
    Services --> HTTP
    HTTP --> API
```

### Engineering Practices

- MVVM and Command Patterns.
- Constructor-based Dependency Injection.
- Factory Pattern for window creation.
- Observer Pattern through INotifyPropertyChanged and ObservableCollection.
- Reusable generic pagination.
- Dialog and navigation service abstractions.
- Asynchronous command execution.
- CancellationToken support.
- Separation of presentation logic and API communication.
- Snapshot-based detection of content changes.

## Content Management Workflow

```mermaid
flowchart LR
    A["Create or Import"] --> B["Review"]
    B --> C["Publish"]
    C --> D["Generate Translations"]
    D --> E["Review Translations"]
    E --> F["Publish Translations"]
    F --> G["Learning Content"]
```

Administrators prepare and review learning material before publication. Published vocabulary and languages become eligible for translation generation, while moderation rules protect approved content from destructive changes.

## Authentication and Security

- ASP.NET Core Identity for account management.
- Password hashing and password complexity requirements.
- JWT Bearer authentication.
- Role-based API authorisation.
- In-memory access token storage in the desktop client.
- Server-side enforcement of administrative permissions.

Authentication and guest-user behaviour for learning workflows are being refined.

## Development and Delivery

Both repositories use GitHub Actions for continuous integration, including dependency restoration and application builds.

The backend includes a multi-stage Dockerfile, while the WPF application uses a Windows-based CI workflow.

Automated test execution is configured in CI, with dedicated automated test coverage still to be implemented.

## Project Status

| Component | Status |
|---|---|
| Backend API | Active development |
| WPF Admin Dashboard | Advanced development |
| Authentication and authorisation | Implemented, with ongoing refinement |
| Content management | Implemented |
| Review and publication workflows | Implemented |
| Translation integration | Implemented |
| Learning and progress workflows | Implemented, with ongoing refinement |
| Dataset import | Active development |
| Automated test coverage | Not yet implemented |
| Web client | Planned |
| Mobile client | Planned |
| Production deployment | Not yet implemented |

## Project Objectives

- Build a maintainable multi-client language learning platform.
- Apply established software engineering principles in practice.
- Develop reusable and extensible application components.
- Provide structured vocabulary learning and personalised progress tracking.
- Expand the platform with web and mobile client applications.

---

<div align="center">

**LangApp — An independently developed software engineering project.**

Actively developed and continuously improved.

[Backend API](https://github.com/LangsApp/langsApp-api) · [Admin Dashboard](https://github.com/LangsApp/langsApp-admin)

</div>
