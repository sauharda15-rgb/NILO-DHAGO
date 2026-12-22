<img width="1917" height="1058" alt="image" src="https://github.com/user-attachments/assets/23a55cdd-dd43-4bd6-a227-cd18ef5f4279" /># NILO-DHAG
JalSuraksha – Water Disaster Early Warning System
JalSuraksha is a location-based flood monitoring and early-warning web application designed to help people identify potential water-related disasters near their current location.

The application uses GPS location, rainfall information, river discharge, elevation data, historical flood exposure and community reports to estimate flood risk and provide safety recommendations.

Its main goal is to provide people with location-specific information so they can stay informed and take precautions before a water disaster occurs.

 Project Objectives
Detect the user's current location using GPS.

Estimate flood risk around the user's location.

Identify nearby rivers and potentially vulnerable areas.

Display flood-risk zones through an interactive map.

Provide early alerts about potential water-related disasters.

Allow users to submit community reports with photographs.

Provide safety recommendations based on the estimated risk.

Improve public awareness and disaster preparedness.

Main Features
1. Live Location Detection
Automatically detects the user's current location through GPS.

Displays the user's coordinates and nearby geographical information.

Refreshes location information when the user moves.

Uses Kathmandu as a simulated location if GPS access is unavailable.

2. Flood Risk Assessment
The application calculates a flood-risk score from 0 to 100 using multiple environmental factors.

The five risk categories are:

Risk Score	Risk Level
0–19	Low
20–37	Caution
38–57	Moderate
58–77	High
78–100	Critical
The application also displays a visual water-level gauge to help users understand the current risk level.

3. Interactive Risk Map
The application uses Leaflet.js to display geographical information.

Map features include:

User's current location.

Nearby rivers.

Estimated flood-risk zones.

Historical flood-record areas.

Community disaster reports.

Sample emergency shelter locations.

Users can enable or disable different map layers.

4. Community Disaster Reporting
Users can report water-related disasters by providing:

A photograph of the affected area.

GPS coordinates.

Location or nearby landmark.

Type of disaster.

Estimated water level.

Description of the situation.

Supported disaster types:

Flooding

River overflow

Flash flood

Waterlogging

Blocked drainage

Water-related landslides

Reports remain pending until they receive two confirmations.

5. Early Warning and Alerts
The application generates location-specific alerts based on estimated flood risk, rainfall, river conditions and nearby reports.

Users can:

View active alerts.

Enable browser notifications.

Check why an alert was generated.

View the affected area on the map.

6. Data Transparency
The application provides information about the data sources used for risk assessment.

It displays:

Rainfall and weather information.

River discharge.

Ground elevation.

Nearby rivers.

Community reports.

Historical flood exposure.

📊 Flood Risk Calculation
The application uses a weighted risk-assessment model.

Risk Factor	Weight
Current rainfall	18%
Rainfall forecast	18%
River discharge	24%
Terrain and river distance	16%
Historical flood records	12%
Community reports	12%
Total	100%
Each factor receives a score between 0 and 100.

The final risk score is calculated using:

Risk Score = Σ (Factor Score × Factor Weight)

Unavailable factors are excluded and the remaining weights are normalized.

If rainfall and river data are both unavailable, the application displays UNKNOWN RISK instead of incorrectly showing a low-risk condition.

🛠️ Technologies Used
Frontend
HTML5 – Application structure.

CSS3 – Styling and responsive design.

JavaScript – Application functionality and risk calculations.

Mapping and Location
Leaflet.js – Interactive maps.

Browser Geolocation API – GPS location detection.

OpenStreetMap – River and geographical information.

Esri Dark Gray Canvas – Map background.

External Data Sources
Open-Meteo API – Rainfall and weather forecasts.

GloFAS – Modelled river discharge information.

Open-Meteo Elevation API – Ground elevation.

Copernicus DEM – Elevation data.

Browser Features
Browser Notifications API.

FileReader API – Image reading.

Canvas API – Image compression.

Local browser storage – Community report storage.

 Project Structure
JalSuraksha/
│
├── index.html
│   ├── HTML structure
│   ├── CSS styling
│   ├── JavaScript functionality
│   ├── GPS integration
│   ├── Risk assessment system
│   ├── Interactive maps
│   ├── Community reporting
│   └── Alert system
│
└── README.md
The current prototype contains the HTML, CSS and JavaScript in a single HTML file.

 How to Run the Project
Download or clone the project.

Open the project folder.

Open index.html using a modern web browser.

Allow location permission when requested.

Wait for the application to collect geographical and environmental information.

Explore the dashboard, map, reports, alerts and data sections.

Important: GPS functionality generally requires HTTPS or localhost. Opening the application directly from a file may prevent some browser features from working.

 Privacy and Safety
Location permission is requested through the browser.

Community reports include location coordinates and photographs.

Users should only take photographs from a safe place.

The application should not be treated as an official disaster-warning authority.

Current Limitations
This project is currently a student prototype.

Some features require further development before real-world deployment:

Historical flood-record areas are illustrative.

Emergency shelter locations are sample placeholders.

Community reports are stored locally in the browser rather than a shared online database.

Official Nepal disaster warnings are not yet connected.

Browser notifications are not equivalent to a complete background push-notification service.

The GloFAS model has limited spatial resolution and may not detect every local flash flood.

A backend server and Firebase integration are required for reliable multi-user reporting and targeted push notifications.

Users should always follow official warnings from Nepal's Department of Hydrology and Meteorology (DHM), National Disaster Risk Reduction and Management Authority (NDRRMA), and their local ward office.

 Future Enhancements
Real-time flood monitoring through official river gauges.

Firebase integration for cloud storage and notifications.

Shared community reporting system.

Verified emergency shelter database.

AI-assisted analysis of uploaded flood photographs.

Flood-prone area identification and prioritization.

More accurate local flood prediction.

Nepali and English language support.

Offline emergency information and safety guidelines.

 Project Information
Project Name: JalSuraksha

Project Category: Water Disaster Management

Project Type: Web-Based Application

Primary Purpose: Flood Risk Assessment and Early Warning

Target Users: Residents, communities, travelers and disaster-management organizations.

 Our Mission
Our mission is to use technology, geographical information and community participation to help people understand water-related disaster risks around them.

JalSuraksha – Know the Risk. Stay Alert. Stay Safe.
