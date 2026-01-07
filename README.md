# Lab 7 — Architecture, Layers, and DDD-lite

## Architecture
The project is divided into four layers:
- Domain — business rules and invariants
- Application — use-case orchestration
- Infrastructure — technical implementations
- Tests — use-case tests without database

## Domain Model
- Order (aggregate root)
- OrderLine (part of aggregate)
- Money (value object)
- OrderStatus (enum)

All business invariants are enforced inside the domain.

## Use Case
PayOrderUseCase coordinates:
- loading the order
- executing domain payment logic
- calling payment gateway
- saving the order

## Infrastructure
- InMemoryOrderRepository
- FakePaymentGateway

## Testing
All tests run without database and verify business rules and use-case behavior.
