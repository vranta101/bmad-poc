# ClientOps: Resource & Project Management System

Build a secure, scalable resource and project management system with role-based access control. The system manages Clients, Projects, Groups, Statements of Work (SOWs), and team member assignments with audit capabilities.

## Technology Stack

- **Frontend**: Next.js with TypeScript, Tailwind CSS, Material-UI
- **Backend**: FastAPI with Python, SQLAlchemy ORM
- **Database**: MySQL
- **Deployment**: Docker containerization
- **Authentication**: Session-based with HttpOnly cookies

## Project Structure

```
bmad-poc/
├── docs/                       # Project documentation
│   ├── architecture/          # Architecture documentation
│   ├── prd/                   # Product requirements (epics)
│   └── stories/               # User stories
├── frontend/                  # Next.js frontend (planned)
├── backend/                   # FastAPI backend (planned)
├── docker-compose.yml         # Docker orchestration (planned)
└── README.md                  # This file
```

## Quick Start

1. **Review Documentation**: Start with the [tech stack](docs/architecture/tech-stack.md) and [database schema](docs/architecture/database-schema.md)
2. **Implementation Plan**: Review the [epics](docs/prd/) for development roadmap
3. **Development**: Follow [coding standards](docs/architecture/coding-standards.md) and [source tree](docs/architecture/source-tree.md) guidelines

## User Roles & Permissions

- **HR (Human Resources)**: Manage all users, view all projects and client data
- **PC (Project Coordinator)**: Manage projects, view clients, access SOWs
- **RM (Resource Manager)**: Manage resource allocations, view project timelines and team data

## Core Features

### Client Management
- Client CRUD operations with validation
- Support for multiple client types: Customer, Partner, Internal
- Client deactivation with project dependency checks
- Complete audit trail for all changes

### Project Management
- Project CRUD operations with client association
- Project grouping capabilities
- SOW integration and validation
- Project history tracking

### Resource Management
- Team member assignment to projects and roles
- FTE allocation with overlap prevention
- Assignment history tracking
- Capacity validation (max 1.0 FTE per person across all projects)

### Statement of Work (SOW) Management
- SOW creation with role definitions
- FTE (Full-Time Equivalent) allocation per role
- Versioned SOW history
- Role templates (Developer, Tester, Business Analyst, Architect, Designer)

## Development Roadmap

### Epic 1: Project Setup & Infrastructure
Create containerized monorepo with authentication and database connectivity.

### Epic 2: Authentication & Authorization System
Implement secure role-based access control with three user roles.

### Epic 3: Client Management Module
Manage client organizations with full CRUD operations and audit history.

### Epic 4: Project Management Module
Manage project lifecycles with client relationships and SOW linkage.

### Epic 5: Group Management Module
Organize related projects into groups with enforced constraints.

### Epic 6: Statement of Work (SOW) Module
Define project resource requirements with role-based FTE allocations.

### Epic 7: Team Member Assignment Module
Manage team member allocations with FTE constraints and conflict prevention.

## Documentation

Detailed documentation is available in the [`docs/`](docs/) directory:

- **Architecture**: Technical architecture, database schema, coding standards
- **PRD**: Product requirement documents organized by epic
- **Stories**: Detailed user stories with acceptance criteria and implementation notes

## Contributing

This project follows strict coding standards and development practices. Please review:

1. [Coding Standards](docs/architecture/coding-standards.md)
2. [Source Tree Structure](docs/architecture/source-tree.md)
3. [Technology Stack](docs/architecture/tech-stack.md)

## License

This project is part of the B-MAD proof of concept development.
