# EXERCISE 02) TODO LIST — SOLUTION (USEFUL VERSION)

This solution includes localStorage persistence (optional requirement), because it is the normal way.

1) Files / paths
----------------
A) Create:
- src/app/features/todo/todo-page.component.ts

B) Edit:
- src/app/app.routes.ts
- (optional) src/app/app.component.ts

2) Component
------------
Path: src/app/features/todo/todo-page.component.ts

```ts
import { Component, computed, signal } from '@angular/core';

type TodoItem = {
  id: number;
  text: string;
  done: boolean;
};

const STORAGE_KEY = 'angular_learning_todos_v1';

@Component({
  standalone: true,
  template: `
    <h1>Todo list</h1>

    <div class="box">
      <div class="row">
        <input
          class="input"
          type="text"
          placeholder="new todo..."
          [value]="newText()"
          (input)="onNewText(($any($event.target)).value)"
          (keydown.enter)="add()"
        />

        <button (click)="add()" [disabled]="newText().trim().length === 0">
          Add
        </button>

        <button (click)="clearDone()" [disabled]="doneCount() === 0">
          Clear done
        </button>
      </div>

      <ul class="list">
        @for (t of todos(); track t.id) {
          <li class="item">
            <label class="label">
              <input type="checkbox" [checked]="t.done" (change)="toggle(t.id)" />
              <span [class.done]="t.done">{{ t.text }}</span>
            </label>

            <button class="remove" (click)="remove(t.id)">Remove</button>
          </li>
        }
      </ul>

      <div class="footer">
        Total: {{ todos().length }} | Done: {{ doneCount() }}
      </div>
    </div>
  `,
  styles: [`
    .box { border: 1px solid #ddd; border-radius: 8px; padding: 12px; max-width: 700px; }
    .row { display: flex; gap: 8px; align-items: center; }
    .input { flex: 1; padding: 8px; }
    .list { padding-left: 18px; margin-top: 12px; }
    .item { display: flex; justify-content: space-between; align-items: center; padding: 6px 0; gap: 12px; }
    .label { display: flex; gap: 8px; align-items: center; }
    .done { text-decoration: line-through; opacity: 0.7; }
    .remove { padding: 6px 10px; }
    .footer { margin-top: 12px; opacity: 0.8; }
  `]
})
export class TodoPageComponent {
  todos = signal<TodoItem[]>(this.load());
  newText = signal('');

  doneCount = computed(() => this.todos().filter(x => x.done).length);

  onNewText(value: string) {
    this.newText.set(value ?? '');
  }

  // Requirement 2: add button adds item
  add() {
    const text = this.newText().trim();
    if (!text) return;

    const next: TodoItem = {
      id: Date.now(),
      text,
      done: false
    };

    // newest on top
    this.todos.update(list => [next, ...list]);
    this.newText.set('');
    this.save();
  }

  // Requirement 5: toggle done
  toggle(id: number) {
    this.todos.update(list =>
      list.map(x => x.id === id ? { ...x, done: !x.done } : x)
    );
    this.save();
  }

  // Requirement 4: remove item
  remove(id: number) {
    this.todos.update(list => list.filter(x => x.id !== id));
    this.save();
  }

  // helper
  clearDone() {
    this.todos.update(list => list.filter(x => !x.done));
    this.save();
  }

  // Requirement 6 (optional): save/load from localStorage
  private save() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(this.todos()));
    } catch {
      // ignore
    }
  }

  private load(): TodoItem[] {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (!raw) return [];
      const data = JSON.parse(raw) as TodoItem[];
      if (!Array.isArray(data)) return [];

      // minimal validation
      return data
        .filter(x => typeof x?.id === 'number' && typeof x?.text === 'string' && typeof x?.done === 'boolean')
        .map(x => ({ id: x.id, text: x.text, done: x.done }));
    } catch {
      return [];
    }
  }
}
```

3) Route
--------
Path: src/app/app.routes.ts

Add import:
```ts
import { TodoPageComponent } from './features/todo/todo-page.component';
```

Add route:
```ts
{ path: 'todo', component: TodoPageComponent },
```

4) Optional: navigation link
----------------------------
Path: src/app/app.component.ts

Add:
```html
<a routerLink="/todo" routerLinkActive="active">Todo</a>
```

Acceptance checklist
--------------------
- [x] Add item works
- [x] Remove item works
- [x] Toggle done works
- [x] Refresh keeps todos (localStorage)
- [x] No any types
