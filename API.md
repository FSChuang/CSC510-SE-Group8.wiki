# MealSlot API Documentation

## Overview
This page documents all internal and third-party APIs used by MealSlot.

### Internal APIs
Next.js API routes are located in `app/api/`. Each route handles requests and responses
for a specific feature (recipes, places, party mode, etc.).

### Third-party APIs
- Google Maps API – used for venue suggestions
- YouTube Data API – used to fetch matching videos for recipes
- LLM stub – deterministic local stub for testing/demo purposes

---

## Authentication / API Keys
Populate the following environment variables in `.env.local`:

| Variable                  | Purpose                               |
|----------------------------|---------------------------------------|
| NEXT_PUBLIC_GOOGLE_MAPS_KEY        | Google Maps API                        |
| YOUTUBE_API_KEY            | YouTube Data API                        |

> Make sure keys are valid; otherwise, endpoints fall back to deterministic stubs.

---

## Endpoints

### /api/dishes

#### Overview
The `/api/dishes` endpoint allows clients to **list** and **create** dishes in the MealSlot database.  
Dish IDs are automatically generated if not provided (`${category}_${slugified_name}`), and all inputs are validated using Zod.

---

#### GET /api/dishes
- **Purpose:** Retrieve a list of dishes  
- **Query Parameters:**
  - `category` (optional, string) – Filter dishes by category (e.g., "main", "veggie", "soup")  
- **Response:**
  - Status 200: Array of dish objects
    - `id` (string)  
    - `name` (string)  
    - `category` (string)  
    - `tags` (CSV string)  
    - `allergens` (CSV string)  
    - `costBand` (1–3, integer)  
    - `timeBand` (1–3, integer)  
    - `isHealthy` (boolean)  
    - `ytQuery` (string | null)
  - Status 400: Validation errors  

**Example Request:**
GET /api/dishes?category=main

**Example Response:**
[
  {
    "id": "main_pasta_primavera",
    "name": "Pasta Primavera",
    "category": "main",
    "tags": "italian,vegetarian",
    "allergens": "gluten",
    "costBand": 2,
    "timeBand": 2,
    "isHealthy": true,
    "ytQuery": "pasta primavera recipe"
  }
]

---

#### POST /api/dishes
- **Purpose:** Create a new dish  
- **Request Body:** 
  - `id` (optional, string)  
  - `name` (string, required)  
  - `category` (string, required)  
  - `tags` (array[string], optional, default `[]`)  
  - `allergens` (array[string], optional, default `[]`)  
  - `costBand` (integer 1–3, required)  
  - `timeBand` (integer 1–3, required)  
  - `isHealthy` (boolean, optional, default false)  
  - `ytQuery` (string | null, optional)  
- **Response:**
  - Status 201: Created dish object (same fields as GET)  
  - Status 400: Validation errors  
  - Status 409: Dish already exists

**Example Request:**
POST /api/dishes
Content-Type: application/json

{
  "name": "Pasta Primavera",
  "category": "main",
  "tags": ["italian", "vegetarian"],
  "allergens": ["gluten"],
  "costBand": 2,
  "timeBand": 2,
  "isHealthy": true,
  "ytQuery": "pasta primavera recipe"
}

---

### /api/filters

#### Overview
The `/api/filters` endpoint provides all unique **tags** and **allergens** used across dishes in the MealSlot database.  
It is useful for dynamically populating filter options in the UI.

---

#### GET /api/filters
- **Purpose:** Retrieve a list of all unique tags and allergens  
- **Query Parameters:** None  
- **Response:**
  - Status 200: Object containing two arrays:
    - `tags` (array[string]) – all unique dish tags  
    - `allergens` (array[string]) – all unique dish allergens
  - Status 500: Error fetching data, returns empty arrays

**Example Request:**
GET /api/filters

**Example Response:**
{
  "tags": ["italian", "vegetarian", "quick", "spicy"],
  "allergens": ["gluten", "nuts", "dairy"]
}

---

### /api/party/create

#### Overview
The `/api/party/create` endpoint is used to **create a new Party Mode session** in MealSlot.  
It generates a unique party code, creates a party record in the database, and adds the requesting user as the **host**.

---

#### POST /api/party/create
- **Purpose:** Create a new party session  
- **Request Body:** 
  - `nickname` (optional, string, 1–24 characters) – nickname for the host member; defaults to `"Host"`  
- **Response:**
  - Status 200: Party creation successful
    - `code` (string) – unique party code for joining  
    - `partyId` (string) – database ID of the party  
    - `memberId` (string) – database ID of the host member  
    - `host` (boolean) – always `true` for the creator
  - Status 400: Validation errors (invalid nickname)  
  - Status 500: Internal server error

**Example Request:**
POST /api/party/create
Content-Type: application/json

{
  "nickname": "Alice"
}

