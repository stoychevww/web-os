# 🌐 WebOS 11

A fully functional, highly detailed simulated desktop operating system contained entirely within a **single HTML file**. 

WebOS 11 features a beautiful "glassmorphism" UI, a custom window manager, and a suite of fully functional applications—including a real Python environment running locally in your browser.

![WebOS Desktop](https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?q=80&w=1000&auto=format&fit=crop) ## ✨ Features

### 🖥️ Core System
* **Custom Window Manager:** Draggable windows, dynamic Z-indexing (click to bring to front), minimize/maximize/close controls, and smooth animations.
* **Taskbar & Start Menu:** A functional taskbar that tracks open applications, complete with a live system clock and a toggleable Start Menu.
* **Glassmorphism UI:** Modern, blurred, translucent window designs inspired by Windows 11 and macOS.

### 📦 Pre-Bundled Applications
* **🐍 Python Terminal:** A real, working Python terminal powered by **Pyodide** (WebAssembly). It captures standard output, evaluates complex math, and runs real Python code right in your browser.
* **💻 Code Editor:** A developer environment with JavaScript syntax highlighting and line numbers, powered by **CodeMirror** (Dracula theme).
* **🎨 Paint Studio:** An HTML5 Canvas drawing app with adjustable brush sizes, color picker, and clear canvas functionality.
* **🎬 Media Studio:** A local video player that allows you to upload `.mp4` files from your hard drive and apply real-time CSS color grading (Brightness, Contrast, Grayscale, Sepia). *Note: Files stay 100% local and are never uploaded to a server.*
* **🎮 Snake Game:** A fully playable classic Snake game built with HTML5 Canvas and vanilla JavaScript.
* **📝 Notepad:** A lightweight text editor for quick notes.
* **📁 File Explorer:** A simulated directory structure with custom icons.

## 🚀 How to Run

Because this entire OS is contained within a single file, there are no dependencies to install, no servers to configure, and no build processes.

1. Download or copy the code into a file named `web-os.html`.
2. Double-click `web-os.html` to open it in **Google Chrome**, **Firefox**, **Edge**, or **Safari**.
3. *Note: You will need an active internet connection the first time you open the "Python Terminal" so the browser can download the Pyodide WebAssembly package via CDN.*

## 🛠️ Tech Stack

* **Structure:** HTML5
* **Styling:** CSS3 (Flexbox, Grid, CSS Variables, Backdrop-Filter)
* **Logic:** Vanilla JavaScript (ES6+)
* **Icons:** [FontAwesome 6](https://fontawesome.com/)
* **Typography:** [Google Fonts (Inter)](https://fonts.google.com/)
* **Libraries (via CDN):**
  * [Pyodide](https://pyodide.org/) - CPython compiled to WebAssembly.
  * [CodeMirror](https://codemirror.net/) - Versatile text editor component for the web.

## 🧠 Technical Highlights

* **No Server Required:** Uses `URL.createObjectURL()` to load and play media files entirely client-side.
* **Single File Architecture:** All CSS and JavaScript are minified/inlined to prove the power of modern browsers without external asset loading (aside from CDNs).
* **Event Dispatching:** Uses custom DOM events (e.g., `dispatchEvent(new Event('remove'))`) to trigger cleanup tasks, such as stopping the Snake game loop when the window is closed to save memory.

---
*Created as an experimental push of modern browser capabilities.*