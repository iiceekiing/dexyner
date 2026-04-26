# 🚀 Dexyner

**Dexyner** is an AI-native workflow design tool that transforms plain English into interactive, editable workflow diagrams.

Describe your business process → instantly get a structured, visual workflow you can edit, save, and export.

---

## ✨ Overview

Dexyner bridges the gap between **ideas and execution**.

Instead of manually drawing workflows, users can simply describe a process like:

> “When a new lead comes in, verify their information, route based on priority, and send a confirmation email.”

Dexyner converts this into a **node-based workflow graph** with branching logic, editable nodes, and persistent storage.

---

## 🧠 Core Features

### 🤖 AI Workflow Generation

* Natural language → structured workflow JSON
* Supports branching logic (decision nodes)
* Schema-enforced output with validation + retries

### 🧩 Interactive Visual Editor

* Drag-and-drop node system
* Connect, edit, and delete nodes
* Zoom, pan, and keyboard shortcuts

### 🧱 Node Types

* Start
* End
* Action
* Decision (branching logic)
* Delay
* Notification
* Integration (placeholder for APIs)

### 📝 Node Inspector Panel

* Edit labels, descriptions, and configurations
* Dynamic form based on node type

### 🔁 Undo / Redo

* Full history stack (past / present / future)
* Supports all graph mutations

### 💾 Persistence & Versioning

* Save workflows to database
* Load existing workflows
* JSON import/export
* Basic version tracking

### 🔐 Validation Engine

* Ensures valid workflow structure:

  * At least one start node
  * No orphan nodes
  * Valid edge connections

---

## 🏗️ Architecture

### High-Level Flow

User Input → Frontend → Backend API → AI Service → Workflow JSON → Database → Frontend Canvas

---

## ⚙️ Tech Stack

### Frontend

* React (TypeScript)
* Vite
* React Flow (Xyflow)
* Zustand (state management)
* Tailwind CSS

### Backend

* FastAPI (Python)
* PostgreSQL
* SQLAlchemy (ORM)
* Pydantic (schema validation)
* Alembic (migrations)

### AI Layer

* OpenAI (GPT-4o or structured output)
* Prompt engineering + schema enforcement
* Retry + correction loop

### DevOps

* Docker (multi-service setup)
* Environment-based configuration

---

## 📁 Project Structure

```
dexyner/
├── backend/
│   └── app/
│       ├── main.py
│       ├── api/
│       ├── core/
│       ├── models/
│       ├── schemas/
│       ├── services/
│       └── utils/
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── store/
│       ├── hooks/
│       ├── services/
│       └── types/
│
├── shared/
├── docker/
├── docs/
└── README.md
```

---

## 🗄️ Database Schema

### `workflows`

| Field      | Type      | Description    |
| ---------- | --------- | -------------- |
| id         | UUID      | Primary key    |
| name       | TEXT      | Workflow name  |
| version    | INT       | Version number |
| data       | JSONB     | Nodes + edges  |
| created_at | TIMESTAMP | Created time   |
| updated_at | TIMESTAMP | Last updated   |

### Why JSONB?

* Flexible schema for evolving workflows
* Fast querying in PostgreSQL
* Avoids rigid relational complexity for graph data

---

## 🔧 API Endpoints

### AI

**POST** `/ai/generate-workflow`

```json
{
  "prompt": "string"
}
```

Returns:

* Valid workflow JSON

---

### Workflows

* `POST /workflows`
* `GET /workflows/{id}`
* `PUT /workflows/{id}`
* `DELETE /workflows/{id}`

---

## 🧩 Workflow JSON Schema

```ts
type Workflow = {
  id: string;
  name: string;
  version: number;
  nodes: Node[];
  edges: Edge[];
};
