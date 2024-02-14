# API Endpoints
## Welcome Message
* **Path**: `/`
* **Method**: `GET`
* **Description**: Displays a welcome message for the API.
* **Response Content-Type**: `text/plain`, `text/html` (based on `Accept` header)

## Convert to Uppercase
* **Path**: `/upper`
* **Method**: `GET`
* **Query Parameter**: `word` (string to convert)
* **Description**: Converts the provided string to uppercase.
* **Response Content-Type**: `text/plain`
