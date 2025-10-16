# How to Document a Sample Weather API -Beginner-Friendly Guide
When starting a new project, integrating a powerful API can sometimes feel overwhelming, especially if the documentation is unclear or hard to follow. As someone learning the ropes of technical writing, I have realized how much a clear, organized guide can help developers save time and avoid confusion.
In this beginner-friendly, step-by-step guide, I'll walk you through how I documented a Sample Weather API. My goal is to share a structured approach that makes APIs easier to understand, while also practicing and improving my own technical writing and API documentation skills.

# Table of Contents
[1. Introduction](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#6098)
[2. Authentication](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#7bc7)
 ∘ [2.1 Other Authentication Methods](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#0d8f)
[3. Making Your First API Call](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#a959)
[4. Endpoints](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#ba2b)
 ∘ [4.1. Get Current Weather](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#78a8)
 ∘ [4.2. Get 5-Day Forecast](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#aa6d)
 ∘ [4.3. Get Historical Weather](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#f04c)
[5. Common Errors & Troubleshooting](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#dbc5)
[6. Tips for Writing Professional API Documentation](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#4125)
[7. Conclusion](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation#aed7)

## 1. Introduction
Are you a developer, product manager, or aspiring technical writer looking to understand how to document APIs clearly and professionally? In this article, I break down a Sample Weather API step by step, showing best practices in API documentation, technical writing, and SaaS knowledge sharing. Whether you're creating docs for your team or building a portfolio to showcase your skills, this guide will help you craft user-friendly, recruiter-ready documentation.
Clear and structured API documentation is essential for developers to understand and integrate with any software service. In this article, I demonstrate how to document a Sample Weather API, showcasing technical writing best practices, including headings, tables, code blocks, and clear explanations. This guide is beginner-friendly and illustrates how SaaS documentation can improve adoption and reduce support overhead.
2. Authentication
All API requests require an API key to ensure secure access. Include the API key as a query parameter:
?apikey=YOUR_API_KEY
Example Request:
https://api.sampleweather.com/current?city=London&units=metric&apikey=12345
2.1. Other Authentication Methods:
While this API uses a simple key, other APIs often use different standards. Examples include:
OAuth 2.0: Secure token-based authentication, common in apps that require user logins.
Bearer Tokens: Tokens included in request headers to validate the caller.

Always check the API's documentation to confirm which method is supported.
3. Making Your First API Call
You can use either:
cURL (command line): Great for quick testing.
Postman: Beginner-friendly tool for experimenting with APIs.

Here's an example of using cURL to request the weather in London:
curl 'https://api.sampleweather.com/current?city=London&units=metric&apikey=12345'
Sample Response JSON:
{
  "location": {
    "name": "London",
    "country": "United Kingdom",
    "lat": 51.5074,
    "lon": -0.1278
  },
  "current": {
    "temp_c": 18,
    "temp_f": 64.4,
    "condition": {
      "text": "Partly cloudy",
      "icon": "partly-cloudy.png",
      "code": 1003
    },
    "wind_mph": 8.1,
    "wind_kph": 13.0,
    "pressure_mb": 1012,
    "humidity": 75,
    "feelslike_c": 17.5,
    "feelslike_f": 63.5,
    "uv_index": 5
  }
}
4. Endpoints
The Sample Weather API provides three key endpoints: Current Weather, 5-Day Forecast, and Historical Weather.
4.1. Get Current Weather
Endpoint: GET /current
Description: Returns the current weather conditions for a given city.
Parameters:

Example Request:
GET https://api.sampleweather.com/current?city=London&units=metric&apikey=12345
Sample Response:
{
  "city": "London",
  "temperature": 18,
  "units": "metric",
  "description": "Partly cloudy",
  "humidity": 65
}
4.2. Get 5-Day Forecast
Endpoint: GET /forecast
Description: Fetches the 5-day weather forecast for a given city.
Parameters:

Example Request:
GET https://api.sampleweather.com/forecast?city=London&units=metric&apikey=12345
Sample Response:
{
  "city": "London",
  "forecast": [
    { "day": "Monday", "temperature": 19, "description": "Sunny" },
    { "day": "Tuesday", "temperature": 21, "description": "Cloudy" },
    { "day": "Wednesday", "temperature": 17, "description": "Rain showers" },
    { "day": "Thursday", "temperature": 18, "description": "Sunny" },
    { "day": "Friday", "temperature": 20, "description": "Partly cloudy" }
  ],
  "units": "metric"
}
4.3. Get Historical Weather
Endpoint: GET /historical
Description: Returns past weather data for a specific date and city.
Parameters:

Example Request:
GET https://api.sampleweather.com/historical?city=London&date=2023-08-15&apikey=12345
Sample Response:
{
  "city": "London",
  "date": "2023-08-15",
  "temperature": 22,
  "units": "metric",
  "description": "Sunny",
  "humidity": 55
}
5. Common Errors & Troubleshooting
Even simple APIs can return errors. Here's what to watch for:
Invalid API Key → Check if your api-key is correct.
Missing Parameters → Ensure parameters like city or date are included.
Incorrect HTTP Method → Only GET requests are supported; using POST or PUT will result in an error.

Error Codes Table:

6. Tips for Writing Professional API Documentation
Use clear headings and subheadings for each endpoint.
Include tables for parameters and error codes.
Use code blocks for sample requests and responses.
Keep descriptions concise and beginner-friendly.
Ensure consistency across all endpoints.

7. Conclusion
This guide demonstrates how to create well-structured API documentation for a Sample Weather API. Properly documented APIs:
Improve developer adoption
Reduce support queries
Showcase your technical writing, SaaS knowledge, and API expertise

For the full documentation, visit my [GitHub Wiki](https://github.com/Suhas-Kadhane/Technical-Writing-Portfolio/wiki/Sample-Weather-API-Documentation).
If you found this guide helpful, follow me for more articles on technical writing, software and API documentation.