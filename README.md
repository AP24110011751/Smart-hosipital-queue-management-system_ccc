# 🏥 SmartQueue+ — Hospital Emergency Priority System

A real-time **Smart Hospital Queue & Emergency Priority System** built as a DAA (Design & Analysis of Algorithms) project. It demonstrates the practical application of a **Max Heap Priority Queue** and a **Greedy Algorithm** for patient triage in hospital emergency departments.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Algorithms Used](#algorithms-used)
- [Priority Calculation](#priority-calculation)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [License](#license)

---

## 🧩 Overview

In hospital emergency departments, patients arrive with varying levels of urgency. Treating patients in a simple first-come-first-served order can lead to critical delays for severe cases. **SmartQueue+** solves this by:

1. **Calculating a priority score** for each patient based on severity, age, and emergency status.
2. **Maintaining a Max Heap** so the highest-priority patient is always at the top.
3. **Using a Greedy strategy** — always treating the patient with the highest priority first, ensuring critical patients are never delayed by less urgent cases.

---

## ✨ Features

| Feature | Description |
| --- | --- |
| **Patient Registration** | Add patients with name, age, severity (1–10), and emergency toggle |
| **Priority Queue (Max Heap)** | O(log n) insertion and extraction of the highest-priority patient |
| **Greedy Triage** | Always selects the most critical patient next |
| **Real-Time Dashboard** | Live stats — patients in queue, treated count, average wait time, emergency count |
| **Analytics Charts** | Doughnut chart for priority distribution and bar chart for severity breakdown (Chart.js) |
| **Dark / Light Theme** | Toggle between premium dark and clean light themes with smooth transitions |
| **LocalStorage Persistence** | Queue and treated data survive page refreshes |
| **Sample Data Loader** | Instantly populate the queue with 10 realistic sample patients |
| **Toast Notifications** | Animated toast messages for all user actions |
| **Responsive Design** | Fully responsive — works on desktop, tablet, and mobile |
| **Glassmorphism UI** | Modern glass-effect cards with floating background blobs |

---

## 🖼️ Screenshots

> Open `index.html` in your browser to see the live application.

---

## 🧠 Algorithms Used

### 1. Max Heap (Priority Queue)

A **binary max-heap** is used to manage the patient queue. The heap guarantees that the patient with the highest priority is always at the root.

| Operation | Time Complexity |
| --- | --- |
| `insert(patient)` | **O(log n)** — adds patient and bubbles up |
| `extractMax()` | **O(log n)** — removes root and heapifies down |
| `peek()` | **O(1)** — returns highest-priority patient |

#### How it works:
- **Bubble Up** — after insertion, the new element is compared with its parent and swapped upward until the heap property is restored.
- **Heapify Down** — after extraction, the last element replaces the root and is swapped downward with the larger child until the heap property is restored.

### 2. Greedy Algorithm

The **Greedy approach** makes the locally optimal choice at each step: always selecting the patient with the **highest priority score** for treatment.

> In emergency triage, this ensures critical patients are never delayed by less urgent cases — each extraction is the best possible decision given current information.

---

## 📊 Priority Calculation

```
Priority = (Severity × 2) + (Emergency ? 10 : 0) + AgeFactor
```

| Factor | Condition | Value |
| --- | --- | --- |
| **Severity** | 1–10 scale | × 2 |
| **Emergency** | Toggle on/off | +10 if emergency |
| **Age > 60** | Elderly patients | +5 |
| **Age < 10** | Young children | +3 |
| **Otherwise** | — | +0 |

### Priority Tiers

| Tier | Score Range | Color |
| --- | --- | --- |
| 🔴 High | ≥ 20 | Rose / Red |
| 🟡 Medium | 12 – 19 | Amber / Yellow |
| 🟢 Low | < 12 | Emerald / Green |

---

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| **HTML5** | Semantic page structure |
| **CSS3** | Custom properties, glassmorphism, animations, responsive grid |
| **Vanilla JavaScript** | Max Heap implementation, DOM manipulation, event handling |
| **Chart.js 4.x** | Doughnut and bar chart visualizations |
| **Google Fonts (Inter)** | Modern typography |
| **LocalStorage API** | Client-side data persistence |

---

## 📁 Project Structure

```
CCC project/
├── index.html      # Main HTML page with all UI components
├── style.css       # Complete styling — dark/light themes, animations, responsive
├── script.js       # Max Heap class, priority logic, UI rendering, Chart.js analytics
└── README.md       # This file
```

---

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Edge, Firefox, Safari)
- No build tools, frameworks, or servers required

### Run Locally

1. **Clone or download** this repository.
2. Open `index.html` in your browser:
   ```
   # Simply double-click index.html, or:
   start index.html        # Windows
   open index.html         # macOS
   xdg-open index.html     # Linux
   ```
3. That's it — no installation or setup needed!

---

## 💡 Usage

1. **Register a Patient** — Fill in the name, age, adjust the severity slider, and optionally toggle the emergency switch. Click **Add to Queue**.
2. **View the Queue** — Patients are automatically sorted by priority score (highest first). The top patient is highlighted.
3. **Treat Next Patient** — Click **Treat Next Patient** to extract the highest-priority patient using the greedy algorithm.
4. **Load Sample Data** — Click **Load Sample Data** to populate the queue with 10 pre-defined patients for demo purposes.
5. **View Analytics** — Scroll down to see real-time charts showing priority distribution and severity breakdown.
6. **Toggle Theme** — Use the sun/moon icon in the header to switch between dark and light modes.
7. **Reset** — Click **Reset Queue** to clear all data and start fresh.

---

## 📄 License

This project is created for **educational and academic purposes** as part of a DAA (Design & Analysis of Algorithms) coursework project.

---

<p align="center">
  Made with ❤️ — SmartQueue+ | DAA Project
</p>
