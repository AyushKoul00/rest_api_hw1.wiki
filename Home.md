# String Manipulation REST API Documentation
Welcome to the String Manipulation REST API, a simple yet powerful tool designed to perform a variety of string operations. This API provides endpoints for basic string manipulations such as converting to uppercase or lowercase, reversing strings, checking palindromes, counting words, and more. This documentation will guide you through the available endpoints, their usage, and example requests and responses.

## Base URL
The base URL for all endpoints is:
```
http://localhost:8080
```
Ensure the API server is running and accessible at this address before making requests.

## Endpoints
### Welcome Message
* **Path**: `/`
* **Method**: `GET`
* **Description**: Displays a welcome message for the API.
* **Response Content-Type**: `text/plain`, `text/html` (based on `Accept` header)

### Convert to Uppercase
* **Path**: `/upper`
* **Method**: `GET`
* **Query Parameter**: `word` (string to convert)
* **Description**: Converts the provided string to uppercase.
* **Response Content-Type**: `text/plain`
