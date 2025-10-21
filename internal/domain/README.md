# Domain Layer

This layer contains the enterprise business rules and domain entities.

## Responsibilities
- Define domain entities and value objects
- Implement domain business logic
- Define repository interfaces (ports)
- No dependencies on external layers

## Example Structure
```
domain/
  ├── entity/       # Domain entities
  ├── repository/   # Repository interfaces (ports)
  └── service/      # Domain services
```
