# Changelog

## 1.1.0

- Waits 120 seconds for an answer instead of 60, as a screenshot can take up to 90. A timeout you set yourself stays as it is. If your platform stops your code sooner, set `WithTimeout` below its limit.
- Errors also carry the API's own code (`APICode`), what to do about it (`Fix`), and whether the same call may work later (`Retryable`).
- `APIError` has three more fields. `APIError{500, "x", "y"}` without field names no longer compiles, and two compared by value are compared by these too.

## 1.0.1

- See the [releases](https://github.com/miketromba/screenshotapi-go/releases).
