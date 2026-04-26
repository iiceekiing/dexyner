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

type Node = {
  id: string;
  type: "start" | "end" | "action" | "decision" | "delay" | "notification" | "integration";
  position: { x: number; y: number };
  data: {
    label: string;
    description?: string;
    config?: Record<string, any>;
    conditions?: Condition[];
  };
};

type Edge = {
  id: string;
  source: string;
  target: string;
  conditionId?: string;
};
```

---

## 🤖 AI Generation Pipeline

1. User submits prompt
2. Prompt sent to AI service
3. AI generates structured JSON
4. Backend validates schema
5. If invalid:

   * Retry with correction prompt (max 2)
6. If still invalid:

   * fallback workflow generated

---

## 🎨 UI/UX Design System

### Style

* Minimal, modern, developer-focused
* Inspired by Linear, Notion, Figma

### Colors

* Primary: `#4F46E5`
* Success: `#22C55E`
* Warning: `#F59E0B`
* Error: `#EF4444`
* Background: `#0F172A`
* Panels: `#1E293B`

### Typography

* Font: Inter
* Clean, readable hierarchy

### Layout

```
[ Navbar ]
[ Sidebar ] [ Canvas ] [ Inspector Panel ]
```

---

## 🔁 Undo / Redo System

Implemented using:

```
past[]
present
future[]
```

Supports:

* Node creation
* Node movement
* Edge connections
* Deletions

---

## 🐳 Docker Setup

Services:

* Backend (FastAPI)
* Frontend (React)
* PostgreSQL

---

## 🚀 Getting Started

### 1. Clone Repository

```
git clone <repo-url>
cd dexyner
```

---

### 2. Backend Setup

```
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run server:

```
uvicorn app.main:app --reload
```

---

### 3. Frontend Setup

```
cd frontend
npm install
npm run dev
```

---

### 4. Environment Variables

Create `.env` in backend:

```
DATABASE_URL=postgresql://user:password@localhost:5432/dexyner
OPENAI_API_KEY=your_key_here
```

---

## 🧪 Testing

### Backend

* Workflow validation tests
* AI parsing tests

### Frontend

* Core UI interaction tests

---

## 🧠 Design Philosophy

Dexyner is built on:

* **Clarity over complexity**
* **Structure over guesswork**
* **AI as a co-pilot, not a replacement**

---

## ⚠️ Known Challenges

* LLM inconsistency in structured output
* Complex workflow branching edge cases
* Maintaining graph integrity

---

## 🔮 Future Improvements

* Real-time collaboration
* Workflow execution engine
* Integration marketplace (Zapier-style)
* Role-based access control
* Advanced version diffing

---

## 🤝 Contributing

Contributions are welcome.

Please:

* follow code structure
* write clean, typed code
* include tests where necessary

---

## 📄 License

MIT License

---

## 👤 Author: Miracle Amajama

Built with precision and intention.

---

## 💡 Final Note

Dexyner is not just a tool — it's a shift toward **AI-assisted system design**.

From idea → structure → execution.

---
