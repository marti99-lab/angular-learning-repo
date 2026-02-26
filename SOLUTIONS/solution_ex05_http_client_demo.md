# EXERCISE 05) HTTP CLIENT DEMO — SOLUTION (USEFUL VERSION)

This solution shows:
- HttpClient service
- DTO interface
- loading + error + result state
- optional: search input with debounce (RxJS)
- optional: interceptor example (add header)

It uses a public test API (jsonplaceholder) so it runs instantly.
Later you replace the URL with your own backend endpoint.

1) Files / paths
----------------
A) Create:
- src/app/features/http-demo/http-demo.service.ts
- src/app/features/http-demo/http-demo-page.component.ts

Optional (interceptor):
- src/app/core/http/demo-header.interceptor.ts

B) Edit:
- src/app/app.routes.ts
- src/main.ts (ONLY if you add interceptor manually)
- (optional) src/app/app.component.ts (nav link)

2) Service + DTO
----------------
Path: src/app/features/http-demo/http-demo.service.ts

```ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export interface PostDto {
  userId: number;
  id: number;
  title: string;
  body: string;
}

@Injectable({ providedIn: 'root' })
export class HttpDemoService {
  private readonly baseUrl = 'https://jsonplaceholder.typicode.com';

  constructor(private readonly http: HttpClient) {}

  getPosts(): Observable<PostDto[]> {
    return this.http.get<PostDto[]>(`${this.baseUrl}/posts`);
  }

  // Optional search (server side depends on API; if your API supports it, good)
  searchPosts(query: string): Observable<PostDto[]> {
    return this.http.get<PostDto[]>(`${this.baseUrl}/posts?q=${encodeURIComponent(query)}`);
  }
}
```

3) Page component (clean state handling + debounce search)
----------------------------------------------------------
Path: src/app/features/http-demo/http-demo-page.component.ts

```ts
import { Component, OnDestroy, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { Subject, debounceTime, distinctUntilChanged, switchMap, catchError, finalize, of, takeUntil, tap } from 'rxjs';
import { HttpDemoService, PostDto } from './http-demo.service';

@Component({
  standalone: true,
  imports: [FormsModule],
  template: `
    <h1>HTTP demo</h1>

    <div class="toolbar">
      <button (click)="load()">Load</button>

      <input
        class="input"
        type="text"
        placeholder="search (optional)..."
        [(ngModel)]="searchText"
        (ngModelChange)="onSearchChange($event)"
      />
    </div>

    @if (loading()) { <p>Loading...</p> }
    @if (error()) { <p class="err">Error: {{ error() }}</p> }

    <ul>
      @for (p of posts(); track p.id) {
        <li class="item">
          <div class="title">{{ p.title }}</div>
          <div class="body">{{ p.body }}</div>
        </li>
      }
    </ul>
  `,
  styles: [`
    .toolbar { display: flex; gap: 12px; align-items: center; margin-bottom: 12px; }
    .input { flex: 1; max-width: 420px; padding: 8px; }
    .err { color: #b00020; }
    .item { margin-bottom: 10px; }
    .title { font-weight: 700; }
    .body { opacity: 0.85; }
  `]
})
export class HttpDemoPageComponent implements OnDestroy {
  posts = signal<PostDto[]>([]);
  loading = signal(false);
  error = signal<string | null>(null);

  searchText = '';

  private readonly destroy$ = new Subject<void>();
  private readonly search$ = new Subject<string>();

  constructor(private readonly api: HttpDemoService) {
    // Optional: search stream with debounce + latest request wins (switchMap)
    this.search$
      .pipe(
        debounceTime(300),
        distinctUntilChanged(),
        tap(() => {
          this.loading.set(true);
          this.error.set(null);
        }),
        switchMap(q =>
          this.api.searchPosts(q).pipe(
            catchError(err => {
              this.error.set(this.toMessage(err));
              return of([] as PostDto[]);
            }),
            finalize(() => this.loading.set(false))
          )
        ),
        takeUntil(this.destroy$)
      )
      .subscribe(data => this.posts.set(data));
  }

  // Requirement: show loading state + error state + result list
  load() {
    this.loading.set(true);
    this.error.set(null);

    this.api.getPosts()
      .pipe(
        catchError(err => {
          this.error.set(this.toMessage(err));
          return of([] as PostDto[]);
        }),
        finalize(() => this.loading.set(false)),
        takeUntil(this.destroy$)
      )
      .subscribe(data => this.posts.set(data));
  }

  // Optional search
  onSearchChange(value: string) {
    const v = (value ?? '').trim();
    if (v.length === 0) {
      this.load();
      return;
    }
    this.search$.next(v);
  }

  private toMessage(err: unknown): string {
    if (typeof err === 'string') return err;
    if (err && typeof err === 'object' && 'message' in err) return String((err as any).message);
    return 'Request failed';
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

4) Route
--------
Path: src/app/app.routes.ts

Add import:
```ts
import { HttpDemoPageComponent } from './features/http-demo/http-demo-page.component';
```

Add route:
```ts
{ path: 'http-demo', component: HttpDemoPageComponent },
```

5) Ensure HttpClient is provided
--------------------------------
If your app uses standalone bootstrap, you typically have this in src/main.ts:

```ts
import { provideHttpClient } from '@angular/common/http';

bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient()
  ]
});
```

If your repo already has `provideHttpClient(...)` you are done.

6) Optional: interceptor example (adds a header)
------------------------------------------------
A) Create interceptor file:
Path: src/app/core/http/demo-header.interceptor.ts

```ts
import { HttpInterceptorFn } from '@angular/common/http';

export const demoHeaderInterceptor: HttpInterceptorFn = (req, next) => {
  const cloned = req.clone({
    setHeaders: {
      'X-Demo-Header': 'AngularLearning'
    }
  });

  return next(cloned);
};
```

B) Register it in src/main.ts (example):
```ts
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { demoHeaderInterceptor } from './app/core/http/demo-header.interceptor';

bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(withInterceptors([demoHeaderInterceptor]))
  ]
});
```

7) Optional: navigation link
----------------------------
Path: src/app/app.component.ts

Add:
```html
<a routerLink="/http-demo" routerLinkActive="active">HTTP demo</a>
```

Acceptance checklist
--------------------
- [x] service uses HttpClient
- [x] DTO interface exists
- [x] loading shown while request runs
- [x] error shown on failure
- [x] result list shown on success
- [x] no subscription leaks (takeUntil + destroy)
