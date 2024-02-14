This page contains the list of endpoints in this String Manipulation REST API and their description.

# Welcome Message
* **Path**: `/`
* **Method**: `GET`
* **Description**: Displays a welcome message for the API.
* **Response Content-Type**: `text/plain`, `text/html` (based on `Accept` header)

# Convert to Uppercase
* **Path**: `/upper`
* **Method**: `GET`
* **Query Parameter**: `word` (string to convert)
* **Description**: Converts the provided string to uppercase.
* **Response Content-Type**: `text/plain`

# Convert to Lowercase
* **Path**: `/lower`
* **Method**: `GET`
* **Query Parameter**: `word` (string to convert)
* **Description**: Converts the provided string to lowercase.
* **Response Content-Type**: `text/plain`

# Check Palindrome
* **Path**: `/isPalindrome`
* **Method**: `GET`
* **Query Parameter**: `word` (string to check)
* **Description**: Checks if the provided string is a palindrome.
* **Response Content-Type**: `text/plain`

# Word Count
* **Path**: `/wordCount`
* **Method**: `GET`
* **Query Parameter**: `phrase` (string to analyze)
* **Description**: Counts the number of words in the provided string.
* **Response Content-Type**: `application/json`

# Reverse String
* **Path**: `/reverse`
* **Method**: `GET`
* **Query Parameter**: `string` (string to reverse)
* **Description**: Reverses the provided string.
* **Response Content-Type**: `text/plain`

# Character Count
* **Path**: `/charCount`
* **Method**: `GET`
* **Query Parameter**: `string` (string to analyze)
* **Description**: Counts the number of characters in the provided string.
* **Response Content-Type**: `application/json`

# Concatenate Strings
* **Path**: `/concatenate`
* **Method**: `GET`
* **Query Parameter**: `strings` (comma-separated list of strings to concatenate)
* **Description**: Concatenates the provided strings.
* **Response Content-Type**: `text/plain`