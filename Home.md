# Leetcode planner requirement

## Features Overview

This application offers several features to enhance productivity and organization, including to-do and redo tasks, a stopwatch, collections and subcollections, and an AI chat for recommendations based on to-do history.

---

## 1. To-Do + Redo

### 1.a. To-Do

- **Create To-Do**: Users can create a new to-do task with a title, description, due date, and priority level.
- **Read To-Do**: Users can view all their to-do tasks in a list format.
- **Update To-Do**: Users can edit the details of any existing to-do task.
- **Delete To-Do**: Users can delete a to-do task when it is no longer needed.

### 1.b. Redo

- **Redo Task**: Allows users to add another to-do for the next period (e.g., daily, weekly, monthly).
- **Automatic Scheduling**: Users can set tasks to automatically redo after a specified period.

---

## 2. Stopwatch

- **Start/Stop Stopwatch**: Users can start and stop a stopwatch for tracking time spent on tasks.
- **Lap Times**: Users can record lap times.
- **Reset Stopwatch**: Users can reset the stopwatch to zero.

---

## 3. Collection + Subcollection

### 3.a. CRUD Operations for Collections

- **Create Collection**: Users can create a new collection to group related tasks.
- **Read Collection**: Users can view all collections and their contents.
- **Update Collection**: Users can edit the details of any existing collection.
- **Delete Collection**: Users can delete a collection when it is no longer needed.
- **Add to To-Do**: Users can add tasks from a collection to their main to-do list.

### 3.b. Subcollections

- **CRUD Operations for Subcollections**: Users can create, read, update, and delete subcollections within a collection.
- **Copy to Another Collection**: Users can copy subcollections to another collection for better organization.

### 3.c. Order Management

- **Pin Items**: Users can pin important items to the top of the list.
- **Drag and Drop (DND)**:: Users can reorder items within collections and subcollections using drag and drop functionality.
- **Order Recording**: The order of items in collections and subcollections should be recorded and preserved.

---

## 4. AI Chat

### 4.a. AI Collection

#### 4.a.i. Prompt and Response

- **Prompt**: The AI will provide recommendations based on the user's to-do history.
- **Response Schema**: The response will follow the schema [nameslug], providing similar items that are refreshable and challenging tasks that may take longer to solve.
