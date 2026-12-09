# BookOf‑Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-2563eb?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-9333ea?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0891b2?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-7c3aed?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-dc2626?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

BookOf‑Planner is a lightweight, cross‑platform scheduling and task‑management application designed for authors, researchers, and content creators who need a reliable way to organize writing projects, research notes, and publishing timelines. The core idea is simple: treat every book, chapter, or research paper as a “plan” and let the software keep track of milestones, deadlines, and progress. It is built with extensibility in mind, so you can add new features, integrate with other tools, and customize the UI to fit your workflow.

---

## Overview

The repository hosts the full source code of BookOf‑Planner, written in **Python** and packaged as a **Qt‑based desktop application**. The architecture follows a Model‑View‑Controller (MVC) pattern:

* **Model** – Stores all project data in a SQLite database and exposes a clean API for CRUD operations.
* **View** – Implements the user interface with PyQt5, providing a responsive and modern look.
* **Controller** – Mediates between the model and the view, handling user actions, validation, and business logic.

The application is bundled as a single executable for Windows, macOS, and Linux using PyInstaller, so you can run it without installing Python or any dependencies. The repository also contains a Docker image that runs the app inside a container, which is ideal for CI pipelines or when you want to keep the host system clean.

Key motivations behind BookOf‑Planner:

* **Centralized planning** – Keep all writing projects and research agendas in one place.
* **Timeline visualization** – View Gantt‑style charts to spot bottlenecks and overlap tasks.
* **Custom tags and categories** – Quickly filter by genre, status, or priority.
* **Export & import** – Share plans in JSON, CSV, or Markdown format, enabling collaboration with editors or collaborators.
* **Integration hooks** – Use the built‑in REST API to connect with external services (e.g., GitHub, Google Drive, Trello).

---

## Key Features

- **Project Dashboard** – A clean landing page that lists all active projects, recent activity, and quick‑access shortcuts.
- **Timeline & Gantt Charts** – Interactive visualizations that show start/end dates, milestones, and dependencies.
- **Task Management** – Create tasks, assign due dates, set priorities, and mark status (Not Started, In Progress, Completed).
- **Tagging & Filtering** – Add custom tags (e.g., “Draft”, “Research”, “Editing”) and filter projects or tasks by any combination of tags.
- **Cross‑Platform** – Runs natively on Windows 10+, macOS 11+, and most Linux distributions (tested on Ubuntu 22.04, Fedora 38, Arch Linux).
- **Export & Import** – Save entire projects to JSON/CSV/Markdown or import from those formats to migrate data.
- **RESTful API** – Exposes endpoints for creating, reading, updating, and deleting projects and tasks, allowing integration with other tools or scripts.
- **Dark & Light Themes** – Switch themes on the fly; the UI automatically adapts to system appearance settings.
- **Keyboard Shortcuts** – Efficient navigation using global shortcuts (Ctrl+N for new project, Ctrl+Shift+T for new task, etc.).
- **Unit‑Test Suite** – Comprehensive tests covering the data model, API endpoints, and UI components.
- **Docker Support** – A ready‑to‑run Docker image that includes the database, the application, and a simple web interface for API testing.

---

## Configuration

BookOf‑Planner uses a simple configuration file (`config.yaml`) that lives in the user’s home directory (`~/.bookof-planner/config.yaml` on Unix‑like systems, `%APPDATA%\BookOf‑Planner\config.yaml` on Windows). The file is automatically created on first launch. Below is a sample configuration and a description of each option:

```yaml
# config.yaml
database:
 path: "./data/bookofplanner.db" # Path to the SQLite database file
logging:
 level: "INFO" # Logging level: DEBUG, INFO, WARNING, ERROR
 file: "./logs/app.log" # Log file location
ui:
 theme: "system" # Options: system, light, dark
 language: "en_US" # Language code for UI strings
api:
 host: "127.0.0.1" # Host for the REST API
 port: 8000 # Port for the REST API
 enable: true # Whether to start the API server automatically
```

### Changing the Database Location

If you prefer to store the database on a network share or an external drive, modify the `database.path` entry accordingly. The application will create the file if it does not exist.

### Adjusting Logging

Set the `logging.level` to `DEBUG` during development to get detailed trace output. Logs are rotated automatically when they reach 10 MB.

### UI Customization

The `ui.theme` option can be set to `light` or `dark` for a forced theme, or left as `system` to follow the OS setting. The `ui.language` key supports any locale for which translations are available (currently English, Spanish, French, and German). Adding a new locale requires placing a `.qm` file in the `translations/` directory and adding its path to the configuration.

---

## Usage Steps

Below is a step‑by‑step guide for installing, launching, and using BookOf‑Planner on each supported platform.

### 1. Install the Application

#### Windows

1. Download the latest **`BookOf-Planner-Windows.exe`** from the releases section (the badge will be injected automatically).
2. Run the installer and follow the wizard.
3. Launch the application from the Start menu or desktop shortcut.

#### macOS

1. Download **`BookOf-Planner-Mac.dmg`**.
2. Open the disk image, drag the application to the `/Applications` folder.
3. Open the app; you may need to allow the system to run it in *Security & Privacy* > *General*.

#### Linux

```bash
# Ubuntu/Debian
wget https://github.com/YourOrg/BookOf-Planner/releases/download/v1.0.0/BookOf-Planner-Linux-x86_64.AppImage
chmod +x BookOf-Planner-Linux-x86_64.AppImage
./BookOf-Planner-Linux-x86_64.AppImage
```

For other distributions, use the corresponding AppImage or install from the Docker image (see below).

#### Docker (Optional)

```bash
docker pull ghcr.io/yourorg/bookof-planner:latest
docker run -d -p 8000:8000 -v /path/to/data:/app/data ghcr.io/yourorg/bookof-planner:latest
```

The container exposes the REST API on port 8000 and mounts a persistent volume for the database.

### 2. Create Your First Project

1. Click **`+ New Project`** on the dashboard.
2. Provide a title, optional description, and a start date.
3. Optionally, attach a cover image or set a project icon.
4. Click **`Create`**.

### 3. Add Tasks

Within the project view:

1. Click **`+ Add Task`**.
2. Fill in the task name, due date, priority, and any relevant tags.
3. Assign the task to a milestone (e.g., “First Draft”, “Research Complete”).
4. Click **`Save`**.

Use drag‑and‑drop within the task list to reorder tasks or move them between milestones.

### 4. View Timeline

On the project page, switch to the **Timeline** tab. The Gantt chart displays each task as a horizontal bar. Hover over a bar to see details, click to edit, or right‑click to delete.

### 5. Export / Import

* **Export** – Click **`Export`** in the project menu and choose JSON, CSV, or Markdown.
* **Import** – Use **`File > Import`** and select a previously exported file. The application will merge or replace the existing data depending on your choice.

### 6. Use the REST API

If you enabled the API in the configuration, the server runs on `http://127.0.0.1:8000`. Below is a quick example using `curl`:

```bash
# Create a new project
curl -X POST http://127.0.0.1:8000/api/projects \
     -H "Content-Type: application/json" \
     -d '{"title":"My First Novel","description":"A thrilling sci‑fi adventure"}'

# List all projects
curl http://127.0.0.1:8000/api/projects
```

Refer to the **API Documentation** (auto‑generated by FastAPI) at `http://127.0.0.1:8000/docs` for detailed endpoint specifications.

---
