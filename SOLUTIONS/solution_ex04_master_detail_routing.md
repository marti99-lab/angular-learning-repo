# EXERCISE 04) MASTER / DETAIL ROUTING — SOLUTION (USEFUL VERSION)

This solution assumes you already have:
- Items list page at /items (Exercise 03)
Now we add:
- /items/:id detail page
- "not found" handling
- "back to list" link

1) Files / paths
----------------
A) Create:
- src/app/features/items/item-detail-page.component.ts

B) Edit:
- src/app/app.routes.ts
- src/app/features/items/items-list-page.component.ts (link to detail)

2) Detail component
-------------------
Path: src/app/features/items/item-detail-page.component.ts

```ts
import { Component, computed, signal } from '@angular/core';
import { ActivatedRoute, RouterLink } from '@angular/router';

type Item = {
  id: number;
  name: string;
  category: string;
  createdAt: string;
};

const DEMO_ITEMS: Item[] = [
  { id: 1, name: 'Alpha', category: 'A', createdAt: '2026-01-01' },
  { id: 2, name: 'Beta', category: 'B', createdAt: '2026-01-05' },
  { id: 3, name: 'Gamma', category: 'A', createdAt: '2026-02-01' },
  { id: 4, name: 'Delta', category: 'C', createdAt: '2026-02-10' }
];

@Component({
  standalone: true,
  imports: [RouterLink],
  template: `
    <h1>Item detail</h1>

    @if (item() === null) {
      <p>Not found.</p>
    } @else {
      <div class="card">
        <div><b>Id:</b> {{ item()!.id }}</div>
        <div><b>Name:</b> {{ item()!.name }}</div>
        <div><b>Category:</b> {{ item()!.category }}</div>
        <div><b>Created:</b> {{ item()!.createdAt }}</div>
      </div>
    }

    <p>
      <a routerLink="/items">Back to list</a>
    </p>
  `,
  styles: [`
    .card { border: 1px solid #ddd; border-radius: 8px; padding: 12px; max-width: 420px; }
  `]
})
export class ItemDetailPageComponent {
  private id = signal<number | null>(null);

  item = computed(() => {
    const id = this.id();
    if (id === null) return null;
    return DEMO_ITEMS.find(x => x.id === id) ?? null;
  });

  constructor(route: ActivatedRoute) {
    const param = route.snapshot.paramMap.get('id');
    const parsed = Number(param);
    this.id.set(Number.isFinite(parsed) ? parsed : null);
  }
}
```

3) Routes
---------
Path: src/app/app.routes.ts

Add import:
```ts
import { ItemDetailPageComponent } from './features/items/item-detail-page.component';
```

Add route:
```ts
{ path: 'items/:id', component: ItemDetailPageComponent },
```

Full minimal route example:
```ts
{ path: 'items', component: ItemsListPageComponent },
{ path: 'items/:id', component: ItemDetailPageComponent },
```

4) Link from list -> detail
---------------------------
Path: src/app/features/items/items-list-page.component.ts

Change the Name column to a link:
```html
<td><a [routerLink]="['/items', item.id]">{{ item.name }}</a></td>
```

Notes
-----
If you already have an ItemsService, replace DEMO_ITEMS with that service.
This file keeps it standalone so the exercise works even without backend/services.

Acceptance checklist
--------------------
- [x] /items shows list
- [x] clicking navigates to /items/:id
- [x] detail reads route param
- [x] invalid id shows "Not found."
- [x] back button/link exists
