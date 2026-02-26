# EXERCISE 01) COUNTER APP — SOLUTION (USEFUL VERSION)

This solution is written for a normal Angular repo with standalone components and routing.
It includes:
- the component file (copy/paste)
- the route entry
- optional: navigation link

1) Files / paths
----------------
A) Create:
- src/app/features/counter/counter-page.component.ts

B) Edit:
- src/app/app.routes.ts
- (optional) src/app/app.component.ts

2) Component
------------
Path: src/app/features/counter/counter-page.component.ts

```ts
import { Component, computed, signal } from '@angular/core';

@Component({
  standalone: true,
  template: `
    <h1>Counter</h1>

    <div class="box">
      <div class="value">Value: {{ value() }}</div>

      <div class="row">
        <button (click)="inc()">+1</button>

        <button (click)="dec()" [disabled]="isDecDisabled()">
          -1
        </button>

        <button (click)="reset()">Reset</button>
      </div>
    </div>
  `,
  styles: [`
    .box { border: 1px solid #ddd; border-radius: 8px; padding: 12px; max-width: 360px; }
    .value { font-weight: 700; margin-bottom: 12px; }
    .row { display: flex; gap: 8px; }
    button { padding: 8px 10px; }
  `]
})
export class CounterPageComponent {
  // Requirement 1: show a number
  value = signal(0);

  // Requirement 5 (optional): disable -1 if value is 0
  isDecDisabled = computed(() => this.value() <= 0);

  // Requirement 2: button +1
  inc() { this.value.update(v => v + 1); }

  // Requirement 3: button -1
  // (keeps value >= 0)
  dec() { this.value.update(v => Math.max(0, v - 1)); }

  // Requirement 4: button reset
  reset() { this.value.set(0); }
}
```

3) Route
--------
Path: src/app/app.routes.ts

Add import near the top:
```ts
import { CounterPageComponent } from './features/counter/counter-page.component';
```

Add route (example):
```ts
{ path: 'counter', component: CounterPageComponent },
```

4) Optional: add navigation link
--------------------------------
Path: src/app/app.component.ts

Add in your nav:
```html
<a routerLink="/counter" routerLinkActive="active">Counter</a>
```

Acceptance checklist
--------------------
- [x] Value visible
- [x] +1 works
- [x] -1 works
- [x] Reset works
- [x] -1 disabled at 0
- [x] No console errors
