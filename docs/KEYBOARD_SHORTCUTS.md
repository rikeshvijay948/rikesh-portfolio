# Keyboard Navigation & Interactive CLI Reference

**Portfolio Author**: Rikesh V  
**Repository**: [rikeshvijay948/rikesh-portfolio](https://github.com/rikeshvijay948/rikesh-portfolio)  
**Live Site**: [https://rikeshvijay948.github.io/rikesh-portfolio/](https://rikeshvijay948.github.io/rikesh-portfolio/)

---

## 1. Global Keyboard Shortcuts

| Shortcut | Context | Action |
| :--- | :--- | :--- |
| `Tab` | Top of page (`body`) | Reveals and focuses the **Skip to main content** accessibility link (`#main-content`). |
| `Ctrl + K` / `⌘ + K` | Global | Toggles the **Command Palette** modal (`#cmd-palette-backdrop`). |
| `?` | Global (outside inputs) | Opens the **Command Palette** modal. |
| `Escape` | Modals / Mobile Drawer | Closes active **Project Details** modal, **Command Palette**, or **Mobile Navigation Drawer** and restores focus to the triggering element. |

---

## 2. Command Palette Navigation

When `#cmd-palette-backdrop` is open:

| Key | Action |
| :--- | :--- |
| Typing any query | Filters sections, featured projects, and quick actions by name or tag. |
| `ArrowDown` / `ArrowUp` | Cycles selection highlight across filtered items. |
| `Enter` | Executes the highlighted action or scrolls smoothly to the selected section. |
| `Escape` | Closes the palette and returns keyboard focus to the trigger control. |

---

## 3. Interactive Developer Console (`#terminal`)

### Terminal Input Keybindings

| Shortcut | Action |
| :--- | :--- |
| `Enter` | Executes the entered command (`#terminal-input`). |
| `Tab` | Autocompletes unique command prefixes or lists matching candidates inline. |
| `ArrowUp` / `ArrowDown` | Steps backward or forward through command history (`commandHistory`). |
| `Ctrl + L` / `⌘ + L` | Clears the terminal viewport while keeping focus in `#terminal-input`. |

### Supported Shell Commands

| Command | Description |
| :--- | :--- |
| `help` | Lists all available Developer Console commands. |
| `about` | Displays academic background and AI automation focus. |
| `education` | Shows degree details, K.S.R. College of Engineering tenure, and CGPA (`8.12 / 10`). |
| `skills` | Prints categorized languages, AI/ML frameworks, web stack, databases, and tools. |
| `projects` | Summarizes featured engineering projects (`Cattle Breed AI`, `ResQNet`, `EstateHub`, `Taskflow Pro`, `E-Commerce`). |
| `certifications` | Lists verified credentials (NPTEL, PSG Tech, CSC, Hindustan Institute of Technology, Coursera). |
| `contact` | Prints clickable email, phone, LinkedIn, and GitHub links. |
| `whoami` | Prints active portfolio identity and role summary. |
| `uname` | Prints workstation platform and stack version string. |
| `sudo hire` | Displays placement recruitment verification status. |
| `echo <text>` | Echoes sanitized user input to the terminal viewport. |
| `date` | Outputs current UTC timestamp. |
| `clear` | Resets the terminal session output. |
