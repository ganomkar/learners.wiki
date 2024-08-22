### Problem Statement: **Simple Task Manager**

#### Objective:
Develop a **Simple Task Manager** using Angular. The application should allow users to create, view, and delete tasks. The tasks will be managed in-memory using an Angular service.

#### Requirements:

1. **Task List View:**
   - Display a list of tasks with the following attributes:
     - Task Name
     - Status (Pending, Completed)
   - No filtering or sorting required.

2. **Create Task:**
   - Provide a simple form to add a new task. The form should include:
     - Task Name (Required)
     - Status (Dropdown with options: Pending, Completed)

3. **Delete Task:**
   - Implement functionality to delete a task directly from the task list.

4. **Data Management:**
   - Use an Angular service to manage the tasks in-memory. This service will handle the creation, retrieval, and deletion of tasks. The data will not persist beyond the session.

5. **Basic UI/UX:**
   - Ensure the UI is functional and user-friendly, but no advanced styling or responsiveness is required.

6. **Error Handling:**
   - Handle basic form validation (e.g., require the task name to be filled in before submission).

#### Evaluation Criteria:
- **Code Quality:** Clean, readable, and well-structured code.
- **Component Design:** Proper use of Angular components and services.
- **State Management:** Effective handling of application state with in-memory storage.
- **Basic UI/UX:** Usability of the interface, even if minimal.

#### Time Frame:
- The task should be completed within 2 hours.

### Sample Implementation of the Task Service

Here’s how the in-memory service could be implemented for this reduced scope:

```typescript
import { Injectable } from '@angular/core';

export interface Task {
  id: number;
  name: string;
  status: 'Pending' | 'Completed';
}

@Injectable({
  providedIn: 'root'
})
export class TaskService {
  private tasks: Task[] = [];
  private nextId: number = 1;

  constructor() {}

  getTasks(): Task[] {
    return this.tasks;
  }

  addTask(name: string, status: 'Pending' | 'Completed'): void {
    const newTask: Task = {
      id: this.nextId++,
      name,
      status
    };
    this.tasks.push(newTask);
  }

  deleteTask(id: number): void {
    this.tasks = this.tasks.filter(task => task.id !== id);
  }
}
```

### Simplified Component Example

Here’s how a basic component using the service could look:

```typescript
import { Component, OnInit } from '@angular/core';
import { Task, TaskService } from './task.service';

@Component({
  selector: 'app-task-list',
  template: `
    <div>
      <h2>Task List</h2>
      <ul>
        <li *ngFor="let task of tasks">
          {{ task.name }} - {{ task.status }}
          <button (click)="deleteTask(task.id)">Delete</button>
        </li>
      </ul>

      <h2>Add Task</h2>
      <form (ngSubmit)="onSubmit()">
        <input [(ngModel)]="taskName" name="taskName" placeholder="Task Name" required>
        <select [(ngModel)]="taskStatus" name="taskStatus">
          <option value="Pending">Pending</option>
          <option value="Completed">Completed</option>
        </select>
        <button type="submit">Add Task</button>
      </form>
    </div>
  `
})
export class TaskListComponent implements OnInit {
  tasks: Task[] = [];
  taskName: string = '';
  taskStatus: 'Pending' | 'Completed' = 'Pending';

  constructor(private taskService: TaskService) {}

  ngOnInit(): void {
    this.tasks = this.taskService.getTasks();
  }

  onSubmit(): void {
    if (this.taskName.trim()) {
      this.taskService.addTask(this.taskName, this.taskStatus);
      this.tasks = this.taskService.getTasks();
      this.taskName = '';
    }
  }

  deleteTask(id: number): void {
    this.taskService.deleteTask(id);
    this.tasks = this.taskService.getTasks();
  }
}
```

### Summary:
This reduced scope focuses on core Angular skills—component creation, service injection, and basic data binding—without the overhead of advanced features like editing, filtering, or responsiveness. The candidate should be able to complete this task within 2 hours.