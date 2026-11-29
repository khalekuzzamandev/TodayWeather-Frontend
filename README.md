# 🌤️ TodayWeather – Global Weather Dashboard
<p align="center">
  <a href="https://today-weather-frontend-394k.vercel.app">
    <img src="https://img.shields.io/badge/Live-Demo-success?style=for-the-badge" />
  </a>
  <a href="https://github.com/khalekuzzamandev/TodayWeather-Frontend">
    <img src="https://img.shields.io/badge/Client-Repository-blue?style=for-the-badge" />
  </a>
  <a href="https://github.com/khalekuzzamandev/TodayWeather-Frontend">
    <img src="https://img.shields.io/badge/Server-Repository-orange?style=for-the-badge" />
  </a>
</p>

---

## 📸 Project Screenshot

<p align="center">
  <img src="./TodayWeatherBannerImage.PNG" alt="TodayWeather Dashboard Preview" width="100%" />
</p>
📖 About The Project

TodayWeather is a modern, responsive global weather dashboard built with Next.js, React, TypeScript, and Tailwind CSS. It provides real-time weather information, hourly forecasts, 7-day weather predictions, air quality monitoring, and interactive map-based location visualization.

The application integrates Open-Meteo APIs, OpenStreetMap, and browser geolocation to deliver location-based weather information for cities worldwide.

Designed with a premium dark interface, smooth animations, and an intuitive user experience, TodayWeather makes it easy to explore weather conditions across different locations.

📸 Project Preview

<p align="center">
  <img src="./Today%20weather.PNG" alt="TodayWeather Dashboard Preview" width="100%" />
</p>

✨ Features

🌍 1. Global City Search & Custom Location

Search for cities and countries worldwide.

Dynamic location suggestions using Open-Meteo Geocoding API.

Display city, region, country, and location details.

Select a custom location to retrieve weather information.

Automatically retrieve the user's current location using browser Geolocation API.

Reverse geocoding to identify the current city using OpenStreetMap Nominatim.

Handle location permission errors and unavailable location services.

Save the selected location for subsequent page visits.

🌡️ 2. Current Weather Dashboard

Real-time weather conditions.

Current temperature and feels-like temperature.

Weather condition descriptions and dynamic weather visuals.

Humidity and wind speed.

Atmospheric pressure and visibility.

Wind direction and cloud coverage.

Precipitation and UV index.

Sunrise and sunset information.

Local timezone and last updated time.

📊 3. Weather Highlights

Detailed weather information displayed through dedicated dashboard cards.

Feels Like Temperature.

Humidity.

Wind Speed.

Visibility.

UV Index.

Atmospheric Pressure.

Cloud Coverage.

Precipitation.

⏰ 4. Hourly Weather Forecast

Next 24-hour weather forecast.

Hourly temperature updates.

Weather condition indicators.

Rain probability.

Precipitation information.

Wind speed forecast.

📅 5. 7-Day Weather Forecast

Seven-day weather predictions.

Daily maximum and minimum temperatures.

Weather condition descriptions.

Daily precipitation probability.

Maximum wind speed.

Sunrise and sunset information.

Daily UV index forecast.

🌫️ 6. Air Quality Monitoring

Integrated with the Open-Meteo Air Quality API.

US Air Quality Index (US AQI).

European Air Quality Index.

PM2.5 concentration.

PM10 concentration.

Carbon Monoxide (CO).

Nitrogen Dioxide (NO₂).

Sulphur Dioxide (SO₂).

Ozone (O₃).

AQI health status classification.

🗺️ 7. Interactive Weather Map

Interactive maps using Leaflet and React Leaflet.

OpenStreetMap tile integration.

Selected location visualization.

Dynamic map positioning using latitude and longitude.

Location markers with city information.

Map zoom and navigation controls.

⭐ 8. Favorite Locations

Save frequently visited cities.

Add and remove favorite locations.

Quick access to saved cities.

Persistent favorite locations using browser LocalStorage.

Manage saved locations across page visits.

🌎 9. City Comparison

Compare weather snapshots across different global cities.

New York.

Paris.

Tokyo.

London.

Temperature comparison.

Weather condition overview.

🎨 10. Modern User Interface

Premium dark and light themes.

Celsius (°C) and Fahrenheit (°F) conversion.

Dynamic weather-themed backgrounds.

Smooth animations and transitions using Framer Motion.

Modern icons using Lucide React.

Responsive layouts for mobile, tablet, laptop, and desktop.

Clean dashboard cards and interactive components.

⚡ 11. Performance & Error Handling

Asynchronous API integration.

Loading indicators and error states.

API request cancellation using AbortController.

Location permission error handling.

Graceful handling of unavailable weather and air quality data.

Persistent user preferences using LocalStorage.

🛠️ Technology Stack

Frontend

Next.js 16 – React framework with App Router.

React 19 – Component-based UI development.

TypeScript – Type-safe development.

Tailwind CSS 4 – Utility-first styling.

Libraries & Packages

Framer Motion – Animations and transitions.

Lucide React – Modern icon library.

React Icons – Additional icon support.

Leaflet – Interactive maps.

React Leaflet – React integration for Leaflet.