**Example Response:**
{
  "code": "AB12CD",
  "partyId": "123",
  "memberId": "456",
  "host": true
}

---

### /api/party/join

#### Overview
The `/api/party/join` endpoint allows a user to **join an existing active Party Mode session** using a party code.  
It creates a new party member in the database with an optional nickname.

---

#### POST /api/party/join
- **Purpose:** Join an active party  
- **Request Body:** 
  - `code` (string, required, 6 characters) – party code of the session to join  
  - `nickname` (optional, string, 1–24 characters) – nickname for the joining member; defaults to `"Guest"`  
- **Response:**
  - Status 200: Join successful
    - `partyId` (string) – database ID of the party  
    - `memberId` (string) – database ID of the new member  
    - `code` (string) – party code of the session  
  - Status 400: Validation errors (invalid code or nickname)  
  - Status 404: Party not found or inactive  
  - Status 500: Internal server error

**Example Request:**
POST /api/party/join
Content-Type: application/json

{
  "code": "AB12CD",
  "nickname": "Bob"
}

**Example Response:**
{
  "partyId": "123",
  "memberId": "789",
  "code": "AB12CD"
}

---

### /api/party/leave

#### Overview
The `/api/party/leave` endpoint allows a party member to **leave a Party Mode session**.  
It deletes the member record from the database.

---

#### POST /api/party/leave
- **Purpose:** Remove a member from a party  
- **Request Body:** 
  - `memberId` (string, required) – ID of the party member to remove  
- **Response:**
  - Status 200: Successfully removed
    - `ok` (boolean) – always `true`  
  - Status 400: Validation errors (invalid or missing memberId)  
  - Status 500: Internal server error

**Example Request:**
POST /api/party/leave
Content-Type: application/json

{
  "memberId": "456"
}

**Example Response:**
{
  "ok": true
}

---

### /api/party/spin

#### Overview
The `/api/party/spin` endpoint performs a **Party Mode spin**, selecting dishes for each category based on weighted scoring, locked selections, and optional power-ups.  
The spin result can be persisted to the database and optionally broadcast via WebSocket to other clients.

---

#### POST /api/party/spin
- **Purpose:** Perform a spin for a party session  
- **Request Body:** 
  - `code` (string, required, 6 characters) – party code  
  - `categories` (array[string], 1–6 items) – list of categories to spin  
  - `locked` (optional, array[object]) – pre-selected dishes to lock in the spin
    - `index` (integer, 0–5) – reel index  
    - `dishId` (string) – ID of locked dish  
  - `powerups` (optional, object)
    - `healthy` (boolean) – prefer healthy dishes  
    - `cheap` (boolean) – prefer cheaper dishes  
    - `max30m` (boolean) – prefer dishes that take ≤30 minutes
- **Response:**
  - Status 200: Spin successful
    - `spinId` (string) – unique identifier for the spin  
    - `reels` (array[array[Dish]]) – dishes available in each category  
    - `selection` (array[Dish]) – selected dishes for this spin  
  - Status 400: Validation errors (invalid request body)  
  - Status 500: Internal server error

**Example Request:**
POST /api/party/spin
Content-Type: application/json

{
  "code": "AB12CD",
  "categories": ["main", "soup", "veggie"],
  "locked": [{ "index": 0, "dishId": "main_pasta_primavera" }],
  "powerups": { "healthy": true }
}

**Example Response:**
{
  "spinId": "pty_spin_1699152000000",
  "reels": [
    [{"id":"main_pasta_primavera","name":"Pasta Primavera"}, ...],
    [{"id":"soup_minestrone","name":"Minestrone Soup"}, ...],
    [{"id":"veggie_roasted_carrots","name":"Roasted Carrots"}, ...]
  ],
  "selection": [
    {"id":"main_pasta_primavera","name":"Pasta Primavera"},
    {"id":"soup_minestrone","name":"Minestrone Soup"},
    {"id":"veggie_roasted_carrots","name":"Roasted Carrots"}
  ]
}

---

### /api/party/state

#### Overview
The `/api/party/state` endpoint retrieves the **current state of a Party Mode session**, including party details and all members.  
It is used by clients to sync the UI with the latest party data.

---

#### GET /api/party/state
- **Purpose:** Fetch the current state of a party  
- **Query Parameters:** 
  - `code` (string, required, 6 characters) – party code of the session  
- **Response:**
  - Status 200: Party state successfully retrieved
    - `party` (object)
      - `id` (string) – database ID of the party  
      - `code` (string) – party code  
      - `isActive` (boolean) – whether the party is active  
      - `constraints` (object) – merged constraints for the party  
    - `members` (array[object]) – list of party members
      - `id` (string) – member ID  
      - `nickname` (string | undefined) – member nickname  
      - `prefs` (object) – member preferences
  - Status 400: Validation errors (invalid or missing code)  
  - Status 404: Party not found  
  - Status 500: Internal server error

