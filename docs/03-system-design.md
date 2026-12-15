# System Design

## 1. Assumptions and Open Questions

## 2. Systems and Communication

### 2.1 System Context Diagram

```mermaid
flowchart LR
    Sales[Sales user] -->|Creates and updates records in| SF[Salesforce]
    SF -->|Sends change notifications via HTTPS webhooks| Portal[Tequity portal]
    Portal -->|Creates or updates records via HTTPS REST API| SF
    Finance[Finance user] -->|Creates and updates records in| Portal
    CS[Customer Success user] -->|Creates and updates records in| Portal
```

### 2.2 High-Level Architecture

### 2.3 Component Responsibilities

### 2.4 Network Boundaries

## 3. Subproblem Breakdown and Build Order

## 4. Data Storage

## 5. Inbound Synchronization

## 6. Outbound Synchronization

## 7. Conflict Resolution

## 8. Duplicate and Out-of-Order Events

## 9. Synchronization Loop Prevention

## 10. Outage and Recovery Calculations

## 11. Monitoring and Alerting

## 12. Out of Scope
