# Skitourenguru

## Overview

- a lot of business information
- a new web app should be developed for the winter 2025/2026 (~200k CHF) see news 05.01.2025 [news](https://www.skitourenguru.ch/news-view) or [future](https://info.skitourenguru.ch/index.php/future)

## Technical

- not oss
- no information about technologies used
- an app using flutter should be in progress [future](https://info.skitourenguru.ch/index.php/future)

### Home

- Map tiles: https://services.arcgisonline.com/


#### Switzerland

- Map tiles [WMTS geo.admin.ch](https://www.geo.admin.ch/de/wmts-verfuegbare-dienste-und-daten)
- Routes: https://map.skitourenguru.ch/Switzerland_Routes.tms?x=536&y=362&z=10 application/vnd.mapbox-vector-tile
- Slope classes: https://map.skitourenguru.ch/AP_SG_SACM5.tms?x=34352&y=23193&z=16
- A lot of different API used for overlay maps 

#### Eastern Alps (incl. Bavaria und South Tyrol)

- Map tile: https://map.skitourenguru.ch/AP_SG_TOPO_MINI.tms?x=273&y=180&z=9
- Routes: map.skitourenguru.ch/Austria_Routes.tms

#### France
- Map tile: https://map.skitourenguru.ch/AP_SG_TOPO_MINI.tms?x=273&y=180&z=9
- Routes: map.skitourenguru.ch/France_Routes.tms

#### Northwest-Italy
- Map tile: https://map.skitourenguru.ch/AP_SG_TOPO_MINI.tms?x=135&y=90&z=8
- Routes: map.skitourenguru.ch/ItalyWest_Routes.tms

#### Northeast-Italy
- Map tile: https://map.skitourenguru.ch/AP_SG_TOPO_MINI.tms?x=135&y=90&z=8
- Routes: map.skitourenguru.ch//ItalyEast_Routes.tms

### DeepSeek skitourenguru techstack analysis guesses

Analyzing [Skitourenguru.ch](https://www.skitourenguru.ch), here's a breakdown of the likely technologies used to build the web application:

### **Frontend Technologies**
1. **JavaScript Framework**  
   - Likely **React.js** or **Vue.js** (modern, component-based structure with smooth transitions).
   - Some interactive elements suggest a reactive frontend framework.

2. **Mapping & Geospatial Features**  
   - Uses **Mapbox GL JS** or **Leaflet** for the interactive ski tour maps.
   - Topographic overlays and route rendering suggest specialized GIS integration.

3. **UI/UX & Styling**  
   - **Tailwind CSS** or a similar utility-first CSS framework (clean, responsive design).
   - Custom SVG icons and animations for weather/tour visuals.

4. **State Management**  
   - Possibly **Redux** or **Zustand** (for managing complex tour filters and user preferences).

### **Backend Technologies**
1. **Server & API**  
   - Likely **Node.js (Express.js)** or **Python (Django/Flask)** for the backend API.
   - RESTful or GraphQL endpoints for fetching tour data, weather, and avalanche info.

2. **Database**  
   - **PostgreSQL** (for structured tour data) + **PostGIS** (for geospatial queries).
   - Could also use **MongoDB** if some data is document-based.

3. **Authentication**  
   - OAuth (Google/Facebook) or JWT for user accounts (if they exist).

### **Third-Party Integrations**
- **Weather Data** – Likely from **MeteoSwiss** or a similar provider.
- **Avalanche Reports** – Integrated from **SLF (WSL Institute for Snow and Avalanche Research)**.
- **Analytics** – Probably **Google Analytics** or **Plausible** for tracking.

### **Hosting & Infrastructure**
- **Cloud Hosting** – Possibly **Vercel**, **Netlify**, or **AWS** (for frontend).
- **Backend Hosting** – Could be **DigitalOcean**, **AWS Lambda**, or **Heroku**.
- **CDN** – Likely **Cloudflare** for faster asset delivery.

### **Additional Observations**
- The site loads quickly, suggesting **SSR (Next.js/Nuxt.js)** or efficient static generation.
- The map-heavy interface implies heavy use of **WebGL** for rendering.
- The clean UI suggests a modern **design system** (like Material UI or a custom one).

Would you like me to check specific aspects (e.g., headers, source code) for more precise tech detection?
