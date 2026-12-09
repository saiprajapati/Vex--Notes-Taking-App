# Vex — Notes Taking App

Vex is a lightweight, browser-based note-taking application built with HTML, CSS, and JavaScript. It provides a simple interface for creating, saving, and managing notes, with persistent data storage through the browser's Local Storage API.

## Preview

![Vex Notes App](image.png)

## Features

- **Create Notes:** Add notes with a title and description.
- **Save Notes:** Store notes in browser Local Storage.
- **Delete Notes:** Remove notes when they are no longer needed.
- **Data Persistence:** Notes remain available across page reloads and browser sessions.
- **Responsive Interface:** A clean and straightforward interface for managing notes.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and layout |
| JavaScript | Application logic and functionality |
| Local Storage | Client-side data persistence |

## Project Structure

```text
Vex/
├── index.html
├── style.css
├── script.js
├── screenshots/
│   └── home.png
└── README.md
```

## Getting Started

### Prerequisites

A modern web browser and Git installed on your system.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/vex-notes.git
   ```

2. Navigate to the project directory:

   ```bash
   cd vex-notes
   ```

3. Open `index.html` in your browser.

No additional dependencies or installations are required.

## Data Storage

Vex uses the browser's Local Storage API to maintain notes locally.

- Notes are stored as title and description data.
- Existing notes are retrieved when the application loads.
- Changes persist across page reloads.
- Data remains in the browser unless manually cleared.

**Note:** Since data is stored locally, notes are not synchronized across different browsers or devices.

## Future Enhancements

- Edit existing notes.
- Search and filter notes.
- Organize notes using categories or tags.
- Introduce dark mode.
- Add note export functionality.

## Author

**Sai Prajapati**

GitHub: [@sai-prajapati](https://github.com/saiprajapati)

---
