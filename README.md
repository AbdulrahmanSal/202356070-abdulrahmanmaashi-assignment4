# Abdulrahman Saleh Maashi — Personal Portfolio

## Project Description

This is my personal portfolio website, the final version for Assignment 4: Personal Web Application. It presents my About, Projects, Skills, and Contact sections, pulls my latest repositories live from GitHub, lets visitors filter and sort projects, remembers their choices, and adds a keyboard-driven quick-jump palette. It is written in plain HTML, CSS, and JavaScript, with no framework or build step, and it handles failures (a slow or blocked API, blocked storage, JavaScript turned off) with clear messages instead of breaking.

## Features

**Core portfolio**
- About Me section with a short personal introduction
- Projects section featuring the Hotel Reservation System, House Price Prediction Model, and Digital Queue Management System, with click-to-enlarge screenshots
- Dark and light theme toggle, remembered between visits
- Responsive layout for desktop, tablet, and mobile screens
- Accessible labels, alternative image text, semantic HTML, keyboard focus styles, and reduced-motion support

**Advanced functionality**
- **GitHub API integration** — the "Latest on GitHub" list loads my public repositories, with a loading state, an 8-second timeout, friendly error messages, a Try again button, and a saved copy used when GitHub cannot be reached
- **Filter and sort** — projects by language and name; GitHub repositories by language, recent activity, stars, or name
- **Contact form checks** — name must contain letters, email must look valid, message must be 10–500 characters, with a live counter; every problem is shown at once
- **Visitor name** — enter your name once and the greeting uses it on later visits; one click clears it
- **Time on site** — a footer counter that runs only while the tab is visible
- **Remembered state** — theme, name, filter, and sort choices are saved in the browser

**New in Assignment 4**
- **Quick-jump command palette** — press `Ctrl+K` (`⌘K` on a Mac) or the Quick jump button, type a command, and press Enter: go to a section, filter or sort projects, switch theme, open my GitHub, copy my email, or clear my saved name. Fully keyboard-operable and announced to screen readers
- **Presentation** — slides in [`presentation/slides.pdf`](presentation/slides.pdf) and a demo video in `presentation/demo-video.mp4`

## How to Use the Site

| I want to… | Do this |
| --- | --- |
| Jump anywhere | Press `Ctrl+K` and type, for example, `contact`, `java`, or `dark` |
| Filter or sort the projects | Use the language buttons and the **Sort by** menu above the cards |
| Be greeted by name | Type your name under the top buttons and press **Save** |
| Try the GitHub list again after an error | Press **Try again** |

A full user guide is in [`docs/technical-documentation.md`](docs/technical-documentation.md).

## Technologies Used

- HTML5 for the page structure and content, including the native `<dialog>` element
- CSS3, Grid, and Flexbox for styling, theming with custom properties, responsive layout, and transitions
- JavaScript (`fetch`, `async`/`await`, `AbortController`, `localStorage`, `sessionStorage`, `IntersectionObserver`, `Intl.RelativeTimeFormat`)
- The GitHub REST API for live repository data
- Git and GitHub for version control and project hosting
- Claude (Anthropic) for development assistance, testing, documentation, and presentation materials

## Project Structure

```text
202356070-abdulrahmanmaashi-assignment4/
├── index.html
├── README.md
├── .gitignore
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/
│       ├── profile.jpg
│       ├── favicon.svg
│       ├── project-1.png
│       ├── project-2.png
│       └── project-3.png
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
└── presentation/
    ├── slides.pdf
    └── demo-video.mp4
```

## Running the Website Locally

1. Download or clone the repository.
2. Open the project folder.
3. Open `index.html` in a web browser.

No installation, package manager, or backend server is required. The GitHub list needs an internet connection; everything else works offline. If you prefer a local server, run `python -m http.server` in the project folder and open `http://localhost:8000`.

To publish it, enable GitHub Pages under **Settings → Pages** (branch `main`, root folder).

## AI Usage Summary

Claude was used to build and test the new features (including the command palette), to optimize the images, to draft the documentation, and to produce the slides and speaker script for the presentation. Every use is listed in the Usage Log in [`docs/ai-usage-report.md`](docs/ai-usage-report.md), together with the declaration. The full conversation and the intermediate files are submitted separately on Blackboard in the AI Evidence ZIP.

## Author

Abdulrahman Saleh Maashi — ID 202356070
