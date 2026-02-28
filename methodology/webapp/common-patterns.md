# Webapp Common Patterns Library

A reference of common webapp implementation patterns. Agents reference these patterns when implementing or reviewing stories. All patterns are described in stack-agnostic terms -- the specific libraries and frameworks are determined by the architecture document. (D-013)

---

## Authentication Flow

### Registration

1. Frontend collects user credentials (email, password) with client-side validation (format, strength)
2. Frontend sends POST request to registration endpoint
3. Backend validates input (format, uniqueness of email, password strength rules)
4. Backend hashes password with a strong algorithm (bcrypt, argon2, or scrypt with appropriate work factor)
5. Backend creates user record in database
6. Backend returns success response (optionally with auth token, or requires email verification first)
7. Frontend redirects to appropriate next step (dashboard if auto-login, or verification prompt)

**Error handling**: Duplicate email returns 409 with message; validation failures return 400 with field-level errors; server error returns 500 with generic message.

### Login

1. Frontend collects credentials with client-side validation
2. Frontend sends POST request to login endpoint
3. Backend validates credentials against stored hash
4. Backend generates auth token (JWT or session) per architecture's auth strategy
5. Backend returns token (in HttpOnly cookie or response body per architecture)
6. Frontend stores token and redirects to authenticated area

**Error handling**: Invalid credentials return 401 with generic "Invalid email or password" (never reveal which is wrong); rate limiting after N failed attempts; account lockout after M failed attempts (if specified in architecture).

### Token Refresh

1. When access token is near expiry, frontend sends refresh request
2. Backend validates refresh token (not expired, not revoked, matches user)
3. Backend issues new access token and optionally rotates refresh token
4. Frontend continues with new token seamlessly

**Error handling**: Invalid/expired refresh token returns 401; frontend redirects to login.

### Logout

1. Frontend sends POST request to logout endpoint
2. Backend invalidates refresh token (mark as revoked in database or remove from store)
3. Backend clears auth cookie (if cookie-based)
4. Frontend clears local auth state and redirects to public page

---

## CRUD Operations

### Standard CRUD API Pattern

For a resource (e.g., "posts"):

| Operation | Method | Path | Request | Success Response | Error Responses |
|-----------|--------|------|---------|-----------------|----------------|
| List | GET | /api/{resources} | Query params: pagination, filters, sort | 200 with array + pagination metadata | 400 for invalid params |
| Get | GET | /api/{resources}/:id | Path param: id | 200 with single resource | 404 if not found |
| Create | POST | /api/{resources} | Body: resource fields | 201 with created resource | 400 for validation; 409 for conflict |
| Update | PATCH | /api/{resources}/:id | Body: fields to update | 200 with updated resource | 400 for validation; 404 if not found |
| Delete | DELETE | /api/{resources}/:id | Path param: id | 204 no content | 404 if not found |

### Frontend CRUD Pattern

1. **List view**: Fetch resources on mount; display in table or card grid; handle loading/empty/error states; implement pagination; support filtering and sorting
2. **Detail view**: Fetch single resource by ID from URL param; handle loading/not-found/error states
3. **Create form**: Form with validation; submit calls create endpoint; redirect to list or detail on success; display errors on failure
4. **Edit form**: Pre-populate form from existing resource; submit calls update endpoint; optimistic or pessimistic update based on architecture
5. **Delete**: Confirmation dialog before delete; call delete endpoint; remove from list on success; handle error

---

## File Upload

### Direct Upload (Small Files)

1. Frontend validates file type and size client-side
2. Frontend sends file as multipart/form-data to upload endpoint
3. Backend validates file type, size, and content (do not trust client-side validation alone)
4. Backend stores file (local filesystem, cloud storage, or CDN)
5. Backend returns file metadata (ID, URL, size, type)

### Presigned URL Upload (Large Files)

1. Frontend requests presigned upload URL from backend (sending file metadata: name, type, size)
2. Backend validates metadata, generates presigned URL for cloud storage, returns URL
3. Frontend uploads file directly to cloud storage using presigned URL (with progress tracking)
4. Frontend notifies backend of completed upload (sending the file key/URL)
5. Backend verifies upload and creates file record

### Frontend UX Pattern

- Drag-and-drop zone with fallback file picker button
- File type and size validation before upload begins
- Progress indicator during upload
- Preview for image files
- Error handling: invalid type, exceeded size, upload failure, network error

---

## Real-Time Updates

### WebSocket Pattern

1. Frontend establishes WebSocket connection after authentication
2. Backend authenticates the WebSocket connection (verify token during handshake)
3. Client subscribes to channels/topics relevant to current view
4. Server pushes updates when relevant data changes
5. Frontend updates UI in response to received messages
6. Connection management: automatic reconnection with exponential backoff, heartbeat/ping-pong to detect stale connections

### Server-Sent Events (SSE) Pattern

1. Frontend opens SSE connection to event endpoint (include auth token in header or query param)
2. Backend holds connection open and sends events as data changes
3. Frontend processes events and updates UI
4. Browser handles automatic reconnection; backend tracks last-event-id for resumption

