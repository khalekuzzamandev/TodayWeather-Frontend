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

---

## 📖 About The Project

TodayWeather is a modern, responsive global weather dashboard developed using Next.js, React, TypeScript, and Tailwind CSS. It provides real-time weather information, hourly forecasts, 7-day weather predictions, air quality monitoring, and interactive map-based location visualization.

The application integrates Open-Meteo APIs, OpenStreetMap, and browser geolocation to deliver location-based weather information for cities worldwide.

With a premium dark-themed interface, intuitive navigation, and interactive weather components, TodayWeather makes exploring global weather conditions simple and convenient.

---

## ✨ Features

### 🌍 1. Global City Search & Location Detection

- Search for cities and countries worldwide.
- Dynamic location suggestions using Open-Meteo Geocoding API.
- Display city, region, and country information.
- Search and select custom locations.
- Automatic location detection using Browser Geolocation API.
- Reverse geocoding using OpenStreetMap Nominatim.
- Handle location permission errors and unavailable location services.
- Retrieve weather information based on selected coordinates.

### 🌡️ 2. Current Weather Dashboard

- Current weather conditions.
- Real-time temperature and feels-like temperature.
- Weather condition descriptions and icons.
- Humidity and wind speed.
- Atmospheric pressure and visibility.
- Wind direction and cloud coverage.
- Precipitation and UV index.
- Sunrise and sunset information.
- Local timezone and last updated time.

### 📊 3. Weather Highlights

Detailed weather information through dedicated dashboard cards.

- Feels Like Temperature.
- Humidity.
- Wind Speed.
- Visibility.
- UV Index.
- Atmospheric Pressure.
- Cloud Coverage.
- Precipitation.

### ⏰ 4. Hourly Weather Forecast

- Next 24-hour weather forecast.
- Hourly temperature updates.
- Weather condition indicators.
- Rain probability.
- Precipitation information.
- Wind speed forecast.

### 📅 5. 7-Day Weather Forecast

- Seven-day weather predictions.
- Daily maximum and minimum temperatures.
- Weather condition descriptions.
- Daily precipitation probability.
- Maximum wind speed.
- Sunrise and sunset information.
- Daily UV index forecast.

### 🌫️ 6. Air Quality Monitoring

Integrated with Open-Meteo Air Quality API.

- US Air Quality Index (US AQI).
- European Air Quality Index (European AQI).
- PM2.5 concentration.
- PM10 concentration.
- Carbon Monoxide (CO).
- Nitrogen Dioxide (NO₂).
- Sulphur Dioxide (SO₂).
- Ozone (O₃).
- AQI health status classification.

### 🗺️ 7. Interactive Weather Map

- Interactive maps using Leaflet and React Leaflet.
- OpenStreetMap tile integration.
- Selected location visualization.
- Dynamic map positioning using latitude and longitude.
- Location markers.
- Map zoom and navigation controls.

### ⭐ 8. Favorite Locations

- Save frequently visited cities.
- Add and remove favorite locations.
- Quick access to saved cities.
- Persistent favorite locations using browser LocalStorage.
- Manage saved locations.

### 🌎 9. City Comparison

Compare weather conditions across different global cities.

- New York.
- Paris.
- Tokyo.
- London.
- Temperature comparison.
- Weather condition overview.
- City-based weather snapshots.

### 🎨 10. Modern User Interface

- Premium dark and light themes.
- Celsius (°C) and Fahrenheit (°F) conversion.
- Dynamic weather-themed visuals.
- Smooth animations and transitions using Framer Motion.
- Modern icons using Lucide React.
- Responsive layouts for mobile, tablet, laptop, and desktop.
- Clean dashboard cards and intuitive navigation.

### ⚡ 11. Performance & Error Handling

- Asynchronous API integration.
- Loading indicators and error states.
- API request cancellation using AbortController.
- Location permission error handling.
- Graceful handling of unavailable weather and air quality data.
- Persistent user preferences using LocalStorage.

---

## 🛠️ Technology Stack

### Frontend

- **Next.js 16** – React framework with App Router.
- **React 19** – Component-based UI development.
- **TypeScript** – Type-safe development.
- **Tailwind CSS 4** – Utility-first CSS framework.

### Libraries & Packages

