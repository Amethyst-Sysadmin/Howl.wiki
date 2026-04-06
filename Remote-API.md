> [!IMPORTANT]
> This page is work in progress documentation for a future release, and only applies to Howl v0.9 onwards.

# Remote API

Howl provides a simple remote API that can be used to trigger certain functions of the app. This includes changing controls on the main control panel (such as raising the power level on a channel, or toggling mute) and controlling some functions of the player (such as loading a file, or starting and stopping playback).

The API is useful to advanced users and developers who would like to automate certain functions, for example controlling Howl with their own scripts, or with smart home devices like physical buttons. The "Howl Sync" add-on for Kodi uses this API to communicate with Howl.

## Enabling the API

Howl's remote API is disabled by default. Enabling the "Allow remote access" option in Howl's "Settings" tab will allow devices to connect to the API.

## API design

Howl uses a "REST style" API where various endpoints can be accessed via HTTP requests to trigger functions. JSON formatting is generally used to provide parameters and to return information. The API uses a simplified design that does not fully adhere to REST principles (e.g. all requests use HTTP POST).

## Security

Access to Howl's API is controlled by the "Remote access key" displayed in Howl's "Settings" tab. This must be submitted as an HTTP bearer token alongside any request to the API.

It's expected that the API will be used for communication between devices on a secure home network. Use on unsecured public networks or over the internet is not recommended, since the access key is sent in plain text, and could easily be obtained by an attacker.

## Accessing the API

Howl's API is accessed through the local network IP address of the device running Howl (typically your Android phone). The API always uses HTTP port 4695. For example to make a request to the /status endpoint, you would send an HTTP POST request to `http://[YOUR_DEVICE_IP]:4695/status`

An authorization header with your remote access key should be sent alongside the request, e.g. `Authorization: Bearer YOUR_ACCESS_KEY`

## API responses

Howl responds to all successful API requests with an HTTP 200 OK status code. The response body contains a JSON object representing the current state of the application. This allows you to immediately verify the result of your command (e.g. seeing the new power level after a set_power request).

The JSON response contains a root object with two nested objects: `options` (representing the main control panel state) and `player` (representing the player state).

**Example success response body:**

```json
{
  "options": {
    "power_a": 30,
    "power_b": 36,
    "power_a_limit": 70,
    "power_b_limit": 70,
    "mute": false,
    "auto_increase_power": false,
    "swap_channels": false
  },
  "player": {
    "playing": true,
    "position": 30.5,
    "title": "nice_pattern.hwl",
    "duration": 120.0
  }
}
```

**Response fields:**

*   `options`
    *   `power_a` (Int): Current power level for Channel A (0-200).
    *   `power_b` (Int): Current power level for Channel B (0-200).
    *   `power_a_limit` (Int): The configured power limit for Channel A.
    *   `power_b_limit` (Int): The configured power limit for Channel B.
    *   `mute` (Boolean): True when global mute is active.
    *   `auto_increase_power` (Boolean): True when power auto increase is active.
    *   `swap_channels` (Boolean): True when swap channels is active.
*   `player`
    *   `playing` (Boolean): True when any content is actively playing.
    *   `position` (Double): The current playback position in seconds.
    *   `title` (String): The title or filename of the playback source.
    *   `duration` (Double): Total duration of the current playback source in seconds.

### Error responses

If a request fails, Howl responds with an appropriate 4xx or 5xx HTTP status code.

*   **401 Unauthorized:** Returned if the `Authorization` header is missing or the access key is incorrect.
*   **400 Bad Request:** Returned if the request parameters are invalid (e.g. missing required fields, invalid file format).
*   **500 Internal Server Error:** Returned if an unexpected error occurs on the server while processing the request.

Error responses are typically returned in JSON format. The response body contains a root object with a nested `error` object, which includes a `message` string describing the specific error.

**Example error response body:**

```json
{
  "error": {
    "message": "Invalid funscript file"
  }
}
```

**Response fields:**

*   `error`
    *   `message` (String): A description of the error that occurred.


# Available API endpoints