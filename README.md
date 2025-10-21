# TypeScript To-Do List Application

A modern, feature-rich to-do list application built with React, TypeScript, and Vite.

## ✨ Features

- ✅ **Add Tasks** - Create new tasks with an intuitive input field
- ✏️ **Edit Tasks** - Edit existing tasks inline with save/cancel options
- ☑️ **Complete Tasks** - Check off completed tasks with visual feedback
- 🗑️ **Delete Tasks** - Remove tasks you no longer need
- 🔍 **Filter Tasks** - View all, active, or completed tasks
- 💾 **Local Storage** - Tasks persist across browser sessions
- 🎨 **Beautiful UI** - Modern, responsive design with smooth animations
- 📱 **Mobile Friendly** - Fully responsive across all devices

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

## 🏗️ Project Structure

```
typescript-to-do/
├── src/
│   ├── components/          # React components
│   │   ├── TodoInput.tsx    # Input component for adding tasks
│   │   ├── TodoInput.css
│   │   ├── TodoItem.tsx     # Individual task item component
│   │   ├── TodoItem.css
│   │   ├── TodoList.tsx     # List container component
│   │   ├── TodoList.css
│   │   ├── TodoFilter.tsx   # Filter buttons component
│   │   └── TodoFilter.css
│   ├── types/               # TypeScript type definitions
│   │   └── todo.ts
│   ├── App.tsx              # Main application component
│   ├── App.css
│   ├── main.tsx             # Application entry point
│   └── index.css            # Global styles
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## 🛠️ Built With

- **React** - UI library
- **TypeScript** - Type-safe JavaScript
- **Vite** - Fast build tool and dev server
- **Lucide React** - Beautiful icon library
- **CSS3** - Modern styling with CSS variables and animations

## 📝 Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🎨 Features in Detail

### Task Management
- Add new tasks by typing in the input field and pressing Enter or clicking the + button
- Edit tasks by clicking the edit icon (pencil)
- Mark tasks as complete by clicking the checkbox
- Delete tasks by clicking the trash icon

### Filtering
- **All** - View all tasks
- **Active** - View only incomplete tasks
- **Completed** - View only completed tasks

### Data Persistence
- All tasks are automatically saved to browser's localStorage
- Tasks persist across page refreshes and browser sessions

## 🎯 Future Enhancements

- Add due dates to tasks
- Priority levels (high, medium, low)
- Categories/tags for tasks
- Drag and drop reordering
- Dark mode toggle
- Export/import tasks
- Task search functionality

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

---

Built with ❤️ using React and TypeScript

