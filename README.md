# Assignment: Weather Dashboard (Offline, Mock Data Only)

## Goal

Build a responsive, accessible Weather Dashboard using only HTML, CSS, and vanilla JS.

No external APIs.

Use a local JSON file (mock data) for weather info.

### Timebox

Finish within 1 day (8–10 hours).

### Functional Requirements

#### Data Source (Local JSON)

Load weather data from /data/weather.json (no network APIs).

Schema example (you can add more cities):

## Core UI

Search (by city or country). Instant results as you type (case-insensitive).

City card shows:

City, country, local time (compute from timezone using Intl.DateTimeFormat).

Current temp, humidity, wind, condition (use simple emoji/icon from CSS).

Tabs or sections to view:

Hourly (next 24h)

Daily (next 7d) for the selected city.

## Units Toggle

### Units Toggle

°C / °F toggle affects all temperatures everywhere.

Persist selection in localStorage.

### Favorites

Star ⭐ any city to add to Favorites.

Favorites persist in localStorage and appear in a dedicated list at the top.

Clicking a favorite opens its details.

### Sorting & Filters

Sort cities by Temperature, Humidity, or Name (ascending/descending).

Simple filter:

- Hot (≥30°C)
- Mild (20–29°C)
- Cool (<20°C)
  (based on current temp in the active unit).

### Offline-First Constraint

All data is local; the app must work offline (no network beyond loading local files).

Do not use service workers (optional bonus below).

### Accessibility

### Accessibility

Keyboard operable: search, list navigation, tabs, toggles, and favorites.

Visible focus states.

Semantic HTML.

Use aria-pressed / aria-selected where appropriate.

### Responsive Design

Mobile: stacked layout, search and favorites easily reachable.

Desktop: grid/list of city cards left; details pane right (or a modal).

### Non-Functional Requirements

No frameworks or libraries (no React, Bootstrap, chart libs, lodash, etc.).

No inline JS/CSS (keep in app.js and styles.css).

Reasonable code organization and comments.

Files:

index.html

styles.css

app.js

data/weather.json (your mock data)

# Acceptance Criteria (Checklist)

- Loads from `/data/weather.json`; at least 12 cities present.
- Search filters the city list in real time (city or country).
- Selecting a city shows Current, Hourly (24h), and Daily (7d) blocks.
- °C/°F toggle updates all temps and persists across reloads.
- Can favorite cities (toggle star); favorites persist and are navigable.
- Sorting by Temperature/Humidity/Name works with asc/desc.
- Basic Hot/Mild/Cool filter works with the active unit.
- Fully keyboard operable with visible focus; proper ARIA where needed.
- Responsive layout: usable on mobile and desktop.
- No external APIs or libraries used.

## Evaluation Rubric (100 pts)

### Functionality (45)

- Data loading & rendering correctness (10)
- Search & selection flow (10)
- Units toggle with persistence (8)
- Favorites with persistence (7)
- Sorting & filters (10)

### UX & Responsiveness (20)

- Clean layout, readable typography, spacing (10)
- Mobile/desktop adaptability (10)

### Accessibility (15)

- Keyboard navigation & focus management (10)
- ARIA usage where appropriate (5)

### Code Quality (20)

- Structure, naming, comments (10)
- No libraries; simple, maintainable JS (10)

Hard-to-Google Bonus (+10) (optional)

### Hard-to-Google Bonus (+10) (optional)

Mini sparkline for hourly temps, drawn manually with `<canvas>` or inline `<svg>` (no libraries).

PWA: add a minimal service worker + manifest to truly cache assets/data offline.

### Sample UI Requirements (to avoid generic clones)

#### City List

City list items must display:

- City, Country
- Temp
- Condition

#### Details Pane

Details pane must include:

- A toggle group for Hourly/Daily.
- A compact legend for the Hot/Mild/Cool thresholds.
- A small info row:
  - Updated from local dataset
  - {city timezone local time}

#### Sorting Control

Sorting control: a single segmented control or dropdown + chevron button to flip asc/desc.

### Hints (allowed, not required)

#### Temperature Unit Conversion

F = C \* 9/5 + 32. Keep data in °C; derive °F on render.

#### Local Time

<code>new Intl.DateTimeFormat('en-US', { timeZone, timeStyle: 'short' }).format(new Date())</code>

#### Debouncing Search Input

Debounce search input (~150ms) to avoid excessive re-rendering.

#### Suggested State Shape

<code>{
unit: 'C' | 'F',
favorites: Set&lt;string&gt;,
sort: { by: 'temp'|'humidity'|'name', dir: 'asc'|'desc' },
filter: 'all' | 'hot' | 'mild' | 'cool',
selectedCityId: string | null
}</code>

### Deliverables

Zip/Git repo with:

- index.html
- styles.css
- app.js
- data/weather.json
