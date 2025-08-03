# Task Management Dashboard with Real-time Updates

## Core Features:

###    Task CRUD Operations
        Create, read, update, and delete tasks
        Mark tasks as complete/incomplete
        Set priority levels (high, medium, low)
        Add due dates and tags
###    Real-time Features with HTMX
        Live search/filtering without page reload
        Inline editing of tasks
        Drag-and-drop to reorder tasks
        Auto-save changes
        Progress indicators for async operations

## Go Backend:

    HTTP routing and middleware (using net/http)
    Template rendering with Go's html/template
    Database operations (SQLite)
    Session management and authentication
    WebSocket connections for real-time updates
    RESTful API design
    Error handling and logging

## Frontend with HTMX:

    Server-side rendering with partial updates
    HTMX attributes (hx-get, hx-post, hx-trigger, hx-swap)
    Progressive enhancement
    Form handling without JavaScript
    Polling for updates
    Out-of-band swaps for notifications

### Tailwind CSS:

    Responsive grid layouts
    Custom color schemes
    Animation utilities
    Component styling (cards, buttons, forms)
    Dark mode support

## Bonus Features:

    Export tasks to CSV/JSON
    Email notifications for due tasks
    Markdown support in task descriptions
    Time tracking for tasks
    Mobile-responsive design

## Technical Architecture:

/cmd/server/main.go          - Application entry point
/internal/
  /handlers/                 - HTTP handlers
  /models/                   - Data models
  /database/                 - DB connections and migrations
  /middleware/               - Auth, logging middleware
/templates/                  - HTML templates with HTMX
/static/                     - CSS, images, client-side assets
/migrations/                 - SQL migration files
