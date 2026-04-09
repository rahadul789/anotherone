# Implementation Roadmap

## Purpose

This document defines the recommended build order for the platform so development can move in a controlled, production-minded way.

It answers:

- what should be built first
- what depends on what
- how to reduce rework
- how to phase delivery across apps

This roadmap is designed to help move from documentation to implementation with clarity.

## Main Strategy

Build from shared foundations outward.

Recommended order:

1. shared architecture and dummy data
2. restaurant-owner web MVP
3. backend core contract implementation
4. customer app MVP
5. delivery app MVP
6. admin web MVP
7. refinement, QA, and production hardening

## Confirmed Build Rule

- Restaurant-owner web is built first
- Backend comes immediately after restaurant-owner web
- Later applications should consume real backend data
- TanStack Query should be used for server-state fetching and caching
- Socket.IO should be used for live tracking and realtime updates

## Why This Order Is Best

- restaurant-owner web is your immediate priority
- owner web helps validate orders, menu, branch, and reporting structure early
- backend logic becomes easier once product rules are already exercised through dummy-data-driven UI
- customer and delivery apps depend on order orchestration and realtime behavior more heavily
- admin web becomes stronger after real operational pain points are visible

## Phase 0: Project Setup

### Goal

Prepare codebase structure before feature work.

### Tasks

- decide workspace structure
- define shared constants and enums strategy
- define shared dummy data folder strategy
- set TypeScript standards
- set linting and formatting standards
- set naming conventions

### Output

- clean project structure
- shared type and data conventions

## Phase 1: Shared Foundations

### Goal

Create the shared layer everything else depends on.

### Tasks

- create shared business enums
- create shared dummy JSON files
- create shared entity types
- create shared mock utility functions
- create shared status label mappers
- create shared pricing calculation helpers
- create shared voucher validation helpers

### Important rule

Even if apps are separate, the data model and enum values must remain shared in meaning.

### Output

- stable dummy data system
- stable domain model layer

## Phase 2: Restaurant-owner Web MVP

### Goal

Build the first operational product surface.

### Build order inside owner web

1. app shell and route structure
2. authentication flow UI
3. dashboard
4. orders module
5. menu module
6. availability module
7. reports module
8. staff module
9. settings module

### Reason

This order supports the most critical daily operations first.

## Phase 2.1: Owner Web App Shell

### Tasks

- setup Vite React app
- setup React Router DOM
- setup shadcn/ui
- create layout shell
- create sidebar and header
- create route guards
- create role-aware nav visibility

## Phase 2.2: Orders Module

### Priority

Highest

### Tasks

- active orders list
- pending confirmation list
- order detail view
- accept / reject flow
- mark preparing
- mark ready
- timers and urgency indicators

### Why first

Orders are the core operational surface and highest business value area.

## Phase 2.3: Menu Module

### Tasks

- categories CRUD
- items CRUD
- variants CRUD
- addons CRUD
- availability toggles
- images placeholder handling

## Phase 2.4: Availability Module

### Tasks

- branch open / close
- busy mode toggle
- quick item stock overrides

## Phase 2.5: Reports and Staff

### Tasks

- sales summary
- order metrics
- settlement-facing summary
- staff list
- permission editing UI

## Phase 3: Backend Core

### Goal

Implement the first real backend services that match the documented architecture.

### Recommended backend order

1. auth and OTP flow
2. user and restaurant onboarding
3. branch and menu management
4. checkout session flow
5. payment initiation and verification
6. order orchestration
7. delivery assignment core
8. support and settlement records

### Important backend rule

Implement business validation in service layer, not only in routes.

## Phase 4: Customer App MVP

### Goal

Build the first consumer-facing ordering flow.

### Recommended customer app order

1. auth and onboarding
2. location selection and saved addresses
3. restaurant discovery
4. menu and item detail
5. cart
6. checkout
7. order tracking
8. notifications and review

### Important note

Customer app should be built after checkout and order orchestration are stable enough.

## Phase 5: Delivery App MVP

### Goal

Build rider operations after order dispatch flow is stable.

### Recommended delivery app order

1. phone auth
2. online / offline state
3. assignment list
4. assignment accept / reject
5. pickup flow
6. delivery flow
7. issue reporting
8. earnings summary

### Important note

Realtime and live location behavior should be introduced carefully here.

## Phase 6: Admin Web MVP

### Goal

Build operations and control surfaces for platform management.

### Recommended admin web order

1. login and role access
2. restaurant approval flow
3. rider approval flow
4. order monitoring
5. support ticket management
6. refund and settlement oversight
7. voucher management
8. delivery zone management

## Phase 7: Realtime Layer

### Goal

Add realtime behavior after core APIs and state models are stable.

### Recommended order

1. owner web incoming order push
2. customer order status updates
3. rider assignment updates
4. rider live location
5. nearby notification
6. admin critical alerts

### Important note

Use polling fallback from the start even if websocket is added later.

## Phase 8: QA and Production Hardening

### Goal

Prepare system for real-world business usage.

### Tasks

- role and permission testing
- status transition testing
- pricing and voucher testing
- checkout and payment retry testing
- support and dispute scenario testing
- performance optimization
- error handling audit
- logging and monitoring plan

## Recommended Milestone Structure

## Milestone 1

Shared setup + dummy data foundation

## Milestone 2

Restaurant-owner web operational MVP with dummy data

## Milestone 3

Backend core with auth, menu, checkout session, and order orchestration

## Milestone 4

Customer app ordering MVP

## Milestone 5

Delivery app operational MVP

## Milestone 6

Admin web operational MVP

## Milestone 7

Realtime, testing, hardening, and production readiness

## Recommended Immediate Next Implementation Step

Since your current priority is restaurant-owner web, the best immediate implementation sequence is:

1. create project structure
2. create shared dummy data foundation
3. scaffold owner web app shell
4. build orders module first

## Technical Priorities During Build

- keep performance-first mindset
- avoid unnecessary rerenders
- use scoped Zustand selectors
- keep state normalized
- use optimistic updates only where rollback is safe
- keep UI beautiful but operationally clear

## Product Priorities During Build

- speed of order handling
- clarity of status
- branch-aware operations
- verified-phone-safe checkout logic
- trust-building customer tracking

## Final Recommendation

Do not try to build all five apps in parallel from day one.

The best execution path is:

- shared foundation first
- owner web first
- backend core second
- customer and delivery next
- admin after core operations stabilize

This will give you the best balance of speed, quality, and production safety.
