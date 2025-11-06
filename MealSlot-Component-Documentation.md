

---

# Component: DishCountInput

## Overview
DishCountInput is a React client component that allows users to specify the number of dishes. 
It validates input to ensure only positive integers are accepted and calls a callback on change.

## Props
Prop       | Type                         | Description
-----------|------------------------------|-------------------------------------------------
value      | number                       | Current number of dishes
onChange   | (newCount: number) => void   | Callback fired when input changes to a valid number

## Behavior
- Users can type numbers; empty input is allowed while editing.
- Only positive integers trigger onChange.
- Updates internal input state in real-time.

## Example Usage
&lt;DishCountInput value={2} onChange={(count) =&gt; console.log(count)} /&gt;

## Notes
- Styled with Tailwind CSS.
- Fully controlled component with internal state for editing convenience.

---

# Component: FilterMenu

## Overview
FilterMenu is a React client component that displays selectable tags and allergens 
fetched from the `/api/filters` endpoint. Users can toggle filters, and changes 
are propagated to parent components via callback props.

## Props
Prop                | Type                         | Description
------------------- | ---------------------------- | -------------------------------------------------
onTagChange         | (tags: string[]) =&gt; void  | Callback triggered when selected tags change
onAllergenChange    | (allergens: string[]) =&gt; void | Callback triggered when selected allergens change

## Behavior
- Fetches available tags and allergens on mount from `/api/filters`.
- Users can expand dropdowns for Tags and Allergens.
- Buttons toggle selection for tags and allergens.
- Selected items are highlighted (`bg-neutral-900 text-white`) and updates are sent via props.
- Accessible: buttons have `aria-pressed` states.

## Example Usage
&lt;FilterMenu
  onTagChange={(tags) =&gt; console.log("Selected tags:", tags)}
  onAllergenChange={(allergens) =&gt; console.log("Selected allergens:", allergens)}
/&gt;

## Notes
- Uses `cn` utility for conditional className concatenation.
- Styled with Tailwind CSS.
- Fully controlled through internal state for selection tracking.

---

# Component: MapWithPins

## Overview
MapWithPins is a React client component that displays a Google Map with markers for a list of venues. 
It also optionally shows the user's current location.

## Props
Prop      | Type                | Description
--------- | ------------------ | -------------------------------------------------
venues    | Venue[]             | Array of venue objects to display as pins on the map

### Venue type
Property  | Type      | Description
--------- | --------- | -------------------------------------------------
id        | string    | Unique identifier for the venue
name      | string    | Name of the venue
lat       | number?   | Latitude of the venue (optional)
lng       | number?   | Longitude of the venue (optional)
url       | string?   | Optional URL for the venue website

## Behavior
- Requests user's geolocation once on mount.
- Dynamically loads the Google Maps JS API if not already loaded.
- Centers map on user location if available, else first venue, else fallback to default coordinates (Raleigh, NC).
- Adds markers for each venue with clickable InfoWindows showing name and website link if provided.
- Adds a blue circular marker for the user's location.
- Automatically fits map bounds to include all markers.
- Handles API key via `NEXT_PUBLIC_GOOGLE_MAPS_KEY` environment variable.

## Example Usage
&lt;MapWithPins
  venues={[
    { id: "v1", name: "Pizza Place", lat: 35.78, lng: -78.64, url: "https://pizzaplace.com" },
    { id: "v2", name: "Sushi Spot", lat: 35.77, lng: -78.63 }
  ]}
/&gt;

## Notes
- Uses `useRef` to reference the map container div.
- Map height is 360px and fully responsive in width.
- Ensures Google Maps script is only loaded once even if multiple MapWithPins instances exist.
- Gracefully handles missing coordinates or API key by logging warnings.

---

# Component: PartyClient

## Overview
`PartyClient` is a React client component for creating, joining, and interacting with a “party” session where multiple participants can share preferences (diet, allergens, budget, and time) and perform spins to generate selections. It supports live updates via WebSocket.

## Props
Prop       | Type   | Description
---------- | ------ | ---------------------------------------------------------
code       | string | Optional initial party code to prefill input

## State
State key          | Type                                   | Description
-----------------  | ------------------------------------- | ---------------------------------------------
code               | string                                 | Current party code input
state              | PartyState \| null                     | Current party state fetched from API
memberId           | string \| null                         | Current member ID
nickname           | string                                 | Member nickname
prefs              | PrefsSchema                            | Local member preferences
lastSpin           | any[] \| null                          | Last spin result
partyMembers       | any[]                                   | List of live party members from WS
memberPrefs        | Record&lt;string, any&gt;               | Map of member preferences from WS

## Helper Component: Chip
- Renders a toggleable button representing a preference option.
- Props:
  - `active?: boolean` — whether selected
  - `children: ReactNode` — label
  - `onClick?: () => void` — click handler
  - `disabled?: boolean` — disables interaction

## Features

### Party Creation / Joining
- Users can enter a nickname and either:
  - Create a new party (no code required)
  - Join an existing party with a 6-character code
- After creation or join, fetches party state via `/api/party/state`
- Emits `join` to WebSocket to receive live updates

### Preferences
- Members can set:
  - Diet (`DietEnum`)
  - Allergens (`AllergenEnum`)
  - Budget (1–3)
  - Time (1–3)
- Preferences are pushed to server via `/api/party/update` and optionally emitted over WS

### Spins
- Host can trigger a spin for predefined categories (`main`, `veggie`, `soup`, `meat`, `dessert`)
- Displays last spin result in real-time from WS

### Live Party Overview
- Shows live member list and their current preferences
- Updates via WebSocket events:
  - `spin_result`
  - `party_state`
  - `prefs_update`

### Layout
- Two-column grid:
  - Left: Party code, nickname, create/join buttons
  - Right: Member preferences, merged constraints, spin results, live party overview

## Example Usage
&lt;PartyClient code="ABC123" /&gt;

## Notes
- Uses `useRef` to hold a Socket.IO client for real-time updates.
- Gracefully handles missing code or server failures.
- Ensures preferences merge and constraints display in JSON format.
- Uses Tailwind classes for styling components (rounded borders, spacing, typography).

---

# Component: PowerUps

## Overview
`PowerUps` is a React client component that allows users to toggle optional “power-up” filters for dish selection. It visually displays toggleable buttons for “Healthy”, “Cheap”, and “≤30m” options.

## Props
Prop   | Type             | Description
------ | ---------------- | ---------------------------------------------------------
value  | PowerUpsInput    | Current state of each power-up toggle
onChange | (v: PowerUpsInput) => void | Callback invoked when a toggle changes

## Features
- Three toggleable options:
  - **Healthy** — prioritize healthy dishes
  - **Cheap** — prioritize lower-cost dishes
  - **≤30m** — prioritize dishes that can be prepared in ≤30 minutes
- Clicking a button toggles its state and calls `onChange` with the new `PowerUpsInput`
- Uses Tailwind classes to visually indicate active and inactive states

## Example Usage
&lt;PowerUps value={{ healthy: true, cheap: false, max30m: false }} onChange={setPowerUps} /&gt;

## Notes
- Utilizes a helper `cn` function to conditionally apply Tailwind classes
- Buttons have `aria-pressed` set for accessibility
- Designed as a compact section with rounded borders and shadow styling

---