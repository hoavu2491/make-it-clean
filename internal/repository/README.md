# Repository Layer

This layer contains implementations of repository interfaces defined in the domain layer.

## Responsibilities
- Implement data access logic
- Implement repository interfaces from domain layer
- Handle database connections and queries
- Data mapping between database and domain entities

## Example Structure
```
repository/
  ├── postgres/     # PostgreSQL implementations
  ├── mysql/        # MySQL implementations
  └── memory/       # In-memory implementations for testing
```