Recharts – Data visualization library.

HeroUI – UI components.

Zod – Schema validation.

clsx – Conditional class management.

APIs & Data Sources

Open-Meteo Weather API – Current weather and forecasts.

Open-Meteo Geocoding API – Global city search.

Open-Meteo Air Quality API – Air quality information.

Browser Geolocation API – Current device location.

OpenStreetMap – Map tiles and geographic data.

Nominatim API – Reverse geocoding.

📂 Project Structure

TodayWeather-Frontend/
│
├── .vscode/
│
├── assets/
│
├── docs/
│
├── public/
│
├── images/
│
├── src/
│   │
│   ├── app/
│   │   ├── about/
│   │   ├── air-quality/
│   │   ├── compare/
│   │   ├── contact/
│   │   ├── favorites/
│   │   ├── forecast/
│   │   ├── map/
│   │   ├── privacy/
│   │   ├── terms/
│   │   │
│   │   ├── error.tsx
│   │   ├── globals.css
│   │   ├── icon.png
│   │   ├── layout.tsx
│   │   ├── loading.tsx
│   │   ├── not-found.tsx
│   │   └── page.tsx
│   │
│   ├── components/
│   │   ├── weather-dashboard.tsx
│   │   └── weather-map.tsx
│   │
│   └── lib/
│       └── weather.ts
│
├── .gitignore
├── AGENTS.md
├── README.md
├── Today weather.PNG
├── TodayWeatherBannerImage.PNG
├── eslint.config.mjs
├── next.config.ts
├── package-lock.json
├── package.json
└── tsconfig.json

🚀 Getting Started

Follow these instructions to run TodayWeather locally.

Prerequisites

Make sure you have installed:

Node.js (v20 or later recommended)

npm

Git

1. Clone the Repository

git clone https://github.com/khalekuzzamandev/TodayWeather-Frontend.git

2. Navigate to the Project Directory

cd TodayWeather-Frontend

3. Install Dependencies

npm install

4. Start the Development Server

npm run dev

5. Open in Browser

Visit:

http://localhost:3000

🔑 Environment Variables

TodayWeather uses public API endpoints that do not require an API key for its basic functionality.

No additional environment variables are required for the current API integration.

API Services

Service

API Endpoint

Geocoding

geocoding-api.open-meteo.com

Weather Forecast

api.open-meteo.com

Air Quality

air-quality-api.open-meteo.com

Reverse Geocoding

nominatim.openstreetmap.org

Map Tiles

tile.openstreetmap.org

📡 API Integration

1. Open-Meteo Geocoding API

Used for searching cities worldwide and retrieving geographic coordinates.

https://geocoding-api.open-meteo.com/v1/search

2. Open-Meteo Weather API

Used for retrieving current weather, hourly forecasts, and 7-day forecasts.

https://api.open-meteo.com/v1/forecast

3. Open-Meteo Air Quality API

Used for retrieving AQI and air pollution indicators.

https://air-quality-api.open-meteo.com/v1/air-quality

4. OpenStreetMap Nominatim

Used for reverse geocoding to identify a city or nearby location from geographic coordinates.

https://nominatim.openstreetmap.org/reverse

💾 Local Storage

TodayWeather uses browser LocalStorage to persist selected user preferences and locations.

Storage Key

Purpose

todayweather-theme

Saves selected theme

todayweather-favorites

Stores favorite locations

todayweather-selected-location

Stores the selected location

🧪 Available Scripts

Command

Description

npm run dev

Start development server

npm run build

Create production build

npm run start

Start production server

npm run lint

Run ESLint checks

🌐 Deployment

The application is deployed using Vercel.

Live Demo: https://today-weather-frontend-394k.vercel.app/

To deploy your own version:

Push the project to GitHub.

Import the repository into Vercel.

Configure the framework settings.

Deploy the application.

📱 Responsive Design

TodayWeather is designed to provide a consistent experience across different screen sizes.

Mobile devices.

Tablets.

Laptops.

Desktop screens.

The interface adapts to different screen widths while maintaining usability and visual consistency.

⚠️ Location Permissions

The application uses browser Geolocation API to retrieve the device's current coordinates.

For accurate location-based weather information:

Allow location access in your browser.

Enable device location services.

Select Use My Location.

Alternatively, search for any city or country manually.

If location access is unavailable, users can still search for locations manually.

🙌 Acknowledgements

Special thanks to the following services and technologies:

Open-Meteo – Weather, geocoding, and air quality APIs.

OpenStreetMap – Open-source mapping data.

Nominatim – Reverse geocoding.

Next.js – React framework.

React – UI library.

Tailwind CSS – CSS framework.

Framer Motion – Animation library.

Lucide – Icon library.

👨‍💻 Developer

Md. Khalekuzzaman

Frontend Developer | Full Stack Developer

GitHub: https://github.com/khalekuzzamandev

LinkedIn: https://www.linkedin.com/in/khalekuzzamandev/

Portfolio: https://khalekuzzaman.vercel.app/

<p align="center">
  ⭐ If you find this project useful, consider giving it a star on GitHub!
</p>

<p align="center">
  Built with ❤️ by Md. Khalekuzzaman
</p>
