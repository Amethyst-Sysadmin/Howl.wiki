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

Howl responds to all successful API requests with (explain success response JSON)

(explain error responses)


# List of available API endpoints