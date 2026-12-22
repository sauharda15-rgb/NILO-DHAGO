# JalSuraksha

**Water Disaster Early Warning System**

> Know the Risk. Stay Alert. Stay Safe.

JalSuraksha is a location-based flood monitoring and early-warning web application that helps people identify potential water-related disasters near their current location.

It uses GPS location, rainfall information, river discharge, elevation data, historical flood exposure and community reports to estimate flood risk and provide safety recommendations. Its main goal is to give people location-specific information so they can stay informed and take precautions before a water disaster occurs.

> [!WARNING]
> JalSuraksha is a student prototype, **not** an official disaster-warning authority. Always follow warnings from Nepal's Department of Hydrology and Meteorology (DHM), the National Disaster Risk Reduction and Management Authority (NDRRMA) and your local ward office.

---

## Table of Contents

- [Project Objectives](#project-objectives)
- [Main Features](#main-features)
- [Flood Risk Calculation](#flood-risk-calculation)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Privacy and Safety](#privacy-and-safety)
- [Current Limitations](#current-limitations)
- [Future Enhancements](#future-enhancements)
- [Project Information](#project-information)
- [Our Mission](#our-mission)

---

## Project Objectives

- Detect the user's current location using GPS.
- Estimate flood risk around that location.
- Identify nearby rivers and potentially vulnerable areas.
- Display flood-risk zones on an interactive map.
- Provide early alerts about potential water-related disasters.
- Allow users to submit community reports with photographs.
- Provide safety recommendations based on the estimated risk.
- Improve public awareness and disaster preparedness.

---

## Main Features

### Live Location Detection

- Automatically detects the user's location through GPS.
- Displays coordinates and nearby geographical information.
- Refreshes location information when the user moves.
- Uses Kathmandu as a simulated location if GPS is unavailable.

### Flood Risk Assessment

The application calculates a flood-risk score from 0 to 100 using multiple environmental factors, and shows a visual water-level gauge.

| Risk Score | Risk Level |
|:----------:|------------|
| 0–19       | Low        |
| 20–37      | Caution    |
| 38–57      | Moderate   |
| 58–77      | High       |
| 78–100     | Critical   |

### Interactive Risk Map

Built with Leaflet.js, the map shows:

- The user's current location
- Nearby rivers
- Estimated flood-risk zones
- Historical flood-record areas
- Community disaster reports
- Sample emergency shelter locations

Users can turn map layers on or off.

### Community Disaster Reporting

Each report includes:

- A photograph of the affected area
- GPS coordinates
- Location or nearby landmark
- Type of disaster
- Estimated water level
- Description of the situation

**Supported disaster types:** flooding, river overflow, flash flood, waterlogging, blocked drainage and water-related landslides.

> [!NOTE]
> Reports remain **pending** until they receive two confirmations.

### Early Warning and Alerts

Alerts are generated from estimated flood risk, rainfall, river conditions and nearby reports. Users can:

- View active alerts
- Enable browser notifications
- Check why an alert was generated
- View the affected area on the map

### Data Transparency

The application shows the data behind each risk assessment:

- Rainfall and weather information
- River discharge
- Ground elevation
- Nearby rivers
- Community reports
- Historical flood exposure

---

## Flood Risk Calculation

The application uses a weighted risk-assessment model. Each factor receives a score from 0 to 100.

| Risk Factor                | Weight   |
|----------------------------|---------:|
| Current rainfall           | 18%      |
| Rainfall forecast          | 18%      |
| River discharge            | 24%      |
| Terrain and river distance | 16%      |
| Historical flood records   | 12%      |
| Community reports          | 12%      |
| **Total**                  | **100%** |

```text
Risk Score = Σ (Factor Score × Factor Weight)
```

- Unavailable factors are excluded and the remaining weights are normalized.
- If rainfall **and** river data are both unavailable, the application shows **UNKNOWN RISK** instead of a misleading low-risk result.

---

## Technologies Used

| Category | Technology | Purpose |
|----------|------------|---------|
| Frontend | HTML5 | Application structure |
| Frontend | CSS3 | Styling and responsive design |
| Frontend | JavaScript | Functionality and risk calculations |
| Mapping | Leaflet.js | Interactive maps |
| Location | Browser Geolocation API | GPS location detection |
| Map data | OpenStreetMap | River and geographical information |
| Map data | Esri Dark Gray Canvas | Map background |
| External data | Open-Meteo API | Rainfall and weather forecasts |
| External data | GloFAS | Modelled river discharge |
| External data | Open-Meteo Elevation API | Ground elevation |
| External data | Copernicus DEM | Elevation data |
| Browser | Notifications API | Alerts |
| Browser | FileReader API | Image reading |
| Browser | Canvas API | Image compression |
| Browser | Local storage | Community report storage |

---

## Project Structure

```text
NILO-DHAGO/
├── baahavalerts.html   # HTML, CSS and JavaScript (single-file prototype)
└── README.md           # Project documentation
```

The single HTML file contains the interface, styling, GPS integration, risk assessment, maps, community reporting and alert system.

---

## How to Run

1. Download or clone the repository.
2. Open the project folder.
3. Open `baahavalerts.html` in a modern web browser.
4. Allow location permission when asked.
5. Wait for the application to collect geographical and environmental data.
6. Explore the dashboard, map, reports, alerts and data sections.

> [!IMPORTANT]
> GPS generally requires HTTPS or `localhost`. Opening the file directly may stop some browser features from working.

---

## Privacy and Safety

- Location permission is requested through the browser.
- Community reports include location coordinates and photographs.
- Only take photographs from a safe place.

---

## Current Limitations

- Historical flood-record areas are illustrative.
- Emergency shelter locations are sample placeholders.
- Community reports are stored in the browser, not in a shared online database.
- Official Nepal disaster warnings are not yet connected.
- Browser notifications are not a complete background push-notification service.
- The GloFAS model has limited spatial resolution and may miss local flash floods.
- A backend server and Firebase integration are needed for reliable multi-user reporting and targeted push notifications.

---

## Future Enhancements

- [ ] Real-time monitoring through official river gauges
- [ ] Firebase integration for cloud storage and notifications
- [ ] Shared community reporting system
- [ ] Verified emergency shelter database
- [ ] AI-assisted analysis of flood photographs
- [ ] Flood-prone area identification and prioritization
- [ ] More accurate local flood prediction
- [ ] Nepali and English language support
- [ ] Offline emergency information and safety guidelines

---

## Project Information

| Field | Details |
|---|---|
| **Project Name** | JalSuraksha |
| **Category** | Water Disaster Management |
| **Type** | Web-based application |
| **Primary Purpose** | Flood risk assessment and early warning |
| **Target Users** | Residents, communities, travelers and disaster-management organizations |

---

## Our Mission

To use technology, geographical information and community participation to help people understand the water-related disaster risks around them.

<p align="center"><b>JalSuraksha – Know the Risk. Stay Alert. Stay Safe.</b></p>