### When to Use Which

- **WebSocket**: Bidirectional communication needed (chat, collaborative editing); high-frequency updates; client needs to send data over the connection
- **SSE**: Server-to-client only (notifications, live feeds, dashboards); simpler implementation; automatic reconnection built into the browser API
- **Polling**: Fallback when WebSocket/SSE infrastructure is unavailable; acceptable latency of several seconds; simplest to implement

---

## Pagination

### Cursor-Based Pagination

- Use when: infinite scroll, real-time data where items are added frequently, large datasets
- API response includes: array of items, `nextCursor` (opaque string), `hasMore` (boolean)
- Frontend sends `cursor` parameter in subsequent requests
- Advantages: stable results as new items are added; efficient for large datasets
- Disadvantages: cannot jump to arbitrary page; total count may be expensive to compute

### Offset-Based Pagination

- Use when: traditional page numbers needed, total count is needed, dataset is relatively stable
- API response includes: array of items, `total` (number), `page` (number), `pageSize` (number)
- Frontend sends `page` and `pageSize` parameters
- Advantages: supports "jump to page N"; easy to display total results and page numbers
- Disadvantages: results can shift if items are added/removed between page fetches; slow for large offsets

---

## Search

### Search API Pattern

1. Frontend sends search query to search endpoint with debouncing (300-500ms after last keystroke)
2. Backend processes search query (full-text search, LIKE query, or search service)
3. Backend returns results with relevance ranking and pagination
4. Frontend displays results with search term highlighting

### Frontend UX Pattern

- Debounce input to avoid sending a request on every keystroke
- Show loading indicator during search
- Display results count
- Highlight matching terms in results
- Handle empty results with a meaningful message ("No results for 'xyz'. Try different keywords.")
- Preserve search query in URL for shareability and browser history

---

## Form Validation

### Client-Side Validation Pattern

1. Define validation schema matching the API's validation rules
2. Validate fields on blur (when user leaves a field) for immediate feedback
3. Validate all fields on form submission
4. Display field-level error messages adjacent to the invalid field
5. Disable submit button while form has validation errors or is submitting
6. Clear field errors when the user corrects the input

### Server-Side Validation Pattern

1. Validate all input at the API boundary before processing
2. Validate type, format, length, range, and business rules
3. Return structured error response: `{ error: { code: "VALIDATION_ERROR", message: "Validation failed", fields: { email: ["Email is already taken"], password: ["Must be at least 8 characters"] } } }`
4. Log validation failures for monitoring (detect potential abuse patterns)

### Common Validation Rules

- **Email**: Format validation (RFC 5322 simplified), uniqueness check (server-side only)
- **Password**: Minimum length (8+), complexity rules if specified, breach database check (server-side, optional)
- **URL**: Format validation, optional reachability check (server-side)
- **Phone**: Format validation appropriate to target locale
- **Required fields**: Non-empty after trimming whitespace
- **Numeric ranges**: Minimum, maximum, integer vs decimal
- **String lengths**: Minimum, maximum, with clear user-facing error messages

---

## AI / LLM Integration Pattern

For apps that require AI features (chat, generation, summarization, classification).

### Backend Pattern (API route that calls LLM)

```
1. Create a service layer (`services/llm.py` or `services/llm.ts`) that wraps the LLM provider SDK
2. The service accepts: prompt, optional system message, optional model override
3. The service returns: response text, token usage
4. The service handles: API key from environment, timeout, basic error handling
5. Never call the LLM SDK directly from a route handler — always go through the service layer
6. Expose as POST endpoint: `POST /api/ai/generate` with `{ prompt, context? }` body

Backend steps:
- Install SDK: `pip install google-generativeai` or `npm install @google/generative-ai`
- Set `GEMINI_API_KEY` environment variable (from Google AI Studio)
- Initialize client with API key in service layer
- Call `model.generate_content(prompt)` (Python) or `model.generateContent(prompt)` (JS)
- Return `.text` from response
```

### Frontend Pattern (streaming responses)

```
1. Call `POST /api/ai/generate` from the frontend
2. For non-streaming: await response, display result
3. For streaming (better UX): use Server-Sent Events or ReadableStream
   - Backend: stream chunks as they arrive from the LLM
   - Frontend: read stream and append chunks to displayed text in real time
4. Always show a loading state while waiting for first token
5. Always provide a way to stop/cancel generation
```

### Provider abstraction (swap without rewriting features)

```
# Keep provider-specific code in one place
# Example: service accepts provider param, defaults to Gemini
def generate(prompt: str, provider: str = "gemini") -> str:
    if provider == "gemini":
        return gemini_client.generate(prompt)
    elif provider == "anthropic":
        return anthropic_client.generate(prompt)
    # Add providers here, not in feature code
```

### Environment variables required
- `GEMINI_API_KEY` — from Google AI Studio (aistudio.google.com)
- `ANTHROPIC_API_KEY` — optional fallback
- `OPENAI_API_KEY` — optional fallback
- `LLM_PROVIDER` — default `"gemini"`, override to switch providers
