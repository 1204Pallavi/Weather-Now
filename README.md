import React, { useState } from "react";

export default function WeatherNow() {
  const [city, setCity] = useState("");
  const [weather, setWeather] = useState(null);
  const [error, setError] = useState("");

  const getWeather = async () => {
    try {
      setError("");
      setWeather(null);

      // Geocoding: Get latitude and longitude
      const geoRes = await fetch(`https://geocoding-api.open-meteo.com/v1/search?name=${city}`);
      const geoData = await geoRes.json();

      if (!geoData.results || geoData.results.length === 0) {
        setError("City not found!");
        return;
      }

      const { latitude, longitude, name, country } = geoData.results[0];

      // Fetch current weather
      const weatherRes = await fetch(
        `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current_weather=true`
      );
      const weatherData = await weatherRes.json();

      setWeather({
        name,
        country,
        temperature: weatherData.current_weather.temperature,
        windspeed: weatherData.current_weather.windspeed,
        weathercode: weatherData.current_weather.weathercode
      });
    } catch (err) {
      setError("Error fetching weather data.");
    }
  };

  return (
    <div className="flex flex-col items-center justify-center h-screen bg-blue-50">
      <h1 className="text-3xl font-bold mb-4">🌤️ Weather Now</h1>
      <input
        type="text"
        className="border p-2 rounded mb-4 w-64"
        placeholder="Enter city name"
        value={city}
        onChange={(e) => setCity(e.target.value)}
      />
      <button
        className="bg-blue-500 text-white px-4 py-2 rounded"
        onClick={getWeather}
      >
        Get Weather
      </button>

      {error && <p className="text-red-500 mt-4">{error}</p>}

      {weather && (
        <div className="mt-6 p-4 bg-white shadow-lg rounded text-center">
          <h2 className="text-xl font-semibold">
            {weather.name}, {weather.country}
          </h2>
          <p className="text-lg">Temperature: {weather.temperature}°C</p>
          <p className="text-lg">Wind Speed: {weather.windspeed} km/h</p>
        </div>
      )}
    </div>
  );
}
# Weather-Now
Search Weather by City, show temperature , wind, etc.
