# Taskflow

Taskflow is a responsive React task and project management prototype. It brings daily tasks, projects, deadlines, team assignments, and progress into one workspace. The interface uses a warm cream, sage, and terracotta palette, with a light and dark theme.

![Illustration of a planner and task board](src/assets/task-planning-desk.png)

## Features

### Landing and account screens

- Landing page with Home, Features, About, and Contact navigation.
- Sign-in and sign-up forms with basic required-field and password-match checks.
- Task-planning artwork and responsive layouts for smaller screens.

### Workspace

The dashboard has eight sections:

1. **Overview** — task totals, completed and pending counts, a task completion rate, task list, activity, and upcoming deadlines.
2. **My tasks** — filter tasks by To do, In progress, and Completed; mark tasks complete or reopen them.
3. **Projects** — create projects, add tasks directly to a project, view task names and statuses, and track completion.
4. **Progress hub** — view tasks in To do, In progress, and Completed columns.
5. **Calendar** — browse a monthly calendar and see upcoming task deadlines.
6. **Team** — add demo team members, assign tasks, and see each member’s completed and remaining tasks.
7. **Activity** — view sample workspace activity.
8. **Settings** — edit the demo profile, adjust notification toggles, switch themes, and sign out.

### How progress is calculated

- A project’s completion percentage is **completed tasks ÷ all tasks in that project**.
- A teammate’s completion percentage is **their completed assigned tasks ÷ all tasks assigned to them**.
- Tasks marked To do or In progress count as remaining. A project or teammate with no tasks shows 0%.
- The Overview completion rate uses completed tasks divided by all tasks in the current task list.

## Getting started

### Requirements

- Node.js and npm. Use a Node.js version supported by the installed Vite version.

### Install and run

From the project folder, run:

```sh
npm install
npm run dev
```

Vite prints a local development URL in the terminal. Open that URL in your browser. Leave the development server running while you use the app.

### Production build

```sh
npm run build
npm run preview
```

The production files are generated in `dist/`. The `preview` command serves that build locally.

## Project structure

```text
.
├── index.html                 # Vite HTML entry point
├── package.json                # Scripts and dependencies
├── package-lock.json           # Locked dependency versions
├── styles.css                  # Landing page, dashboard, responsive, and theme styles
└── src/
    ├── main.jsx                # React app, sections, and demo interactions
    └── assets/                 # Task-planning and botanical artwork
```

## Demo limitations

Taskflow is currently a front-end prototype. Tasks, projects, profile edits, and team members are held in React state and reset when the page reloads. Sign-in does not authenticate an account, adding a team member does not send an invitation, and teammates do not share data across browsers or devices.

For production use, connect an authentication provider and backend database, then add server-side access controls and shared workspace APIs. Do not put passwords, API keys, or other secrets in client-side code or commit them to GitHub.

## Technology

- React and React DOM
- Vite
- Lucide React icons
- CSS with responsive breakpoints and reduced-motion support