- **Framer Motion** – Animations and transitions.
- **Lucide React** – Modern icon library.
- **React Icons** – Additional icon support.
- **Leaflet** – Interactive maps.
- **React Leaflet** – React integration for Leaflet.
- **Recharts** – Data visualization.
- **Zod** – Schema validation.
- **clsx** – Conditional class management.

### APIs & Data Sources

- **Open-Meteo Weather API** – Weather information and forecasts.
- **Open-Meteo Geocoding API** – Global city search.
- **Open-Meteo Air Quality API** – Air quality information.
- **Browser Geolocation API** – Current device location.
- **OpenStreetMap** – Map tiles and geographic data.
- **Nominatim API** – Reverse geocoding.

---

## 📂 Project Structure

```text
TodayWeather-Frontend/
│
├── .vscode/
├── assets/
├── docs/
├── public/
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
├── eslint.config.mjs
├── next.config.ts
├── package-lock.json
├── package.json
└── tsconfig.json
```

---

## 🚀 Getting Started

Follow these instructions to run TodayWeather locally.

### Prerequisites

Make sure you have installed:

- Node.js 20 or later.
- npm.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/khalekuzzamandev/TodayWeather-Frontend.git
```

### 2. Navigate to the Project Directory

```bash
cd TodayWeather-Frontend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

### 5. Open in Browser

Visit:

```text
https://today-weather-frontend-394k.vercel.app
```

---

## 📡 API Integration

TodayWeather uses public APIs to retrieve weather, location, and air quality information.

### 1. Open-Meteo Geocoding API

Used for searching cities worldwide and retrieving geographic coordinates.

https://geocoding-api.open-meteo.com/v1/search

### 2. Open-Meteo Weather API

Used for retrieving current weather, hourly forecasts, and daily weather predictions.

https://api.open-meteo.com/v1/forecast

### 3. Open-Meteo Air Quality API

Used for retrieving AQI and air pollution information.

https://air-quality-api.open-meteo.com/v1/air-quality

### 4. OpenStreetMap Nominatim

Used for reverse geocoding to identify locations from geographic coordinates.

https://nominatim.openstreetmap.org/reverse

### 5. OpenStreetMap

Used for interactive map tiles and geographic visualization.

https://www.openstreetmap.org/

---

## 🔑 Environment Variables

The current public API integrations do not require API keys for basic functionality.

No additional environment variables are required for the documented API services.

---

## 🧪 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Create production build |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint checks |

---

## 📱 Responsive Design

TodayWeather is designed to provide a consistent experience across different screen sizes.

- Mobile devices.
- Tablets.
- Laptops.
- Desktop screens.

The interface adapts to different screen widths while maintaining usability and visual consistency.

---

## 📍 Location Permissions

TodayWeather uses the Browser Geolocation API to retrieve the device's current coordinates.

For location-based weather information:

1. Allow location access in your browser.
2. Enable device location services.
3. Select **Use My Location**.
4. Alternatively, search for any city or country manually.

If location access is unavailable, users can still search for locations manually.

---

## 🌐 Deployment

The application is deployed using Vercel.

**Live Demo:** https://today-weather-frontend-394k.vercel.app/

To deploy your own version:

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Configure the framework settings.
4. Deploy the application.

---

## 🙌 Acknowledgements

Special thanks to the following services and technologies:

- [Open-Meteo](https://open-meteo.com/) – Weather, geocoding, and air quality APIs.
- [OpenStreetMap](https://www.openstreetmap.org/) – Open-source mapping data.
- [Nominatim](https://nominatim.org/) – Reverse geocoding.
- [Next.js](https://nextjs.org/) – React framework.
- [React](https://react.dev/) – UI library.
- [Tailwind CSS](https://tailwindcss.com/) – CSS framework.
- [Framer Motion](https://motion.dev/) – Animation library.
- [Lucide](https://lucide.dev/) – Icon library.

---

## 👨‍💻 Developer

**Md. Khalekuzzaman**

Frontend Developer | Full Stack Developer

- **GitHub:** https://github.com/khalekuzzamandev
- **LinkedIn:** https://www.linkedin.com/in/khalekuzzamandev/
- **Portfolio:** https://khalekuzzaman.vercel.app/

---

<p align="center">
  ⭐ If you find this project useful, consider giving it a star on GitHub!
</p>

<p align="center">
  Built with ❤️ by Md. Khalekuzzaman
</p>
