# TeenFlow

**Plan. Focus. Study together.**

TeenFlow is a free web application for teenagers aged 13 to 18. It combines a homework planner, a distraction-free focus timer and a study room in one responsive page that works on phones, tablets and laptops.

Built for BTEC HND Computing, Unit 3: Professional Practice (Assignment 2).

## Features

1. **Homework planner** – add tasks with a subject and due date, tick them off, delete them. Tasks are saved in the browser (localStorage).
2. **Focus timer** – 25-minute focus, 5-minute break and 45-minute deep-work modes; completed focus sessions are counted.
3. **Study room (prototype)** – join a named room, see who is online and share a daily goal. Uses the browser's `BroadcastChannel`, so it works between tabs of the same browser only.

## How to run

No installation is needed.

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).

With Visual Studio Code you can also install the *Live Server* extension, right-click `index.html` and choose **Open with Live Server**.

## Project structure

```
teenflow/
├── index.html          page structure
├── css/style.css       styles, dark mode, responsive layout
├── js/
│   ├── utils.js        helpers: selector, safe storage, HTML escaping
│   ├── planner.js      feature 1: homework planner
│   ├── timer.js        feature 2: focus timer
│   ├── room.js         feature 3: study room prototype
│   └── app.js          tab navigation and start-up
├── tests/test-cases.md manual test cases
└── README.md
```

## Technology

HTML5, CSS3 and plain JavaScript (no libraries or build step). User text is escaped before it is displayed, form fields have labels and tabs use ARIA roles.

## Team

| Member | Responsibility |
|--------|----------------|
| A | Team leader, Scrum Master, repository and integration |
| B | Product Owner, user stories, homework planner |
| C | Interface design, focus timer, responsive layout |
| D | Study room, feedback from pilot users |
| E | Tests, records, slides and script |

*(Replace with the real names and tasks of your team.)*

## Limitations and future work

- The study room is not a real shared room: it needs a server (for example WebSocket) and user accounts.
- Data is stored only on the device, so tasks are not shared between devices.
- Usability testing with more teenage users is planned.

## Licence

Coursework project. Add a licence (for example MIT) if you want others to reuse the code.
