# 🍽️ FoodLink — University of Mpumalanga Surplus Food & Waste Platform

FoodLink is a web-based campus sustainability prototype built for the University of Mpumalanga (UMP) Hackathon. It connects UMP cafeterias with students to redistribute surplus meals, track kitchen waste, and classify food recovery actions using the EPA Food Recovery Hierarchy.

---

## ✨ Features

* **Campus Overview & Live Metrics (`homepage.html`):**
  * Displays real-time counts of available surplus items, student reservations, and cumulative logged waste (`kg`) from `localStorage`.
  * **Interactive EPA Waste Sorter:** Evaluates food type (`Cooked Meal`, `Raw Veg/Fruit`, `Meat/Seafood`, `Dairy/Bread`, `Liquid/Oil`) and condition to recommend prioritized recovery actions (Donate to Food Bank, Animal Feed, Biofuel Recycling, Composting, or Landfill).
  * Highlights participating UMP dining locations (Building 13 Cafeteria, Building 6 Cafeteria, Hospitality Building, and Dining Building).
* **Student Dashboard (`student.html`):**
  * Displays available surplus meals with quantity (`kg`), expiry timestamp, and color-coded waste risk indicators.
  * **Historical Waste Insights:** Estimates average waste percentage per dish or food category using historical waste logs.
  * Allows students to reserve available surplus items or log post-meal/plate waste with reasons.
* **Kitchen Staff Dashboard (`cafe.html`):**
  * Enables kitchen staff to post new surplus food items with category, weight (`kg`), and expiry date/time.
  * **Batch AI Surplus Analyzer:** Scans all active surplus inventory against current time-to-expiry and flags items for donation, animal feed, biofuel recycling, or composting.
  * Supports marking items as resolved or removing them from inventory.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3 (Custom Neumorphic UI styled with UMP brand colors), Vanilla JavaScript (ES6+)
* **Data Parsing:** [PapaParse 5.4.1](https://www.papaparse.com/) (client-side CSV parsing)
* **Storage:** Browser `localStorage` (`umpFoodlinkData`)

---

## 📁 Project Structure

```

UMP-food-link/
├── homepage.html       # Landing page, live stats, and interactive EPA waste sorter
├── student.html        # Student dashboard for browsing, reserving, and logging waste
├── cafe.html           # Kitchen staff dashboard for adding surplus and running batch AI analysis
├── foodlink.png        # Hero banner asset
├── css/
│   └── style.css       # Neumorphic design system, responsive grids, and UMP color tokens
└── js/
    ├── ai-utils.js     # localStorage state management, CSV ingestion, EPA logic, and waste insight calculations
    ├── home.js         # Homepage stats rendering and waste sorter controller
    ├── student.js      # Student food grid rendering, reservation, and waste logging handlers
    └── staff.js        # Staff inventory CRUD and batch expiry-based AI analyzer
```

Clone the repository:

Bash
git clone [https://github.com/NjabuloNhlabathi/UMP-food-link.git](https://github.com/NjabuloNhlabathi/UMP-food-link.git)
Open homepage.html directly in any modern web browser (or serve the folder with VS Code Live Server).
