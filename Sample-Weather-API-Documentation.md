# Sample Weather API Documentation

This documentation provides details on the available endpoints, authentication methods, sample requests/responses, and error codes for the **Sample Weather API**.

---

## Table of Contents

1. [Authentication](#authentication)
2. [Endpoints](#endpoints)
   - [1. Get Current Weather](#1-get-current-weather)
   - [2. Get 5-Day Forecast](#2-get-5-day-forecast)
   - [3. Get Historical Weather](#3-get-historical-weather)
3. [Error Codes](#error-codes)

---

## Authentication

All API requests require an **API Key**.
Include your API key as a query parameter:

?apikey=YOUR_API_KEY

Example request:
https://api.sampleweather.com/current?city=London&apikey=12345

---

## Endpoints

### 1. Get Current Weather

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
### 2. Get 5-Day Forecast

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

**Example Request**

GET https://api.sampleweather.com/forecast?city=London&units=metric&apikey=12345

**Sample Response**
