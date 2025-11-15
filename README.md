# Project Management Tool (Lite Trello/Asana Clone) – In Progress

A Kanban-style project management tool to help individuals and small teams organize tasks visually using boards, lists, and cards.

## Tech Stack (Planned)

- **Backend:** Django + Django REST Framework
- **Frontend:** Vue.js or React (drag-and-drop support)
- **Database:** PostgreSQL or MySQL
- **Auth:** JWT-based or Django auth
- **Deployment:** To be decided (Render / Railway / AWS)

## Backend Design (Planned)

### Models

- `Project`
- `Board`
- `List` (e.g., "To Do", "In Progress", "Done")
- `Card` (task)
- `User`
- `Comment`

### REST API Endpoints (Planned)

- `GET /api/projects/<id>/boards/` – all boards for a project  
- `GET /api/boards/<id>/` – board details with lists and cards  
- `POST /api/cards/` – create a card  
- `PUT /api/cards/<id>/` – update card details (move between lists, edit content)  

The key interaction: **moving a card between lists** by updating its `list_id` via `PUT`.

## Frontend (Planned)

- Board view with lists and cards
- Drag-and-drop task movement (using a library like `react-beautiful-dnd` or `vue.draggable`)
- Real-time UI updates when cards are moved or edited

## Project Status

This project is currently in the **API and UI design phase**.  
Django backend and frontend implementation will start after completing Django and DRF basics.
