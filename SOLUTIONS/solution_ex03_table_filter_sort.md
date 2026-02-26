# EXERCISE 03) TABLE FILTER + SORT — SOLUTION (USEFUL VERSION)

This solution uses a list page (table) and a simple local data array.
It also includes trackBy via `@for (...; track item.id)`.

1) Files / paths
----------------
A) Create:
- src/app/features/items/items-list-page.component.ts

Optional (cleaner):
- src/app/core/items.local.ts (if you want the data separated)

B) Edit:
- src/app/app.routes.ts

2) Component
------------
Path: src/app/features/items/items-list-page.component.ts

```ts
import { Component, computed, signal } from '@angular/core';

type Item = {
  id: number;
  name: string;
  category: string;
  createdAt: string; // ISO or just 'YYYY-MM-DD'
};

type SortKey = keyof Item;
type SortDir = 'asc' | 'desc';

@Component({
  standalone: true,
  template: `
    <h1>Items</h1>

    <div class="toolbar">
      <input
        class="input"
        type="text"
        placeholder="filter by name..."
        [value]="filterText()"
        (input)="onFilter(($any($event.target)).value)"
      />
    </div>

    <table class="table">
      <thead>
        <tr>
          <th (click)="toggleSort('id')">Id {{ sortLabel('id') }}</th>
          <th (click)="toggleSort('name')">Name {{ sortLabel('name') }}</th>
          <th (click)="toggleSort('category')">Category {{ sortLabel('category') }}</th>
          <th (click)="toggleSort('createdAt')">Created {{ sortLabel('createdAt') }}</th>
        </tr>
      </thead>

      <tbody>
        @for (item of viewItems(); track item.id) {
          <tr>
            <td>{{ item.id }}</td>
            <td>{{ item.name }}</td>
            <td>{{ item.category }}</td>
            <td>{{ item.createdAt }}</td>
          </tr>
        }
      </tbody>
    </table>

    @if (viewItems().length === 0) {
      <p>No results.</p>
    }
  `,
  styles: [`
    .toolbar { margin-bottom: 12px; }
    .input { width: 260px; padding: 8px; }
    .table { width: 100%; border-collapse: collapse; }
    th, td { border-bottom: 1px solid #eee; padding: 8px; text-align: left; }
    th { cursor: pointer; user-select: none; }
  `]
})
export class ItemsListPageComponent {
  private readonly items = signal<Item[]>([
    { id: 1, name: 'Alpha', category: 'A', createdAt: '2026-01-01' },
    { id: 2, name: 'Beta', category: 'B', createdAt: '2026-01-05' },
    { id: 3, name: 'Gamma', category: 'A', createdAt: '2026-02-01' },
    { id: 4, name: 'Delta', category: 'C', createdAt: '2026-02-10' }
  ]);

  filterText = signal('');
  sortKey = signal<SortKey>('id');
  sortDir = signal<SortDir>('asc');

  viewItems = computed(() => {
    const filter = this.filterText().trim().toLowerCase();
    const key = this.sortKey();
    const dir = this.sortDir();

    let data = this.items();

    // Requirement 2: filter input (by name)
    if (filter.length > 0) {
      data = data.filter(x => x.name.toLowerCase().includes(filter));
    }

    // Requirement 3: sorting toggle
    return [...data].sort((a, b) => {
      const av = a[key];
      const bv = b[key];
      if (av < bv) return dir === 'asc' ? -1 : 1;
      if (av > bv) return dir === 'asc' ? 1 : -1;
      return 0;
    });
  });

  onFilter(value: string) {
    this.filterText.set(value ?? '');
  }

  toggleSort(key: SortKey) {
    if (this.sortKey() === key) {
      this.sortDir.set(this.sortDir() === 'asc' ? 'desc' : 'asc');
      return;
    }
    this.sortKey.set(key);
    this.sortDir.set('asc');
  }

  sortLabel(key: SortKey): string {
    if (this.sortKey() !== key) return '';
    return this.sortDir() === 'asc' ? '(asc)' : '(desc)';
  }
}
```

3) Route
--------
Path: src/app/app.routes.ts

Add import:
```ts
import { ItemsListPageComponent } from './features/items/items-list-page.component';
```

Add route:
```ts
{ path: 'items', component: ItemsListPageComponent },
```

Acceptance checklist
--------------------
- [x] Table shows items
- [x] Filter works instantly
- [x] Sorting toggles on header clicks
- [x] trackBy exists (track item.id)
