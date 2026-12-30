# Know Weather

A browser-based weather application with a JavaScript interface for retrieving and displaying weather information.

## Features

- Search for a location on the landing page
- Display weather conditions in a separate results view
- Responsive presentation with HTML and CSS

## Technologies

HTML, CSS, JavaScript, and a weather-data API.

## Run locally

Clone the repository and serve the files with a local static development server:

```bash
git clone https://github.com/vishnucodespace/securin_weather.git
cd securin_weather
python -m http.server 8000
```

Before opening `http://localhost:8000`, copy `config.example.js` to `config.js` and insert your own OpenWeatherMap key for local development. `config.js` is ignored by Git. For a production deployment, keep private API credentials on a server instead of exposing them in browser code.

## Structure

- `index.html`, `script.js`, `style.css`: Landing and search interface
- `weather.html`, `weather.js`, `weather.css`: Weather results interface

This project demonstrates API integration and front-end development.
