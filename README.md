# Task1_Anu

Task Manager App

A simple Full-Stack Task Manager built with
Next.js + TailwindCSS (frontend) and Node.js + Express (backend).
It lets users add, update, soft-delete, permanently delete, and filter tasks by status — Pending, Completed, and Deleted.




Features

✅ Add new tasks with title & description
✅ Mark tasks as Completed or back to Pending
✅ Soft delete tasks → move them to a “Deleted” list
✅ View tasks by filters: All / Pending / Completed / Deleted
✅ Permanently delete items from the Deleted list
✅ Responsive UI styled with TailwindCSS
✅ Clean Express REST API backend (with CORS enabled)



task-manager/
├─ backend/
│  ├─ server.js
│  ├─ package.json
│  └─ (optional .env)
└─ frontend/
   ├─ src/
   │  └─ app/
   │     └─ maneger/
   │        ├─ page.js
   │        └─ components/
   │            └─ TaskManager.jsx
   ├─ package.json
   ├─ tailwind.config.js
   └─ .env.local


cd backend
npm install
node server.js



cd frontend
npm install
npm run dev



Tech Stack

Frontend: Next.js 14+, TailwindCSS
Backend: Node.js 18+, Express 4+
Other: UUID, CORS, Fetch API



Author
Developer: Ananya R Role: Frontend Developer Tech Focus: React, Node.js, JavaScript, Tailwind, and APIs
