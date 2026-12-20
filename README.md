# EduMitra AI

A front-end prototype of a study companion for school students: a tutor chat, a doubt solver, quizzes, study plans and a parent dashboard.

**Live demo:** https://adhishvar27.github.io/ai/

> **Prototype:** this repo is the user interface only. Tutor replies, scanned text, quiz questions and progress figures are sample data. No AI model or backend is connected yet.

## Screens

| Screen | What it shows |
| --- | --- |
| Home dashboard | Daily goal, study streak, today's plan, recent doubts and deadlines |
| AI tutor chat | Chat interface with suggestions, voice and image input flows |
| Doubt solver | Photo capture, text extraction and step-by-step solution flow |
| Quiz | Timed questions with explanations, streaks and a results page |
| Study plan generator | Step-by-step form that produces a plan you can save or export as JSON |
| Parent dashboard | Performance charts, weak areas, screen time and weekly reports |

## Tech stack

React 18 · Vite · Tailwind CSS · React Router · Recharts

## Run locally

```bash
npm install
npm start
```

Then open http://localhost:4028. Use `npm run build` for a production build in `dist/`.

## Structure

```
src/
├── components/   shared UI such as header, navigation, buttons and inputs
├── pages/        one folder per screen, each with its own components
├── styles/       Tailwind and global styles
└── Routes.jsx    route definitions
```

## Next steps

- Connect the tutor chat and doubt solver to a language model through a backend
- Replace the sample data with a real API and user accounts
