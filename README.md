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


TodayWeather is a premium, responsive global weather dashboard built with **Next.js, React 19, TypeScript, and Tailwind CSS**. It provides real-time weather information, hourly forecasts, 7-day weather predictions, air quality insights, and interactive map-based location views using live Open-Meteo APIs.

The application is designed to deliver a smooth and intuitive weather experience with modern UI, beautiful animations, and support for both desktop and mobile devices.

## 🌐 Live Demo

**Live Website:** [TodayWeather](https://today-weather-frontend-394k.vercel.app/)

**GitHub Repository:** [TodayWeather-Frontend](https://github.com/khalekuzzamandev/TodayWeather-Frontend)

---

## ✨ Features

### 🌍 Global Weather Search
- Search for cities worldwide.
- Live city suggestions using Open-Meteo Geocoding API.
- Select a city to view its weather information.
- Support for location-based weather information.

### 🌡️ Weather Information
- Real-time current weather conditions.
- Current temperature and feels-like temperature.
- Humidity, wind speed, and atmospheric pressure.
- Sunrise and sunset information.
- Weather condition descriptions.

### 📅 Weather Forecast
- Hourly weather forecast.
- 7-day weather outlook.
- Daily maximum and minimum temperatures.
- Weather condition indicators.
- Detailed forecast information.

### 🌫️ Air Quality Monitoring
- Live air quality information using Open-Meteo Air Quality API.
- Air Quality Index (AQI).
- Air pollution insights.
- Air quality status and health-related indicators.

### 🗺️ Interactive Weather Map
- Interactive map using Leaflet and React Leaflet.
- OpenStreetMap tile integration.
- Selected city location marker.
- Map-based location visualization.

### ⭐ Favorite Locations
- Save favorite cities.
- Access favorite locations quickly.
- Remove cities from favorites.
- Persistent favorites using browser Local Storage.

### 🎨 Modern User Interface
- Premium and modern dashboard design.
- Dark and Light theme support.
- Celsius (°C) and Fahrenheit (°F) temperature conversion.
- Smooth animations using Framer Motion.
- Responsive layouts for mobile, tablet, and desktop.
- Clean weather cards and interactive components.

### ⚡ Performance & Reliability
- Live weather data integration.
- Loading indicators and error handling.
- Graceful API failure handling.
- Responsive and optimized components.
- Honest unavailable states when external APIs fail.

---

## 🛠️ Tech Stack

### Frontend
- **Next.js** – React framework with App Router.
- **React 19** – Component-based UI development.
- **TypeScript** – Type-safe development.
- **Tailwind CSS** – Utility-first styling.

### Libraries & Tools
- **Framer Motion** – Smooth animations and transitions.
- **Lucide React** – Modern icon library.
- **Leaflet** – Interactive maps.
- **React Leaflet** – React integration for Leaflet.
- **Local Storage** – Persistent favorite city management.

### APIs & Data Sources
- **Open-Meteo Weather API** – Current weather and forecasts.
- **Open-Meteo Geocoding API** – Global city search.
- **Open-Meteo Air Quality API** – Air quality information.
- **OpenStreetMap** – Interactive map tiles.

---

## 📂 Project Structure

```text
TodayWeather/
│
├── public/
│   └── assets/
│
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   │
│   ├── components/
│   │   ├── dashboard/
│   │   ├── weather/
│   │   ├── forecast/
│   │   ├── air-quality/
│   │   ├── map/
│   │   └── ui/
│   │
│   └── lib/
│       ├── api/
│       ├── utils/
│       └── types/
│
├── docs/
│   ├── API_DOCUMENTATION.md
│   ├── PROJECT_STRUCTURE.md
│   └── SETUP_GUIDE.md
│
├── .gitignore
├── package.json
├── tsconfig.json
├── next.config.ts
├── postcss.config.mjs
└── README.md
```

*Note: The structure above represents the documented project organization.*

---

## 🚀 Getting Started

Follow these instructions to run TodayWeather locally.

### Prerequisites

Make sure you have installed:

- Node.js (v18 or later recommended)
- npm
- Git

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
http://localhost:3000
```

---

## 🔑 Environment Variables

TodayWeather uses public Open-Meteo API endpoints for its basic weather functionality.

No API key is required for basic usage.

The following services are used:

| Service | API Endpoint |
|---|---|
| Geocoding API | https://geocoding-api.open-meteo.com |
| Weather Forecast API | https://api.open-meteo.com |
| Air Quality API | https://air-quality-api.open-meteo.com |
| OpenStreetMap | https://www.openstreetmap.org |

---

## 📡 API Integration

### 1. Geocoding API

Used for searching cities worldwide and retrieving geographic coordinates.

```text
https://geocoding-api.open-meteo.com/v1/search
```

### 2. Weather Forecast API

Used for retrieving current weather, hourly forecasts, and daily forecasts.

```text
https://api.open-meteo.com/v1/forecast
```

### 3. Air Quality API

Used for retrieving air quality information and pollution indicators.

```text
https://air-quality-api.open-meteo.com/v1/air-quality
```

---

## 🧪 Production Checks

Run the following commands before deployment:

### Lint

```bash
npm run lint
```

### Production Build

```bash
npm run build
```

### Start Production Server

```bash
npm run start
```

---

## 🌍 Deployment

The application is deployed using **Vercel**.

**Live Demo:** https://today-weather-frontend-394k.vercel.app/

To deploy your own version:

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Configure the project settings.
4. Deploy the application.

---

## 📱 Responsive Design

TodayWeather is designed to work smoothly across different screen sizes:

- Mobile devices
- Tablets
- Laptops
- Desktop screens

The interface adapts to different screen widths while maintaining usability and visual consistency.

---

## 🔒 Error Handling

The application includes graceful handling for:

- API request failures.
- City search errors.
- Weather data loading states.
- Air quality data unavailability.
- Geolocation permission errors.
- External service interruptions.

The application displays appropriate loading, error, or unavailable states instead of showing fabricated weather information.

---

## 📚 Documentation

Additional project documentation:

- [API Documentation](docs/API_DOCUMENTATION.md)
- [Project Structure](docs/PROJECT_STRUCTURE.md)
- [Setup Guide](docs/SETUP_GUIDE.md)

---

## 🙌 Acknowledgements

Special thanks to the following services and technologies:

- [Open-Meteo](https://open-meteo.com/) – Free weather and environmental data APIs.
- [OpenStreetMap](https://www.openstreetmap.org/) – Open-source mapping data.
- [Next.js](https://nextjs.org/) – React framework.
- [Tailwind CSS](https://tailwindcss.com/) – CSS framework.
- [Lucide](https://lucide.dev/) – Icon library.
- [Framer Motion](https://motion.dev/) – Animation library.

---

## 👨‍💻 Developer

**Md. Khalekuzzaman**

Frontend Developer | React & Next.js Developer

- **GitHub:** [@khalekuzzamandev](https://github.com/khalekuzzamandev)
- **LinkedIn:** [khalekuzzamandev](https://www.linkedin.com/in/khalekuzzamandev/)
- **Portfolio:** [khalekuzzaman.vercel.app](https://khalekuzzaman.vercel.app/)

---

⭐ If you find this project useful, consider giving it a star on GitHub!

**Built with ❤️ by Md. Khalekuzzaman**
