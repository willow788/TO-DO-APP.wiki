# How It Works

This page explains the internal structure of the Cute To-Do App and how the different parts of the project work together. The app is built entirely with HTML, CSS, and JavaScript, and all data is stored locally in the browser.

## Overview

The app follows a simple flow:

User interacts with the interface → JavaScript updates the task list → The updated data is saved to localStorage → The UI refreshes to display the latest state.

There is no backend or database. Everything runs in the browser.

## HTML Structure

The HTML file defines the main sections of the app, including:

• Input fields for adding tasks and due dates
• Buttons for adding and managing tasks
• A list container where tasks are displayed
• Filter and search controls
• A toggle for switching between light and dark mode

Each task is represented as an item in the task list with its own text, status, and controls.

## CSS Styling

The CSS file styles the entire UI, including:

• Layout and spacing
• Light and dark themes
• Responsive design for different screen sizes
• Visual feedback for completed tasks

Theme switching is handled by applying different classes to the page, which update the colors and styles.

## JavaScript Logic

The JavaScript file is responsible for all app behavior and data handling.

### Task Creation

When you add a task, JavaScript:

1. Reads the input text and due date
2. Creates a task object
3. Stores it in an array
4. Saves the updated array to localStorage
5. Renders the task on the screen

### Rendering Tasks

The render function loops through all tasks and displays them in the list. It also applies:

• Completion status
• Due date
• Any active filters or search terms

### Editing and Deleting

When you edit or delete a task:

• The task object in the array is updated or removed
• The change is saved to localStorage
• The list is re-rendered

### Marking Tasks Complete

Toggling a checkbox updates the task’s completed property, which changes both:

• The UI style
• The stored data

### Filters and Search

Filters work by temporarily narrowing down which tasks are shown based on their status. Search does the same using the task text.

The actual data always remains intact in memory and localStorage.

### LocalStorage

All tasks are stored using the browser’s localStorage feature. This ensures:

• Tasks persist after reload
• The data stays on the user’s device
• No internet connection is required

When the app loads, it reads the stored data and restores the task list and theme.

## Dark Mode Handling

The selected theme is saved in localStorage. When the app starts, it checks the saved value and applies the correct theme automatically.

