# make-it-clean

A demonstration project showcasing Clean Architecture and Domain Driven Design (DDD) principles in Go.

## Overview

This project implements Clean Architecture patterns to create a maintainable, testable, and scalable application structure. The architecture emphasizes separation of concerns and dependency inversion.

## Project Structure

```
make-it-clean/
├── cmd/
│   └── app/                    # Application entry point
│       └── main.go
├── internal/                   # Private application code
│   ├── domain/                 # Enterprise business rules
│   │   ├── entity/            # Domain entities
│   │   ├── repository/        # Repository interfaces (ports)
│   │   └── service/           # Domain services
│   ├── usecase/               # Application business rules
│   │   └── ...                # Use case implementations
│   ├── repository/            # Repository implementations (adapters)
│   │   ├── postgres/          # PostgreSQL implementations
│   │   ├── mysql/             # MySQL implementations
│   │   └── memory/            # In-memory implementations
│   └── delivery/              # Delivery mechanisms
│       └── http/              # HTTP delivery
│           ├── handler/       # HTTP handlers
│           ├── middleware/    # HTTP middleware
│           └── router/        # Route definitions
└── pkg/                       # Public libraries

```

## Clean Architecture Layers

### 1. Domain Layer (Innermost)
- Contains enterprise business rules
- Defines entities, value objects, and aggregates
- Declares repository interfaces (ports)
- No dependencies on outer layers
- Pure business logic

### 2. Use Case Layer
- Contains application-specific business rules
- Orchestrates data flow between entities
- Implements use case interfaces
- Depends only on domain layer

### 3. Repository Layer (Adapter)
- Implements repository interfaces from domain
- Handles data persistence
- Database-specific implementations
- Converts between database models and domain entities

### 4. Delivery Layer (Outermost)
- HTTP handlers, gRPC services, CLI, etc.
- Handles external communication
- Depends on use cases
- Frameworks and drivers

## Key Principles

- **Dependency Rule**: Dependencies point inward; inner layers know nothing about outer layers
- **Testability**: Each layer can be tested independently
- **Independence**: Business rules don't depend on frameworks, UI, or databases
- **Flexibility**: Easy to swap implementations (e.g., change database, delivery mechanism)

## Getting Started

### Prerequisites
- Go 1.21 or higher

### Installation

```bash
git clone https://github.com/hoavu2491/make-it-clean.git
cd make-it-clean
go mod download
```

### Running the Application

```bash
go run cmd/app/main.go
```

### Building

```bash
go build -o bin/app cmd/app/main.go
```

## Development

### Adding a New Feature

1. Define domain entities in `internal/domain/entity/`
2. Define repository interface in `internal/domain/repository/`
3. Implement use case in `internal/usecase/`
4. Implement repository in `internal/repository/`
5. Create HTTP handler in `internal/delivery/http/handler/`
6. Wire dependencies in `cmd/app/main.go`

## License

MIT
