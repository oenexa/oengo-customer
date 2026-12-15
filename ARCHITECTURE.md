# Architecture Specification: oengo-customer

> **Domain:** Commerce/Mobile  
> **Status:** APPROVED & ACTIVE  
> **Classification:** Enterprise Architecture Baseline  

## 1. Domain Purpose & Responsibilities
Customer-facing mobile and web application portal for the OENGO on-demand logistics, food, and grocery delivery marketplace

## 2. Architectural Boundaries & Invariants
- **Single Responsibility:** oengo-customer manages exclusively its bounded context.
- **Data Sovereignty:** Exclusively owns its datastore (db_oengo_customer). Zero cross-service database access.
- **Inter-service Communication:** Strictly via REST/gRPC synchronous APIs or CloudEvents asynchronous message bus.
- **Secret Management:** Dynamically fetched via Vault; zero static credentials.

## 3. Component Architecture & Data Flow
```mermaid
flowchart LR
    Client["Client / API Gateway"] -->|"REST / gRPC"| Service["oengo-customer"]
    Service -->|"Read/Write"| DB[("Private Datastore")]
    Service -->|"CloudEvents"| Kafka["Kafka / NATS Event Bus"]
```