**Example Request:**
GET /api/party/state?code=AB12CD

**Example Response:**
{
  "party": {
    "id": "123",
    "code": "AB12CD",
    "isActive": true,
    "constraints": {}
  },
  "members": [
    {
      "id": "456",
      "nickname": "Alice",
      "prefs": {}
    },
    {
      "id": "789",
      "nickname": "Bob",
      "prefs": {}
    }
  ]
}

---

### /api/party/update

#### Overview
The `/api/party/update` endpoint allows a **party member to update their preferences**.  
It also recomputes and updates the party's merged constraints based on all members' preferences.

---

#### POST /api/party/update
- **Purpose:** Update a member's preferences and recalculate merged party constraints  
- **Request Body:** 
  - `partyId` (string, required) – ID of the party  
  - `memberId` (string, required) – ID of the member updating preferences  
  - `prefs` (object, required) – member preferences (must conform to `PrefsSchema`)  
- **Response:**
  - Status 200: Update successful
    - `merged` (object) – merged constraints for the party  
    - `conflict` (object) – conflicts detected among members’ preferences  
    - `suggestions` (object) – suggestions to resolve conflicts  
  - Status 400: Validation errors (invalid request body)  
  - Status 500: Internal server error

**Example Request:**
POST /api/party/update
Content-Type: application/json

{
  "partyId": "123",
  "memberId": "456",
  "prefs": { "diet": "vegetarian", "maxTime": 30 }
}

**Example Response:**
{
  "merged": { "diet": "vegetarian", "maxTime": 30 },
  "conflict": {},
  "suggestions": {}
}

---

### /api/places

#### Overview
The `/api/places` endpoint searches for restaurants based on provided cuisines and optional location hints.  
It uses the Google Maps Places API (text search) and geocoding to determine restaurant locations and distances.

---

#### POST /api/places
- **Purpose:** Find restaurants for given cuisines and location  
- **Request Body:** 
  - `cuisines` (array[string], required) – list of cuisine types to search for  
  - `locationHint` (string, optional) – city or area name for geocoding  
  - `lat` (number, optional) – latitude of user location  
  - `lng` (number, optional) – longitude of user location  
- **Response:**
  - Status 200: Search results returned  
    - `results` (object) – keys are cuisine names, values are arrays of restaurant objects
      - `id` (string) – internal ID for the restaurant  
      - `name` (string) – restaurant name  
      - `addr` (string | undefined) – formatted address or vicinity  
      - `rating` (number | undefined) – Google rating  
      - `price` (string | undefined) – price level as $–$$$$  
      - `url` (string | undefined) – Google Maps link  
      - `cuisine` (string) – cuisine category  
      - `distance_km` (number | undefined) – distance from origin (user location or geocoded city)  
      - `lat` (number | undefined) – latitude  
      - `lng` (number | undefined) – longitude  
    - `errors` (array) – list of failed cuisine searches with messages  
    - `notice` (string, optional) – message if geocoding failed or distance could not be computed  
  - Status 400: Validation errors (invalid request body)

**Example Request:**
POST /api/places
Content-Type: application/json

{
  "cuisines": ["Italian", "Sushi"],
  "locationHint": "San Francisco",
  "lat": 37.77,
  "lng": -122.42
}

**Example Response:**
{
  "results": {
    "Italian": [
      {
        "id": "g_abc123",
        "name": "Luigi's Trattoria",
        "addr": "123 Main St, San Francisco, CA",
        "rating": 4.5,
        "price": "$$",
        "url": "https://www.google.com/maps/place/?q=place_id:abc123",
        "cuisine": "Italian",
        "distance_km": 2.1,
        "lat": 37.776,
        "lng": -122.417
      }
    ],
    "Sushi": [ ... ]
  },
  "errors": [],
  "notice": "Could not geocode location; distance omitted."
}

---

### /api/recipe

#### Overview
The `/api/recipe` endpoint generates recipes for selected dishes.  
It uses either a real LLM (if API keys are provided) or deterministic stubs for testing and development.

---

#### POST /api/recipe
- **Purpose:** Retrieve recipes (including YouTube video stubs) for a given set of dish IDs  
- **Request Body:** 
  - `dishIds` (array[string], required) – list of dish IDs to generate recipes for  
- **Response:**
  - Status 200: Recipes successfully generated  
    - `recipes` (array) – each item conforms to `RecipeSchema` and contains recipe details for a dish, including optional YouTube video links  
  - Status 400: Validation errors (invalid `dishIds` array)

**Example Request:**
POST /api/recipe
Content-Type: application/json

{
  "dishIds": ["main_pasta_1", "veggie_salad_2"]
}

