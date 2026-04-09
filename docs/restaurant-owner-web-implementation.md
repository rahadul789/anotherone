# Restaurant Owner Web Implementation Guide

## Purpose

This document is the implementation-level guide for the Restaurant-owner web application.

It translates the product and business documentation into a practical build plan for code.

It answers:

- how the app should be structured
- what folders and modules should exist
- how routing should be organized
- how global state and server state should be handled
- how dummy data should be used now
- how backend integration should happen later
- what should be built first

This document should guide actual implementation.

## Implementation Goal

Build a production-minded, fast, modern, operationally clear restaurant dashboard that starts with dummy data and later migrates cleanly to real backend data.

## Technology Direction For This App

- React + Vite
- TypeScript
- React Router DOM
- shadcn/ui
- Zustand for global client state
- TanStack Query for server state and caching later
- Socket.IO later for realtime updates

## Core State Strategy

Use the right tool for the right state type.

### Zustand

Use Zustand for:

- auth UI context if needed locally
- sidebar and layout UI state
- filters that are app-wide
- selected branch context
- local feature UI state that multiple components share
- realtime UI flags if useful

### TanStack Query

Use TanStack Query for:

- orders
- menu
- reports
- reviews
- staff
- settings data from backend later

### Important Rule

Do not use Zustand as a replacement for server cache.
Use Zustand for app/global client state, and TanStack Query for fetched data.

## Development Phases For This App

Recommended implementation order:

1. app shell and route foundation
2. design tokens and shared UI utilities
3. shared dummy data integration
4. orders module
5. menu module
6. availability module
7. dashboard
8. reports
9. staff
10. settings

## Why Orders First

Orders are the highest-value operational flow.
They validate:

- order status display
- action buttons
- timers
- branch filtering
- urgency styling
- core dashboard relevance

## App Architecture

## Recommended `src` structure

```txt
src/
  app/
    providers/
    router/
  components/
    layout/
    shared/
    ui/
  features/
    auth/
    dashboard/
    orders/
    menu/
    availability/
    reports/
    staff/
    settings/
  lib/
    constants/
    formatters/
    mappers/
    utils/
  store/
  hooks/
  types/
  data/
```

## Folder Responsibilities

### `app/`

App-level wiring:

- providers
- router
- app bootstrap

### `components/layout/`

Reusable layout pieces:

- sidebar
- topbar
- page shell
- filters bar

### `components/shared/`

Cross-feature presentational components:

- status badges
- data cards
- empty states
- page headers
- loading states

### `features/`

Feature-owned modules.
Each feature should contain its own:

- pages
- components
- hooks
- schemas if needed
- mappers

### `store/`

Zustand stores and selectors.

### `data/`

Temporary owner-web-facing dummy data adapters.

## Route Structure

Recommended initial routes:

```txt
/login

/dashboard
/orders
/orders/:orderId

/menu
/menu/categories
/menu/items
/menu/addons
/menu/variants
/menu/items/new
/menu/items/:itemId/edit

/availability

/reports
/reports/sales
/reports/orders
/reports/items
/reports/settlements

/staff
/staff/new
/staff/:staffId

/settings
/settings/store-profile
/settings/hours
/settings/branch
/settings/payment-info
/settings/payouts
```

## Layout Structure

### App shell should contain

- sidebar
- topbar
- content container
- optional branch switcher
- theme toggle if kept

### Topbar should support

- page title
- branch context
- quick search later
- notification button later
- profile menu later

## Branch Handling In UI

### MVP rule

- if only one branch exists, auto-select it
- if multiple branches exist, allow controlled branch switching

### Recommended Zustand state

```ts
type BranchContextState = {
  selectedBranchId: string | null;
  setSelectedBranchId: (branchId: string) => void;
};
```

## Design Direction For Implementation

This app should not look like a generic admin panel.

### Visual direction

- warm, modern, colorful
- clear hierarchy
- operational urgency when needed
- elegant spacing
- rounded cards and panels
- distinct status colors

### UX rule

Orders page clarity is more important than decorative complexity.

## Global UI Components To Build Early

Recommended early shared components:

- `PageShell`
- `PageHeader`
- `SummaryCard`
- `StatusBadge`
- `InfoRow`
- `EmptyState`
- `SectionCard`
- `FilterBar`
- `SearchInput`
- `UrgencyTimer`

## Orders Feature Implementation

## Purpose

Implement the most important business workflow first.

## Recommended internal structure

```txt
features/orders/
  components/
  pages/
  hooks/
  utils/
  types.ts
```

## Pages

- `OrdersPage`
- `OrderDetailsPage`

