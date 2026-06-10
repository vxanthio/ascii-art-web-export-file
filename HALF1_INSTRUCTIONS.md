# Half 1: Frontend and HTTP Server Instructions

Your objective is to build the web interface, define HTTP routes, and accurately manage HTTP status codes. The foundational files have already been stubbed out for you.

## Files to Work On
- `internal/handlers/handlers.go`
- `templates/index.html`

## Detailed Tasks

### 1. Finalize HTML Templates (`templates/index.html`)
- The basic form to submit `text` and `banner` fields is built. Finalize the HTML layout to present an intuitive interface.
- You may add custom CSS (either inline or by setting up a static file server in `main.go`).

### 2. Implement HTTP Errors (`internal/handlers/handlers.go`)
You need to manage the HTTP status codes accurately to pass the project audit:
- **`200 OK`**: Ensure successful requests set the proper status.
- **`400 Bad Request`**: In `AsciiArtHandler`, validate that the inputs (`text` and `banner`) are present. If the HTTP request method is not POST, return a 400 status code. If `ascii.GenerateAscii` returns an error due to the user submitting invalid characters, return a 400 format.
- **`404 Not Found`**: In `HomeHandler`, check if the URL path exists (i.e., `r.URL.Path != "/"`). If someone visits `/random`, return a 404 Not Found response and page. 
- **`500 Internal Server Error`**: If `tmpl.Execute` fails, or if `ascii.GenerateAscii` encounters a server-side error (like failure to open a banner file), catch this and return a 500 status.

### 3. Integration Note
- `handlers.go` currently calls `ascii.GenerateAscii(text, banner)`. This is the integration boundary with Half 2. Until Half 2 completes their work, this function will return a "Mock Output" string so you can immediately test your HTML and route handling!