**Example Response:**
{
  "recipes": [
    {
      "dishId": "main_pasta_1",
      "name": "Pasta Primavera",
      "ingredients": ["pasta", "tomatoes", "zucchini", "olive oil"],
      "steps": ["Boil pasta", "Sauté vegetables", "Mix together"],
      "videoUrl": "https://www.youtube.com/watch?v=abc123"
    },
    {
      "dishId": "veggie_salad_2",
      "name": "Garden Salad",
      "ingredients": ["lettuce", "tomatoes", "cucumbers", "dressing"],
      "steps": ["Chop vegetables", "Mix together", "Add dressing"],
      "videoUrl": "https://www.youtube.com/watch?v=def456"
    }
  ]
}

---

### /api/spin

#### Overview
The `/api/spin` endpoint performs a weighted "slot machine" spin for dishes in a given category.  
It allows optional filtering by tags, allergens, locked slots, and power-ups, and persists the spin result in the database.

---

#### POST /api/spin
- **Purpose:** Generate a random selection of dishes from a specified category  
- **Request Body:**
  - `category` (string, required) – the category to spin from, e.g., "main"  
  - `tags` (array[string], optional) – include only dishes with these tags  
  - `allergens` (array[string], optional) – exclude dishes with these allergens  
  - `locked` (array[object|number], optional) – locked slots, each as `{ index, dishId }` or just `index`  
  - `powerups` (object, optional) – boost certain selections:  
    - `healthy` (boolean)  
    - `cheap` (boolean)  
    - `max30m` (boolean)  
  - `dishCount` (number, optional) – how many reels to generate (default 1)  

- **Response:**
  - Status 200: Successful spin  
    - `spinId` (string) – unique identifier for the spin  
    - `reels` (array of arrays of `Dish`) – the dishes considered per reel  
    - `selection` (array of `Dish`) – the resulting spin selection  
  - Status 400: Validation errors (e.g., missing `category`)  
  - Status 500: Internal server error

**Example Request:**
POST /api/spin
Content-Type: application/json

{
  "category": "main",
  "tags": ["pasta"],
  "allergens": ["nuts"],
  "locked": [{ "index": 0, "dishId": "main_pasta_1" }],
  "powerups": { "healthy": true },
  "dishCount": 1
}

**Example Response:**
{
  "spinId": "spin_1690000000000",
  "reels": [
    [
      { "id": "main_pasta_1", "name": "Pasta Primavera", "category": "main", ... },
      { "id": "main_pasta_2", "name": "Spaghetti Bolognese", "category": "main", ... }
    ]
  ],
  "selection": [
    { "id": "main_pasta_1", "name": "Pasta Primavera", "category": "main", ... }
  ]
}

---

### /api/youtube

#### Overview
The `/api/youtube` endpoint retrieves recipe videos for a given list of dishes using the YouTube Data API.  
If the API key is missing, it returns deterministic stub videos for development and testing purposes.

---

#### POST /api/youtube
- **Purpose:** Fetch YouTube recipe videos for specified dishes  
- **Request Body:**
  - `dishes` (array[string], required) – list of dish names to search for  

- **Response:**
  - Status 200: Successful query  
    - `results` (object) – mapping from dish name → array of videos:  
      - `id` (string) – video ID  
      - `title` (string) – video title  
      - `description` (string) – video description  
      - `url` (string) – YouTube URL  
      - `thumbnail` (string) – thumbnail URL  
    - `errors` (array) – any errors per dish  
    - `notice` (string, optional) – shown if stubs are returned due to missing API key  
  - Status 400: Validation errors (e.g., empty dishes array)  

**Example Request:**
POST /api/youtube
Content-Type: application/json

{
  "dishes": ["Pasta Primavera", "Spaghetti Bolognese"]
}

**Example Response:**
{
  "results": {
    "Pasta Primavera": [
      {
        "id": "abc123",
        "title": "Pasta Primavera Recipe",
        "description": "How to make Pasta Primavera...",
        "url": "https://www.youtube.com/watch?v=abc123",
        "thumbnail": "https://img.youtube.com/vi/abc123/default.jpg"
      }
    ],
    "Spaghetti Bolognese": [
      {
        "id": "def456",
        "title": "Spaghetti Bolognese Recipe",
        "description": "Traditional Italian Spaghetti...",
        "url": "https://www.youtube.com/watch?v=def456",
        "thumbnail": "https://img.youtube.com/vi/def456/default.jpg"
      }
    ]
  },
  "errors": [],
  "notice": "YOUTUBE_API_KEY not set — returning stubbed videos. Set YOUTUBE_API_KEY to enable real searches."
}

---

## Notes
- All API routes are typed with TypeScript  
- Zod validation is applied to requests and responses  
- Rate limiting is applied on all routes via `lib/rateLimit.ts`  
- For missing API keys, deterministic stubs allow testing without external calls