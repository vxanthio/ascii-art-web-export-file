# Half 2: ASCII Art Engine & Logic Instructions

Your objective is to port the core ASCII generation logic from the previous project into the new web framework, handling edge cases to pass the web audit tests perfectly.

## Files to Work On
- `internal/ascii/ascii.go` (The integration boundary)
- `internal/parser/` and `internal/renderer/` (Your original logic)
- `internal/ascii/ascii_test.go` (For your own testing)

## Detailed Tasks

### 1. Implement the API Boundary (`internal/ascii/ascii.go`)
- Open the `GenerateAscii(text string, banner string)` function.
- Remove the temporary mock implementation.
- Re-import and reconnect your existing `parser.ParseBanner` and `renderer.RenderText` functions so they accept the user's text and banner choices and return the final chunk of ASCII strings.

### 2. Handle Auditor Edge Cases
Based on `auditors_tests.md`, you must guarantee accurate outputs and layout spacing for:
- Correct newline mapping: A literal `\n` input or an HTML line break must be parsed as an empty standard line jump.
- Exact string inputs from the auditor, which must be executed error-free:
  - `123??` using the `standard` banner.
  - `$% "=` using the `shadow` banner.
  - `123 T/fs#R` using the `thinkertoy` banner.
  - `123 \n <Hello> (World)!` spacing logic handling `\n`.

### 3. Provide Errors to Frontend
Half 1's server routing relies on receiving the correct Go errors from your function:
- **Invalid Characters:** If a character is submitted that is outside the standard printable ASCII range, return a descriptive `error`. Half 1 will intercept this and generate a 400 Bad Request error.
- **File System Errors:** If a banner file (e.g., `standard.txt`) is corrupted, deleted, or missing, return an error. Half 1 will intercept it and trigger a 500 Internal Server Error.

### 4. Create Tests
- It is highly recommended to write `internal/ascii/ascii_test.go` with automated tests using the exact test strings from `auditors_tests.md` to guarantee they match the expected multi-line output perfectly.
