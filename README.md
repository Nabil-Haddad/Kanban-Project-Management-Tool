<div align="center">

# Kanban Project Management Tool

**A modern, scalable Kanban board application built for teams who move fast.**

[![React](https://img.shields.io/badge/React-18+-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-5.x-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Active_Development-F59E0B?style=flat-square)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-8B5CF6?style=flat-square)](CONTRIBUTING.md)

</div>

---

## Overview

A clean, component-driven Kanban board that lets you manage tasks across multiple workflow stages. Built with React functional components and designed from the ground up to evolve into a full-featured project management platform — with a backend, authentication, and real-time collaboration on the roadmap.

![Kanban Board](public/ScreenShots/kanban-board.png)

---

## Features

| Feature | Status |
|---|---|
| Multi-column Kanban board (Backlog → In Progress → Done) | ✅ Live |
| Create, edit, and delete tasks | ✅ Live |
| Move tasks between columns | ✅ Live |
| Priority levels (Low / Medium / High) | ✅ Live |
| Responsive, accessible UI | ✅ Live |
| User authentication (login / signup) | 🔜 Planned |
| REST or GraphQL backend API | 🔜 Planned |
| Database integration (PostgreSQL / MongoDB) | 🔜 Planned |
| Multi-user collaboration | 🔜 Planned |
| Real-time updates via WebSockets | 🔜 Planned |
| Labels, comments, and attachments | 🔜 Planned |
| Task analytics and progress tracking | 🔜 Planned |
| Dark mode | 🔜 Planned |

---

## Tech Stack

**Frontend**

[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Headless UI](https://img.shields.io/badge/Headless_UI-66E3FF?style=for-the-badge&logo=headlessui&logoColor=black)](https://headlessui.com/)
[![Heroicons](https://img.shields.io/badge/Heroicons-6B7280?style=for-the-badge)](https://heroicons.com/)

**Planned Backend**

[![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

---

## Getting Started

### Prerequisites

- **Node.js** v18 or higher
- **npm** or **yarn**

### Installation

```bash
git clone https://github.com/NabilHaddad-Ai/Project-management-tool.git
cd kanban-board
npm install
npm run dev
```

The app will be available at `http://localhost:5173`.

---

## Project Structure

```
src/
├── Components/
│   ├── KanbanColumn.jsx
│   ├── KanbanCard.jsx
│   ├── AddTaskForm.jsx
│   ├── ModifyTaskForm.jsx
│   ├── DropDownButton.jsx
│   └── Sidebar.jsx
├── App.jsx
├── main.jsx
└── index.css
```

---

## Design Principles

- **Single source of truth** — all application state lives in one place for consistency and predictability.
- **Lifted state management** — state is hoisted to enable clean, cross-component interactions.
- **Controlled components** — all form inputs are controlled for reliable, testable UI behaviour.
- **Scalable architecture** — structured to accommodate a backend, auth layer, and real-time features without a full rewrite.

---

## Contributing

Contributions are welcome. To get started:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

Please follow the existing code style and keep PRs focused on a single concern.

---

## License

This project is licensed under the **[MIT License](./LICENSE)**.

---

<div align="center">

Made by [Nabil Haddad](https://github.com/NabilHaddad-Ai)

</div>
