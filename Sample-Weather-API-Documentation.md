# Sample Weather API Documentation

This documentation provides details on the available endpoints, authentication methods, sample requests/responses, and error codes for the **Sample Weather API**.

---

# Table of Contents

1. [Authentication](#authentication)
   - [Other Authentication Methods](#other-authentication-methods)
2. [Making Your First API Call](#making-your-first-api-call)
3. [Endpoints](#endpoints)
   - [1. Get Current Weather](#1-get-current-weather)
   - [2. Get 5-Day Forecast](#2-get-5-day-forecast)
   - [3. Get Historical Weather](#3-get-historical-weather)
4. [Common Errors & Troubleshooting](#common-errors-&-troubleshooting)
5. [Tips for Writing Professional API Documentation](#tips-for-writing-professional-api-documentation)
6. [Conclusion](#conclusion)

---

# Authentication

All API requests require an **API Key**.
Include your API key as a query parameter:

`?apikey=YOUR_API_KEY`

Example Request:
https://api.sampleweather.com/current?city=London&apikey=12345

## Other Authentication Methods

While this API uses a simple API key for authentication, many APIs use different methods. Be aware of other common standards such as:

* __OAuth 2.0:__ A more secure, token-based authentication system often used for APIs that require user authorization.

* __Bearer Tokens:__ A simple type of access token used to authenticate API requests by including the token in the request header.

Always check the documentation of any new API to confirm its required authentication method.

---

# Making Your First API Call

You can use a command line tool like `cURL` or an API client like Postman to make your first call. The `cURL` command below demonstrates how to request the current weather for  London, using the `get-current-weather` endpoint.

Replace `Your-API-Key` with your actual key.

curl 'https://api.sampleweather.com/current?city=London&units=metric&apikey=12345'

A successful response will return a JSON object with the current weather data. See below:

``` json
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

```
---

# Endpoints

## 1. Get Current Weather

**Endpoint:** 
GET /current

**Description:**  
Returns the current weather conditions for a specified city.

**Parameters:**

| Parameter | Type   | Required | Description                 |
|-----------|--------|----------|-----------------------------|
| city      | string | Yes      | Name of the city            |
| units     | string | No       | `metric` or `imperial`      |
| apikey    | string | Yes      | Your API key                |

**Example Request:**
GET https://api.sampleweather.com/current?city=London&units=metric&apikey=12345

**Sample Response:**
```json
{
  "city": "London",
  "temperature": 18,
  "units": "metric",
  "description": "Partly cloudy",
  "humidity": 65
}

```
## 2. Get 5-Day Forecast

**Endpoint**
GET /forecast

**Description:**  
Fetches the 5-day weather forecast for a given city.

**Parameters:**
| Parameter | Type   | Required | Description                 |
|-----------|--------|----------|-----------------------------|
| city      | string | Yes      | Name of the city            |
| units     | string | No       | `metric` or `imperial`      |
| apikey    | string | Yes      | Your API key                |

**Example Request:**
GET https://api.sampleweather.com/forecast?city=London&units=metric&apikey=12345

**Sample Response:**
```json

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

```

## 3. Get Historical Weather

**Endpoint**
GET /historical

**Description**
Returns past weather data for a specific date and city.

**Parameters:**
| Parameter | Type   | Required | Description                 |
|-----------|--------|----------|-----------------------------|
| city      | string | Yes      | Name of the city            |
| date      | string | Yes      | Date in YYYY-MM-DD format   |
| units     | string | No       | `metric` or `imperial`      |
| apikey    | string | Yes      | Your API key                |

**Example Request:**
GET https://api.sampleweather.com/historical?city=London&date=2023-08-15&apikey=12345

**Sample Response:**
``` json
{
 "city": "London",
 "date": "2025-08-11",
 "temperature": 22,
 "units": "metric",
 "description": "Sunny",
 "humidity": 55
}

```
# Common Errors & Troubleshooting

This section lists common issues you might encounter while using the API.

* __Invalid API Key:__ If you receive an "Authentication Failed" error, ensure your `api-key` is correct and included as a query parameter in your request.

* __Missing Parameters:__ The API will return an error if a required parameter is missing. For example, the `location` parameter is required for all three weather endpoints.

* __Incorrect HTTP Method:__ These endpoints only support `GET` requests. Using an incorrect HTTP method (e.g., `POST` or `PUT`) will result in an error.

* __Error Codes:__ This section provides a quick-reference guide to the common HTTP status codes you may encounter when using the API.

| Status Code | Meaning                                   |
|------------|-------------------------------------------|
| 200        | Success                                   |
| 400        | Bad request (missing or invalid params)  |
| 401        | Unauthorized (invalid API key)           |
| 404        | City not found                            |
| 500        | Internal server error                     |

---
# Tips for Writing Professional API Documentation

- Use clear __headings__ and __subheadings__ for each endpoint.
- Include __tables__ for parameters and error codes.
- Use __code blocks__ for sample requests and responses.
- Keep descriptions __concise__ and __beginner-friendly__.
- Ensure __consistency__ across all endpoints.

---

# Conclusion
This guide demonstrates how to create well-structured API documentation for a __Sample Weather API__. Properly documented APIs:

- Improve developer adoption
- Reduce support queries
- Showcase your technical writing, SaaS knowledge, and API expertise

---

**Author:** Suhas Kadhane  
**Last Updated:** August 2025