## Important components

- orders toolbar
- orders status tabs
- order list
- order row or order card
- order details summary
- order actions panel
- order timeline

## Orders UI requirements

- pending confirmation must feel urgent
- timers must be obvious
- action buttons must be visible without hunting
- filters must be fast
- badges must be readable instantly

## Orders Data Strategy

### Now

- use shared dummy data adapters

### Later

- replace with TanStack Query `useQuery`
- actions use `useMutation`
- invalidation or optimistic flow only where safe

## Menu Feature Implementation

## Sections

- categories
- items
- addons
- variants

## Important behavior

- restaurant-level menu
- branch-aware availability override
- variants and addons modeled separately

## Key components

- category list
- item table or cards
- item form
- addon group form
- variant group form
- quick availability toggle

## Availability Feature Implementation

## Purpose

Fast operational control.

## Required controls

- branch open/close
- busy mode
- item availability override

## UX rule

This screen must feel fast, low-friction, and usable under pressure.

## Dashboard Feature Implementation

## Purpose

Quick overview, not heavy analytics.

## MVP widgets

- today orders
- today revenue
- pending confirmation count
- ready for pickup count
- average prep time
- rejected orders
- popular items

## Reports Feature Implementation

## Sections

- sales
- orders
- items
- settlements

## MVP rule

Use practical summaries and tables first.
Do not overbuild charts early.

## Staff Feature Implementation

## Purpose

Manage branch-aware staff access.

## Required functionality

- list staff
- create staff
- deactivate staff
- assign permissions
- assign branch scope

## Settings Feature Implementation

## Sections

- store profile
- hours
- branch
- payment info
- payouts

## Important rule

Settings should be permission-aware and not expose unsafe admin actions.

## Zustand Store Plan

Recommended stores:

### `useUiStore`

- sidebar open/close
- layout preferences
- active dialogs if needed

### `useBranchStore`

- selected branch
- branch switching

### `useOrderFiltersStore`

- status filter
- date filter
- search input

### `useRealtimeStore`

- realtime connection status
- incoming order pulse state later

## Important Zustand Rule

Always use selectors.
Do not subscribe whole components to whole store objects unless necessary.

## Dummy Data Integration Plan

### Current phase

Create owner-web adapters over shared dummy data.

Examples:

- `getOwnerOrders`
- `getOrderDetails`
- `getMenuItemsByRestaurant`
- `getDashboardStats`
- `getStaffByRestaurant`

### Adapter rule

UI components should consume adapted view models, not raw large objects everywhere.

## TanStack Query Migration Plan

When backend starts:

1. keep feature hooks API shape stable
2. replace dummy adapters inside hooks with real query functions
3. keep component props mostly unchanged

### Example direction

- `useOrdersList()`
- `useOrderDetails(orderId)`
- `useMenuItems()`
- `useDashboardSummary()`

### Mutation direction

- `useAcceptOrder()`
- `useRejectOrder()`
- `useMarkPreparing()`
- `useMarkReady()`

## Realtime Integration Plan

Not for first code pass, but structure should anticipate it.

### Later realtime targets

- incoming orders
- order status changes
- rider arrived event

### Socket.IO integration points

- app provider layer
- orders feature subscription hook
- connection status indicator

## Performance Rules For This App

- keep lists paginated or segmented
- derive view models outside heavy render paths
- avoid unnecessary rerenders with Zustand selectors
- keep table rows or order cards memo-safe only where justified
- lazy-load low-priority routes later if needed
- keep animations lightweight

## Styling and UI Rules

- use consistent spacing scale
- use strong status color mapping
- use concise action labels
- use skeletons instead of heavy spinners where possible
- avoid clutter in dense screens

## Error and Loading Rules

Every data screen should support:

- loading state
- empty state
- error state
- retry action

## File Naming Direction

- components: `PascalCase.tsx`
- hooks: `useSomething.ts`
- stores: `useSomethingStore.ts`
- utils: `camelCase.ts`
- route pages: `SomethingPage.tsx`

## Recommended Initial Build Output

The first real implementation pass should produce:

1. app shell
2. route map
3. sidebar + topbar
4. branch context store
5. orders pages
6. order detail page
7. shared status and card components
8. dummy-data-backed feature hooks

## Recommended Immediate Coding Step

Start by implementing:

1. router foundation
2. app shell
3. page shell components
4. orders module skeleton

## Final Recommendation

Do not jump into many modules at once.

Build this app in this order:

- app shell
- orders
- menu
- availability
- dashboard
- reports
- staff
- settings

This will give the fastest useful progress with the least rework.
