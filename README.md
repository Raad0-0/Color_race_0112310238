# Color Race

> Note: despite the repository name, the only content here is a static student-portal page. There is no race game in this repo.

A single static HTML page (`webbb/index.html`) styled with Tailwind CSS (loaded from a CDN), with a profile photo (`webbb/profile.jpg`). It shows a sample student portal dashboard:

- Sidebar: Dashboard, Registration, Apply Certificate, Payment, Settings
- Top nav: Home, Payment, Results, Courses, and a Log Out button
- Student info, advisor info, and academic progress cards
- Financial info (paid / due amounts) and an attendance graph
- A notice board section

The navigation links are placeholders (`javascript:void(0)`) — there is no backend and no real data behind the page.

## Structure

```
.
└── webbb/
    ├── index.html      # The whole page (title: "Student Portal")
    └── profile.jpg     # Profile photo used on the page
```

## How to view it

Open `webbb/index.html` in a browser. No build step or server is needed (internet access is needed for the Tailwind CDN).

## Repository

https://github.com/Raad0-0/Color_race_0112310238
