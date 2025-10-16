# How to Document a Sample Weather API - Beginner-Friendly Guide

When starting a new project, integrating a powerful API can sometimes feel overwhelming, especially if the documentation is unclear or hard to follow. As someone learning the ropes of technical writing, I have realized how much a clear, organized guide can help developers save time and avoid confusion.

In this beginner-friendly, step-by-step guide, I'll walk you through how I documented a Sample Weather API. My goal is to share a structured approach that makes APIs easier to understand, while also practicing and improving my own technical writing and API documentation skills.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b533ec3a-e61f-48f1-b3d2-4d51218d24b4" alt="Description" width="650">
</p>


***

# Table of Contents

1. [Introduction](#introduction)
2. [Authentication](#authentication)
    - [Other Authentication Methods](#other-authentication-methods)
3. [Making Your First API Call](#making-your-first-api-call)
4. [Endpoints](#endpoints)
    - [1. Get Current Weather](#1-get-current-weather)
    - [2. Get 5-Day Forecast](#2-get-5-day-forecast)
    - [3. Get Historical Weather](#3-get-historical-weather)
5. [Common Errors & Troubleshooting](#common-errors--troubleshooting)
6. [Tips for Writing Professional API Documentation](#tips-for-writing-professional-api-documentation)
7. [Conclusion](#conclusion)

***

<a name="introduction"></a>
## 1. Introduction

Are you a developer, product manager, or aspiring technical writer looking to understand how to document APIs clearly and professionally? In this article, I break down a Sample Weather API step by step, showing best practices in API documentation, technical writing, and SaaS knowledge sharing. Whether you're creating docs for your team or building a portfolio to showcase your skills, this guide will help you craft user-friendly, recruiter-ready documentation.

Clear and structured API documentation is essential for developers to understand and integrate with any software service. In this article, I demonstrate how to document a Sample Weather API, showcasing technical writing best practices, including headings, tables, code blocks, and clear explanations. This guide is beginner-friendly and illustrates how SaaS documentation can improve adoption and reduce support overhead.

***

<a name="authentication"></a>
## 2. Authentication

All API requests require an API key to ensure secure access. Include the API key as a query parameter:

`?apikey=YOUR_API_KEY`

__Example Request:__

`https://api.sampleweather.com/current?city=London&units=metric&apikey=12345`

<a name="other authentication methods"></a>
## Other Authentication Methods:

While this API uses a simple key, other APIs often use different standards. Examples include:

* __OAuth 2.0:__ Secure token-based authentication, common in apps that require user logins.
* __Bearer Tokens:__ Tokens included in request headers to validate the caller.

Always check the API's documentation to confirm which method is supported.

***

<a name="making-your-first-api-call"></a>
## 3. Making Your First API Call

You can use either:

* __cURL (command line):__ Great for quick testing.
* __Postman:__ Beginner-friendly tool for experimenting with APIs.

Here's an example of using cURL to request the weather in London:

`curl 'https://api.sampleweather.com/current?city=London&units=metric&apikey=12345'`

Sample Response JSON:

```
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

***

<a name="endpoints"></a>
## 4. Endpoints

The Sample Weather API provides three key endpoints: Current Weather, 5-Day Forecast, and Historical Weather.


<a name="1-get-current-weather"></a>
### 4.1. Get Current Weather

__Endpoint:__ `GET /current`
__Description:__ Returns the current weather conditions for a given city.

__Parameters:__

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| city | string | Yes | Name of the city |
| units | string | No | 'metric' or 'imperial' |
| apikey | string | Yes | Your API Key |

__Example Request:__

`GET https://api.sampleweather.com/current?city=London&units=metric&apikey=12345`

__Sample Response:__

```
{
  "city": "London",
  "temperature": 18,
  "units": "metric",
  "description": "Partly cloudy",
  "humidity": 65
}
```

<a name="2-get-5-day-forecast"></a>
### 4.2. Get 5-Day Forecast

__Endpoint:__ `GET /forecast`
__Description:__ Fetches the 5-day weather forecast for a given city.
__Parameters:__

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| city | string | Yes | Name of the city |
| units | string | No | 'metric' or 'imperial' |
| apikey | string | Yes | Your API Key |

__Example Request:__

`GET https://api.sampleweather.com/forecast?city=London&units=metric&apikey=12345`

__Sample Response:__

```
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

<a name="3-get-historical-weather"></a>
### 4.3. Get Historical Weather

__Endpoint:__ `GET /historical`
__Description:__ Returns past weather data for a specific date and city.
__Parameters:__

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| city | string | Yes | Name of the city |
| date | string | Yes | Date in YYYY-DD-MM format |
| units | string | No | 'metric' or 'imperial' |
| apikey | string | Yes | Your API Key |

__Example Request:__

`GET https://api.sampleweather.com/historical?city=London&date=2023-08-15&apikey=12345`

__Sample Response:__

```
{
  "city": "London",
  "date": "2023-08-15",
  "temperature": 22,
  "units": "metric",
  "description": "Sunny",
  "humidity": 55
}
```

***

<a name="common-errors--troubleshooting"></a>
# 5. Common Errors & Troubleshooting

Even simple APIs can return errors. Here's what to watch for:
* __Invalid API Key__ → Check if your api-key is correct.
* __Missing Parameters__ → Ensure parameters like city or date are included.
* __Incorrect HTTP Method__ → Only GET requests are supported; using POST or PUT will result in an error.

Error Codes Table:

| Status Code | Meaning |
|-----------|------|
| 200 | Success |
| 400 | Bad request (missing or invalid parameters) |
| 401 | Unauthorized (invalid API key) |
| 404 | City not found |
| 500 | Internal server error |

***

<a name="tips-for-writing-professional-api-documentation"></a>
# 6. Tips for Writing Professional API Documentation

* Use clear headings and subheadings for each endpoint.
* Include tables for parameters and error codes.
* Use code blocks for sample requests and responses.
* Keep descriptions concise and beginner-friendly.
* Ensure consistency across all endpoints.

***

<a name="conclusion"></a>
# 7. Conclusion
This guide demonstrates how to create well-structured API documentation for a Sample Weather API. Properly documented APIs:

* Improve developer adoption
* Reduce support queries
* Showcase your technical writing, SaaS knowledge, and API expertise