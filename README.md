# MTR Journey Explorer

COMP3421 Final Project (Solo) — Semester 1, 2026/27  
Interactive weighted routing and live departure explorer for the Hong Kong MTR network.

## What this app does

- Interactive schematic map of **10 heavy-rail lines** (pan, zoom, click stations)  
- **Fastest time** vs **Fewest stations** route comparison (transfer penalty included)  
- Station-by-station itinerary with ride / transfer / walk breakdown  
- **Live next-train departures** from the origin (official DATA.GOV.HK MTR API)  
- **Favourite Stations** CRUD with optional notes (persisted in `localStorage`)  
- **Saved Journeys** CRUD with name, note, load/edit/delete (persisted in `localStorage`)  
- Light / dark theme (preference saved)  
- Responsive layout (desktop → tablet → phone)  
- Same origin/destination validation with inline error message

## Prerequisites

- A modern desktop or mobile browser:  
  - Chrome, Edge, Firefox, or Safari (recent versions)  
- Network access **only** if you want live departure data  
  (routing, map, favourites, and saved journeys work fully offline)

No Node.js, no package install, no database, and no environment variables are required for the core app.

## How to run

### Option A — Open the file directly

1. Download / unzip the submission package.  
2. Open `source/client/index.html` (or the single HTML file provided) in your browser.  
   - Double-click the file, or  
   - Drag it into a browser window, or  
   - Use **File → Open**  
3. The map and controls load immediately.

### Option B — Deployed URL

Public Github URL: [https\://github.com/ivanyhcheng/COMP3421\_Project\_ChengYueHim\_25079541D](https://github.com/ivanyhcheng/COMP3421_Project_ChengYueHim_25079541D)&nbsp;

Demostration URL: [https\://ivanyhcheng.github.io/COMP3421\_Project\_ChengYueHim\_25079541D/](https://ivanyhcheng.github.io/COMP3421_Project_ChengYueHim_25079541D/)&nbsp;

## Environment variables

None. There is no `.env` file and no secrets.

Optional: if you later proxy the MTR API, document any keys here. The current build calls the public endpoint directly:

```
https://rt.data.gov.hk/v1/transport/mtr/getSchedule.php?line={LINE}&sta={STA}
```

## Database setup

None.

User data is stored in the browser:

| Key | Content |
| :---- | :---- |
| `mtr-fav-stations` | Favourite stations \+ notes |
| `mtr-saved-journeys` | Saved routes (origin, dest, mode, name, note, total time) |
| `mtr-theme` | `light` or `dark` |

Clearing site data for this origin will reset favourites, journeys, and theme.

## Test accounts

Not applicable — there is no login or authentication.

### Suggested manual test path

1. Set **Origin** \= Tuen Mun, **Destination** \= Disneyland Resort (defaults).  
2. Compare **Fastest time** vs **Fewest stations**.  
3. Open **Station-by-station times** and confirm the itinerary.  
4. Click **★ Fav Origin**, add a note (e.g. “Home”), confirm it appears in the list and on the map (gold highlight).  
5. Click **💾 Save current route**, give it a name, confirm it appears under Saved Journeys.  
6. Refresh the page — favourites and journeys must still be present.  
7. Set Origin and Destination to the **same** station — a red inline error should appear and the route should clear.  
8. Change one station — error clears and routing works again.  
9. Select a departure direction and wait for live times (or an offline error message).  
10. Toggle **Theme** and reload — theme should persist.  
11. Resize the window below \~600px — layout should stack without horizontal scroll.

## Project structure (submission package)

```
COMP3421_Project_ChengYueHim_25079541D/
├── report.pdf
├── contribution-declaration.pdf   # Solo Project Statement only
├── ai-use.md
├── README.md                      # this file
├── source/
│   └── client/
│       └── MTR_JourneyExplorer.html             # full application (single file)
│       └── images/
│            └── PolyULogo.png            # PolyU icon
└── demo_video.mp4                          # backup recording
```

If the HTML is submitted as a single top-level file, place it under `source/client/` as above for consistency with the course template.

## Features map (solo baseline)

| Criterion | This project |
| :---- | :---- |
| Functional views | Map, analytics, journey controls, live departures, favourites, saved journeys |
| Data entities | Favourite Station, Saved Journey |
| CRUD flows | Full C/R/U/D for both entities \+ `localStorage` persistence |
| Server / database | Optional — not used (client-only) |
| Responsive | Breakpoints at 1050px and 600px |

## Known limitations

- Travel times are schematic estimates (fixed inter-station minutes \+ 4-minute transfer penalty), not live timetable predictions.  
- Only two walking links are modelled (Central ↔ Hong Kong, Tsim Sha Tsui ↔ East Tsim Sha Tsui).  
- Live arrivals depend on the public MTR API; some stations/directions may return empty data; offline use shows a clear error and the rest of the app remains usable.  
- CRUD note/name editing uses browser `prompt` / `confirm` dialogs (functional, not a custom modal).  
- Light rail and non-MTR modes are out of scope.  
- No multi-device sync (data is local to the browser profile).

## Browser notes

- **Chrome / Edge**: full support including live API.  
- **Firefox / Safari**: full support; if live API fails under `file://`, use a local static server (Option B).  
- Touch: pan with one finger; pinch to zoom on the map.

## Author

Solo project for COMP3421 Web Application Design and Development  
The Hong Kong Polytechnic University — Semester 1, 2026/27

For questions about this submission, contact the student named on the report cover and contribution declaration.