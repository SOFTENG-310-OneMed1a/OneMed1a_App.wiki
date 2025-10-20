# Onemedia API Documentation

The Onemedia API powers discovery, search, user profiles, user-media interactions (status/rating/reviews), OpenAI-based recommendations, and admin/debug data imports. It’s lightweight and modular so you can fetch catalogue data, run searches and suggestions, persist user interactions, and populate demo content for development.

## Base Paths

* **Catalogue & Search**: `/media`
* **User & Auth**: `/api/v1`
* **User Media Status**: `/api/v1/usermedia`
* **Recommendations (OpenAI)**: `/openai`
* **External Import & Debug**: `/api/v1/externalMediaData`

---

## Endpoints Overview

### 1) List & Fetch Media (Catalogue)

#### List All / Filtered Media: `GET /media`

Returns media items optionally filtered by text query and facets.

**Query Parameters**

* `q` — free text (title/fields)
* `type` — media type (e.g., `movie`, `tv`, `book`, `music`)
* `year` — release/publish year (integer)
* `genre` — genre string
* `page`, `size`, `sort` — accepted by the controller but currently **not** used server-side (placeholder for now)

**Response**: Array of `MediaData` objects.

#### Get Media by ID: `GET /media/{id}`

Fetch a single media item by UUID.

**Response**

* `200 OK` – `MediaData`
* `404 Not Found` – if the item doesn’t exist

---

### 2) Search & Suggestions

#### Search: `GET /media/search`

Performs a full-text search with structured filters and pagination.

**Query Parameters (via `SearchRequest` + `Pageable`)**

* Common fields: `q`, `type`, `genre`, `year` (based on your `SearchRequest` DTO)
* Pagination/sort: `page`, `size`, `sort` (Spring `Pageable`)

**Response**: `Page<SearchResultItem>` — includes page metadata and a list of result items.

#### Title Suggestions (autocomplete): `GET /media/suggest?q={text}&limit={n}`

Quick suggestions for media titles by prefix.

**Query Parameters**

* `q` — required text prefix
* `limit` — max suggestions (default `5`)

**Response**: Array of `SuggestResultItem`.

---

### 3) User Accounts & Auth

> Base: `/api/v1`

#### Create User: `POST /api/v1/createuser`

Creates a new user.

**Body**: `CreateUserDTO`
**Response**: `201 Created` with `UserDTO`.

#### Check Credentials (login): `POST /api/v1/accountcheck`

Validates credentials and, on success, sets an HttpOnly JWT cookie.

**Body**: `LoginRequestDTO`
**Response**: `200 OK` with `UserDTO` (and JWT cookie set if valid).

#### Logout: `POST /api/v1/logout`

Clears the JWT cookie.

**Response**: `200 OK`.

#### Get Current User Profile: `GET /api/v1/getprofile`

Returns the currently authenticated user’s profile (derived from request/JWT).

**Response**: `200 OK` with `UserDTO`.

#### Update Current User Profile: `PUT /api/v1/me`

Updates the current user’s profile.

**Body**: `UpdateProfileDTO`
**Response**: `200 OK` with updated `UserDTO`.

#### Deactivate Current User: `DELETE /api/v1/me`

Deactivates the current user account.

**Response**: `204 No Content`.

#### Admin: Get User by ID: `GET /api/v1/users/{id}`

Returns a user by UUID.

**Response**: `200 OK` with `UserDTO`.

#### Admin: Partial Update User by ID: `PATCH /api/v1/users/{id}`

Updates select fields on a user by UUID.

**Body**: (fields accepted by your service’s partial update)
**Response**: `200 OK` with updated `UserDTO`.

#### Admin: Deactivate User by ID: `DELETE /api/v1/users/{id}`

Deactivates a user account by UUID.

**Response**: `204 No Content`.

---

### 4) User–Media Status, Ratings & Reviews

> Base: `/api/v1/usermedia`
> Persists and retrieves a user’s “interaction” with media (status, rating, review text, etc.). Includes convenient stats.

#### List User’s Media Statuses: `GET /api/v1/usermedia/user/{userId}`

Returns all media statuses for a user, with optional filtering.

**Path**

* `userId` — UUID

**Query Parameters**

* `status` — filter by status (`UserMediaStatus.Status`)
* `type` — filter by media type (`MediaData.MediaType`)
* `page`, `size`, `sort` — accepted but currently unused

**Response**: Array of `UserMediaStatus`.

#### Create/Update (Upsert) a Status: `POST /api/v1/usermedia`

Creates or updates a user’s media status in one call.

**Body**: `UserMediaStatusDTO` (contains user, media, status, rating/review fields)
**Response**: `200 OK` or `201 Created` (controller returns `ResponseEntity<UserMediaStatus>`).

#### Get Specific Status (user + media): `GET /api/v1/usermedia/{userId}/{mediaId}`

Gets the status for a specific user–media pair.

**Path**

* `userId` — UUID
* `mediaId` — UUID

**Response**: `200 OK` with `UserMediaStatus` (or `404` if not found by service rules).

#### Delete a Status by ID: `DELETE /api/v1/usermedia/{statusId}`

Deletes a saved status/rating/review by its UUID.

**Response**: `200 OK` with the deleted `statusId`.

#### User Stats by Media Type: `GET /api/v1/usermedia/user/{userId}/stats`

Counts a user’s items grouped by media type.

**Response**: `200 OK` with `Map<String, Long>` like `{ "movie": 12, "tv": 3, ... }`.

---

### 5) Recommendations (OpenAI)

> Base: `/openai`

#### Get Recommendations: `POST /openai/recommendation`

Returns a list of recommended media items generated via OpenAI.

**Body**: `RecommendationRequest`
Fields (from service usage):

* `mediaType` — e.g., `movie`, `tv`, `book`, `music`
* `mediaName` — the seed title/name

**Response**: `200 OK` with `List<MediaData>`.

---

### 6) External Data Import & Debug

> Base: `/api/v1/externalMediaData`
> **Intended for manual verification** — these endpoints trigger external fetch & persist operations (side-effects) and return what was saved. Use in dev tools/admin only.

#### Import Movies: `GET /api/v1/externalMediaData/movies`

Fetches movies from an external source (e.g., TMDB) and persists them.

**Response**: `200 OK` with saved `List<MediaData>` or `502 Bad Gateway` on error.

#### Import TV: `GET /api/v1/externalMediaData/tv`

Fetches TV shows and persists.

**Response**: `200 OK` with saved `List<MediaData>` or `502 Bad Gateway`.

#### Import Books: `GET /api/v1/externalMediaData/books`

Fetches books (e.g., Google Books) and persists.

**Response**: `200 OK` with saved `List<MediaData>` or `502 Bad Gateway`.

#### Import Music: `GET /api/v1/externalMediaData/music`

Fetches music (e.g., Spotify) and persists.

**Response**: `200 OK` with saved `List<MediaData>` or `502 Bad Gateway`.

#### List Everything Stored: `GET /api/v1/externalMediaData`

Returns all media currently stored (from any source).

**Response**: `200 OK` with `List<MediaData>`.

---

## Object Models (high-level)

* **MediaData** — canonical media entity (id, title, type, year, genre).
* **SearchResultItem / SuggestResultItem** — lightweight views for search/suggest.
* **UserDTO / CreateUserDTO / LoginRequestDTO / UpdateProfileDTO** — user + auth payloads.
* **UserMediaStatus / UserMediaStatusDTO** — per-user, per-media interaction: status, rating, review, timestamps.
* **RecommendationRequest** — `{ mediaType, mediaName }`.