README (Angular_Learning_Repo)
=============================

0) What this repo is
--------------------
This is my Angular learning repository.
Goal: learn Angular step by step by building small features and keeping notes in the same place.
No fancy tutorial talk. Just: do, break, fix, learn.

1) Requirements (what I use)
----------------------------
- Node.js (LTS recommended)
- npm
- Angular CLI
- VS Code or Visual Studio (works, but VS Code is easier for Angular)
- Git

2) Create / Run the project
---------------------------
2.1) Install Angular CLI (global)
- npm install -g @angular/cli

2.2) Create project (example)
- ng new angular-learning --routing --style=css
  (If you prefer SCSS, change --style=scss)

2.3) Run dev server
- cd angular-learning
- ng serve
- Open: http://localhost:4200

2.4) Build
- ng build

3) Repo structure (how I keep it clean)
---------------------------------------
[ROOT]
  README.txt (this file)
  NOTES/
    01_basics.txt
    02_components.txt
    03_routing.txt
    04_http_and_api.txt
    05_rxjs.txt
    06_forms.txt
    07_testing.txt
    99_debugging_common_errors.txt
  EXERCISES/
    01_counter_app.txt
    02_todo_list.txt
    03_table_filter_sort.txt
    04_master_detail_routing.txt
    05_http_client_demo.txt
  angular-learning/   (the actual Angular project, created via ng new)
    src/
      app/
        core/
        shared/
        features/
      environments/

Rules:
- core/ = singletons (services, interceptors, guards)
- shared/ = reusable components/pipes/directives
- features/ = real app features (pages, list/detail, etc.)
- keep each exercise as a commit (so I can go back)

4) Learning plan (in the right order)
-------------------------------------
4.1) Basics (1 day)
[ ] What is Angular actually doing
[ ] How the app starts (main.ts, bootstrap)
[ ] What a component is
[ ] Template syntax: {{ }}, [prop], (event)
[ ] *ngIf, *ngFor
[ ] Simple styling

4.2) Components (1-2 days)
[ ] Create components
[ ] Input / Output (data in, events out)
[ ] Lifecycle: ngOnInit, ngOnDestroy
[ ] ChangeDetection basic idea (what causes refresh)

4.3) Routing (1 day)
[ ] Routes, router-outlet
[ ] Route params and query params
[ ] Master -> Detail page (list click -> detail route)
[ ] 404 route (wildcard)

4.4) Services + DI (Dependency Injection) (1 day)
[ ] Service class
[ ] providedIn: 'root'
[ ] Inject service into component
[ ] Keep UI logic in component, keep business logic in service

4.5) HTTP + API (1-2 days)
[ ] HttpClient GET/POST
[ ] DTO interfaces (no any)
[ ] Error handling
[ ] Loading state
[ ] CORS basics (backend topic, but I should understand it)

4.6) RxJS (this is the real Angular power) (2-4 days)
[ ] Observable vs Promise
[ ] subscribe vs async pipe
[ ] map, tap
[ ] switchMap (very important)
[ ] catchError, finalize
[ ] debounceTime + distinctUntilChanged (for search)
[ ] combineLatest / forkJoin (multiple requests)

4.7) Forms (1-2 days)
[ ] Template driven forms (quick)
[ ] Reactive forms (the real one)
[ ] Validators
[ ] Custom validator
[ ] Form value changes with RxJS

4.8) Testing (optional but good) (1-2 days)
[ ] Unit test service
[ ] Unit test component
[ ] Mock HttpClient
[ ] Basic e2e idea

5) My main exercises (I actually build these)
---------------------------------------------
Exercise_01: Counter
- Button +1 / -1
- Reset
- Show value

Exercise_02: Todo list
- Add item
- Remove item
- Mark done
- Local storage save/load

Exercise_03: Table filter + sort
- List of items
- Filter input
- Sort by column
- trackBy for performance
- (This is a typical "real UI" thing)

Exercise_04: Master/detail routing
- /items
- /items/:id
- click on item -> navigate detail route
- handle invalid id

Exercise_05: HTTP client demo
- call a backend endpoint
- show loading + error
- show result in list
- add search input with debounceTime

6) My rules (so I don’t build spaghetti)
----------------------------------------
- No "any" in TypeScript.
- Always create interfaces for DTOs.
- UI state in component (loading/error).
- Data access in services.
- Use async pipe when possible (less manual subscribe).
- For lists: use trackBy.
- If something is slow or weird: check change detection, check RxJS operators.

7) Common problems (what I will hit)
------------------------------------
- NG5002 / template parser errors
  -> usually wrong quotes, wrong brackets, or invalid HTML in template
- CORS error
  -> not an Angular bug, it is backend headers
- "Cannot find module" / node_modules chaos
  -> delete node_modules + package-lock.json, run npm install again
- Port conflicts
  -> ng serve --port 4201

8) Commands I actually use
--------------------------
- ng version
- ng serve
- ng serve --port 4201
- ng build
- ng test
- ng generate component features/items/items-list
- ng generate service core/api/items-api

9) Git workflow for learning (simple)
-------------------------------------
- main branch = stable learning state
- each exercise is a commit block:
  [ex03] table filter working
  [ex03] add sorting
  [fix] handle nulls + loading state
- if I break it:
  git checkout -b fix/something
  fix it
  merge back

10) What I want at the end
--------------------------
- I can build a small CRUD UI.
- I understand routing and http.
- I can read RxJS code without getting lost.
- I can debug typical Angular errors fast.

END
===
