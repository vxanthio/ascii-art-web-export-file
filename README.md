# ASCII Art Web

A Go web app that turns plain text into ASCII-art banners from the browser.

The project is a web version of the classic `ascii-art` terminal exercise. It serves a responsive single-page interface, accepts text plus a banner choice, renders the ASCII result on the server, and returns it to the browser through a JSON API without a full page reload.

## Quick Audit Summary

- **Language:** Go
- **Dependencies:** Go standard library only
- **Frontend:** HTML, CSS, and browser-native JavaScript
- **Available banners:** `standard`, `shadow`, `thinkertoy`
- **Main page:** `GET /`
- **Main API:** `POST /api/ascii-art`
- **Legacy form route:** `POST /ascii-art`
- **Tests:** `go test ./...`

The latest UI uses a high-contrast futuristic console design with live input validation, character and line counts, status feedback, copy/save actions, and responsive desktop/mobile layouts.

## Authors

- nkountou
- kkourmou
- spetridou

## Run Locally

```bash
go run .
```

Then open:

```text
http://localhost:8080
```

To use another port:

```bash
PORT=8081 go run .
```

## How To Use

1. Open the web page.
2. Enter printable ASCII text.
3. Choose one banner: `standard`, `shadow`, or `thinkertoy`.
4. Click **Generate**.
5. Copy the result or save it as a `.txt` file.

Input supports printable ASCII characters and line breaks. The current text limit is `1000` bytes.

## API Example

```bash
curl -sS http://localhost:8080/api/ascii-art \
  -H "Content-Type: application/json" \
  -d '{"text":"HELLO","banner":"standard"}'
```

Successful response:

```json
{
  "result": "..."
}
```

Error response:

```json
{
  "error": "400 Bad Request: choose a supported banner"
}
```

## Routes

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Renders the main web interface. |
| `POST` | `/api/ascii-art` | Accepts JSON and returns generated ASCII art. |
| `POST` | `/ascii-art` | Backward-compatible form route. |
| `GET` | `/static/app.css` | Serves the stylesheet from an allowlist. |
| `GET` | `/static/app.js` | Serves the frontend script from an allowlist. |

Unknown routes return `404 Not Found`.

## Validation And Errors

The server validates requests before rendering:

| Case | Status |
| --- | --- |
| Valid text and banner | `200 OK` |
| Empty text | `400 Bad Request` |
| Unsupported character | `400 Bad Request` |
| Invalid banner | `400 Bad Request` |
| JSON body too large | `413 Payload Too Large` |
| Wrong JSON content type | `415 Unsupported Media Type` |
| Wrong HTTP method | `405 Method Not Allowed` |
| Missing route or asset | `404 Not Found` |
| Server-side render/generation failure | `500 Internal Server Error` |

## Security And Reliability

- Uses only Go standard-library HTTP handlers.
- Limits request body size to reduce abuse.
- Allows only known banner names before loading banner files.
- Rejects unknown JSON fields.
- Requires `Content-Type: application/json` for the API.
- Serves static files from a strict allowlist.
- Adds browser security headers: CSP, `nosniff`, frame blocking, referrer policy, and permissions policy.
- Configures HTTP server read, write, idle, and header timeouts.
- Caches parsed banner fonts after first load.

## Project Structure

```text
.
|-- main.go
|-- templates/index.html
|-- static/app.css
|-- static/app.js
|-- ascii-style/
|   |-- standard.txt
|   |-- shadow.txt
|   `-- thinkertoy.txt
`-- internal/
    |-- args/
    |-- ascii/
    |-- handlers/
    |-- parser/
    `-- renderer/
```

## Tests

Run the full Go test suite:

```bash
go test ./...
```

Run the small API smoke script:

```bash
bash api_test.sh
```

Auditor sample inputs and expected outputs are kept in [auditors_tests.md](auditors_tests.md).

## Auditor Checklist

- The app runs with `go run .`.
- The main page loads at `http://localhost:8080`.
- The browser can generate ASCII art without crashing.
- All three banners work: `standard`, `shadow`, `thinkertoy`.
- Invalid input returns clear errors instead of panics.
- Unknown routes return `404`.
- The API route works with JSON.
- The code uses standard Go packages only.
- Tests exist for parsing, rendering, handlers, args, and ASCII generation.
