# Angular Learning Repository

A personal learning repository for Angular and TypeScript.

The goal is to learn Angular step by step by building practical features, documenting important concepts, and solving common development problems.

**Approach:** Build. Break. Fix. Learn.

## Table of Contents

- [Requirements](#1-requirements)
- [Getting Started](#2-getting-started)
- [Repository Structure](#3-repository-structure)
- [Learning Roadmap](#4-learning-roadmap)
- [Practical Exercises](#5-practical-exercises)
- [Development Guidelines](#6-development-guidelines)
- [Common Problems](#7-common-problems)
- [Angular CLI Commands](#8-angular-cli-commands)
- [Git Workflow](#9-git-workflow)
- [Learning Objectives](#10-learning-objectives)

---

## 1. Requirements

| Technology | Purpose |
|---|---|
| Node.js (LTS) | JavaScript runtime |
| npm | Package management |
| Angular CLI | Angular development tools |
| TypeScript | Programming language |
| VS Code / Visual Studio | Development environment |
| Git | Version control |

## 2. Getting Started

### Install Angular CLI

```bash
npm install -g @angular/cli
```

### Create a new Angular project

```bash
ng new angular-learning --routing --style=css
```

Alternatively, use `--style=scss` for SCSS.

### Run the development server

```bash
cd angular-learning
npm install
ng serve
```

Open `http://localhost:4200` in your browser.

### Build the application

```bash
ng build
```

## 3. Repository Structure

```text
Angular_Learning_Repo/
│
├── README.md
│
├── NOTES/
│   ├── 01_basics.txt
│   ├── 02_components.txt
│   ├── 03_routing.txt
│   ├── 04_http_and_api.txt
│   ├── 05_rxjs.txt
│   ├── 06_forms.txt
│   ├── 07_testing.txt
│   └── 99_debugging_common_errors.txt
│
├── EXERCISES/
│   ├── 01_counter_app.txt
│   ├── 02_todo_list.txt
│   ├── 03_table_filter_sort.txt
│   ├── 04_master_detail_routing.txt
│   └── 05_http_client_demo.txt
│
└── angular-learning/
    └── src/
        ├── app/
        │   ├── core/
        │   ├── shared/
        │   └── features/
        └── environments/
```

### Application Architecture

| Directory | Responsibility |
|---|---|
| `core/` | Singleton services, interceptors and guards |
| `shared/` | Reusable components, pipes and directives |
| `features/` | Application features and pages |
| `environments/` | Environment-specific configuration |

Each exercise should be documented through individual Git commits to track learning progress.

## 4. Learning Roadmap

### 4.1 Angular Basics

Estimated duration: 1 day

- [ ] Understand the Angular framework
- [ ] Application startup (`main.ts`, bootstrap)
- [ ] Component fundamentals
- [ ] Interpolation and property binding
- [ ] Event binding
- [ ] Structural directives (`*ngIf`, `*ngFor`)
- [ ] Basic component styling

### 4.2 Components

Estimated duration: 1–2 days

- [ ] Create and organize components
- [ ] Input and Output properties
- [ ] Component communication
- [ ] Lifecycle hooks (`ngOnInit`, `ngOnDestroy`)
- [ ] Change detection fundamentals

### 4.3 Routing

Estimated duration: 1 day

- [ ] Route configuration
- [ ] Router outlet
- [ ] Route parameters
- [ ] Query parameters
- [ ] Master/detail navigation
- [ ] Wildcard and 404 routes

### 4.4 Services and Dependency Injection

Estimated duration: 1 day

- [ ] Create service classes
- [ ] Understand `providedIn: 'root'`
- [ ] Inject services into components
- [ ] Separate UI and business logic

### 4.5 HTTP and API Communication

Estimated duration: 1–2 days

- [ ] HttpClient GET and POST requests
- [ ] TypeScript DTO interfaces
- [ ] HTTP error handling
- [ ] Loading states
- [ ] Understand CORS fundamentals

### 4.6 RxJS

Estimated duration: 2–4 days

- [ ] Observable vs. Promise
- [ ] Subscribe vs. async pipe
- [ ] `map` and `tap`
- [ ] `switchMap`
- [ ] `catchError` and `finalize`
- [ ] `debounceTime` and `distinctUntilChanged`
- [ ] `combineLatest` and `forkJoin`

### 4.7 Forms

Estimated duration: 1–2 days

- [ ] Template-driven forms
- [ ] Reactive forms
- [ ] Built-in validators
- [ ] Custom validators
- [ ] Form value changes with RxJS

### 4.8 Testing

Estimated duration: 1–2 days (optional)

- [ ] Service unit tests
- [ ] Component unit tests
- [ ] Mock HttpClient
- [ ] Understand end-to-end testing

## 5. Practical Exercises

| Exercise | Project | Main Topics |
|---|---|---|
| 01 | Counter Application | Components, events, state |
| 02 | Todo List | Lists, local storage |
| 03 | Table Filter and Sort | Data processing, UI performance |
| 04 | Master/Detail Routing | Navigation, route parameters |
| 05 | HTTP Client Demo | APIs, RxJS, error handling |

### Exercise 01 – Counter Application

- Increment and decrement a value
- Reset the counter
- Display the current value

### Exercise 02 – Todo List

- Add items
- Remove items
- Mark items as completed
- Save and load data using local storage

### Exercise 03 – Table Filter and Sort

- Display a list of items
- Filter items using a search input
- Sort items by column
- Use `trackBy` for efficient list rendering

### Exercise 04 – Master/Detail Routing

- Create an overview route: `/items`
- Create a detail route: `/items/:id`
- Navigate from list to detail view
- Handle invalid item IDs

### Exercise 05 – HTTP Client Demo

- Connect to a backend endpoint
- Display loading and error states
- Render API results in a list
- Implement search using `debounceTime`

## 6. Development Guidelines

- Avoid `any` in TypeScript.
- Always define interfaces for DTOs.
- Keep UI state inside components.
- Keep business logic and data access inside services.
- Prefer the async pipe over unnecessary manual subscriptions.
- Use `trackBy` for efficient list rendering.
- Investigate change detection and RxJS operators when debugging performance issues.
- Keep components small and responsibilities clearly separated.

## 7. Common Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| NG5002 | Invalid template syntax | Check brackets, quotes and HTML |
| CORS error | Missing backend headers | Check backend CORS configuration |
| Cannot find module | Missing or corrupted dependencies | Reinstall npm dependencies |
| Port conflict | Port already in use | Start Angular on another port |

### Reinstall dependencies

If a valid `package-lock.json` exists:

```bash
npm ci
```

Otherwise:

```bash
npm install
```

### Change the development server port

```bash
ng serve --port 4201
```

## 8. Angular CLI Commands

| Command | Description |
|---|---|
| `ng version` | Display Angular version information |
| `ng serve` | Start the development server |
| `ng serve --port 4201` | Start on a custom port |
| `ng build` | Build the application |
| `ng test` | Run unit tests |
| `ng generate component` | Generate a component |
| `ng generate service` | Generate a service |

### Generate a component

```bash
ng generate component features/items/items-list
```

### Generate a service

```bash
ng generate service core/api/items-api
```

## 9. Git Workflow

The `main` branch represents the stable learning state.

New features, exercises and fixes can be developed in separate branches and merged through pull requests.

### Create a feature branch

```bash
git checkout -b feature/exercise-03
```

### Example commit messages

```text
[ex03] implement table filtering
[ex03] add column sorting
[fix] handle null values and loading state
[docs] improve README documentation
```

### Create a fix branch

```bash
git checkout -b fix/something
```

Implement the fix, commit the changes and merge them back into the main branch.

## 10. Learning Objectives

- [ ] Build a complete CRUD application
- [ ] Understand Angular components and application architecture
- [ ] Implement routing and navigation
- [ ] Communicate with REST APIs
- [ ] Understand and apply RxJS operators
- [ ] Implement and validate forms
- [ ] Write basic unit tests
- [ ] Debug common Angular development problems
- [ ] Maintain a clean and structured codebase



## 11. Modern Angular Features

Additional topics for advanced Angular development:

- [ ] Standalone components
- [ ] Signals (`signal`, `computed`, `effect`)
- [ ] Modern control flow (`@if`, `@for`, `@switch`)
- [ ] Lazy loading of components and routes
- [ ] Deferred loading with `@defer`
- [ ] Signal-based inputs and outputs
- [ ] Functional guards and interceptors
- [ ] Angular DevTools and performance optimization
---

*Personal Angular learning repository – continuous learning through practical development.*
