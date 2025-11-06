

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

# Component: SlotMachine

## Overview
`SlotMachine` is a React client component that renders a set of `SlotReel` components (the reels) and a Spin button. It manages per-reel "locked" state, keeps locks in sync when the `selection` prop changes, displays a cooldown timer, and disables spinning when busy or cooling down. When the user clicks **Spin**, it calls the provided `onSpin` callback with an array of locked reels.

## Props
Prop        | Type                                 | Description
----------- | ------------------------------------ | -----------------------------------------------------------------------
reelCount   | `number`                             | Number of reels to render.
onSpin      | `(locked: Locked[]) => Promise<void> \| void` | Callback invoked when the Spin button is pressed. Receives an array of locked entries `{ index, dishId }`.
cooldownMs  | `number`                             | Remaining cooldown in milliseconds; used to show the cooldown and disable spinning while > 0.
busy        | `boolean` (optional)                 | When `true`, disables spinning (e.g., during a network operation).
selection   | `Dish[]` (optional)                  | Optional array of selected `Dish` objects mapped to reel indexes.

## Types
- `Locked` — `{ index: number; dishId: string }`  
- Internal `locked` state is `Record<number, string>` mapping reel index → dish id.

## Features
- Initializes and resets locks when `reelCount` changes.
- Keeps locks synchronized with `selection`:
  - If a reel was locked and `selection` still contains the same `dish.id` at that index, the lock persists.
  - Locks are cleared for reels where `selection` changed or the dish id no longer matches.
- `toggleLock(i)` toggles lock for reel `i` only if there is a dish present at that index.
- Computes `lockedArray` from the internal `locked` map and passes it to `onSpin`.
- Disables Spin when:
  - `busy` is true,
  - `cooldownMs > 0`, or
  - `reelCount === 0`.
- Shows a polite cooldown indicator (`aria-live="polite"`) formatted to tenths of a second when `cooldownMs > 0`.
- Button styling uses a `cn` helper to toggle Tailwind classes between enabled and disabled visual states.
- Renders a responsive grid of `SlotReel` components; each `SlotReel` receives:
  - `dish` — the dish for that reel (or `undefined`),
  - `locked` — boolean whether that reel is locked,
  - `onToggle` — callback to toggle the lock.

## Accessibility
- Cooldown text is announced to assistive tech via `aria-live="polite"`.
- Spin button uses `disabled` and `aria-disabled` consistently.
- `SlotReel` should internally handle accessible markup for lock controls (not shown here).

## Example Usage
&lt;SlotMachine
  reelCount={3}
  cooldownMs={0}
  busy={false}
  selection={[
    { id: "dish-1", name: "Pasta", /* ...Dish props */ },
    { id: "dish-2", name: "Salad" },
    { id: "dish-3", name: "Soup" }
  ]}
  onSpin={async (locked) =&gt; {
    // locked is something like [{ index: 0, dishId: "dish-1" }]
    console.log("Spinning with locked reels:", locked);
    await api.spin(locked);
  }}
/&gt;

## Notes
- Relies on a sibling `SlotReel` component and a `cn` utility for class joining.
- Uses `useEffect` to clear internal locks when `reelCount` changes.
- The lock-sync effect depends on a derived string of selected IDs (`selection.map(d =&gt; d.id).join("|")`) to trigger updates — this intentionally avoids deep dependency objects in the hook.
- Uses index-based keys for reels (`key={i}`) because reels are positional and `reelCount` may change; ensure `selection` aligns by index.
- `toggleLock` is safe-guarded to no-op if there is no `Dish` at the given index.

---

# Component: SlotReel

## Overview
`SlotReel` is a React client component that displays a single dish reel within the `SlotMachine` interface. It shows the dish’s name and category, and includes a button allowing the user to lock or unlock that reel. The component is purely presentational and controlled by its props.

## Props
Prop     | Type                | Description
-------- | ------------------- | ---------------------------------------------------------
dish     | `Dish` (optional)   | The `Dish` object representing the current reel’s dish. May be undefined if no dish is assigned.
locked   | `boolean`           | Whether the reel is currently locked.
onToggle | `() => void`        | Callback invoked when the lock/unlock button is pressed.

## Features
- Displays the dish name and category in a compact card layout.
- Uses Tailwind classes for layout and styling (`flex`, `rounded-2xl`, `shadow-sm`).
- Button toggles its label and visual style based on the `locked` state:
  - **Locked:** shows “Unlock” with dark background and white text.
  - **Unlocked:** shows “Lock” with white background and border.
- `aria-pressed` reflects the locked state for accessibility.
- `suppressHydrationWarning` is used on dish fields to avoid hydration mismatches in Next.js.
- Styling classes are conditionally applied using the shared `cn` utility.

## Example Usage
&lt;SlotReel
  dish={{ id: "dish-1", name: "Pasta Primavera", category: "Main" }}
  locked={false}
  onToggle={() =&gt; console.log("Toggled lock!")}
/&gt;

## Notes
- Typically used within the `SlotMachine` component, which manages the lock state and reel selection.
- The component itself does not maintain internal state; all lock logic is external.
- The design keeps consistent height (`h-40`) for uniform alignment across multiple reels.
- The button is intentionally minimal and keyboard-accessible for better UX.

---

# Component: VideoPanel

## Overview
`VideoPanel` is a React client component that displays categorized video thumbnails grouped by dish. Each dish section shows up to two related videos, which can be played inside a modal when clicked. It provides a lightweight, accessible way to preview and view embedded YouTube videos associated with specific dishes.

## Props
Prop          | Type                                | Description
------------- | ----------------------------------- | ---------------------------------------------------------
videosByDish  | `Record<string, Video[]>`           | An object mapping dish names (keys) to arrays of `Video` objects representing YouTube videos for each dish.

## Types
- **Video** — `{ id: string; title: string; thumbnail?: string }`

## Features
- Groups videos by dish using `Object.entries(videosByDish)`.
- Displays up to two videos per dish (`vids.slice(0, 2)`).
- Each video appears as a button with:
  - A thumbnail if provided (or a neutral fallback block).
  - A two-line title (`line-clamp-2`) for consistent sizing.
- Clicking a video opens a modal that embeds the YouTube player.
- The modal displays:
  - A dynamic title (`Playing: {video.title}`).
  - An embedded `<iframe>` with proper permissions (`allowFullScreen`).
- The currently playing video is stored in local component state using `useState`.
- The modal can be closed to reset the selected video.

## Accessibility
- Each video button includes an `aria-label` describing the action (e.g., “Play Banana Bread Tutorial”).
- Thumbnails use empty `alt` attributes (`alt=""`) for decorative imagery.
- The modal title is dynamically set for better screen reader context.
- Button and modal interactions are fully keyboard-accessible.

## Example Usage
&lt;VideoPanel
  videosByDish={{
    "Banana Bread": [
      { id: "abcd1234", title: "Banana Bread Tutorial", thumbnail: "/thumbs/banana.jpg" },
      { id: "efgh5678", title: "Quick Banana Bread Tips" }
    ],
    "Avocado Toast": [
      { id: "ijkl9012", title: "Perfect Avocado Toast" }
    ]
  }}
/&gt;

## Notes
- Uses the shared `Modal` component from `@/components/ui/Modal`.
- The embedded YouTube iframe uses a responsive container (`aspect-video`) for consistent scaling.
- The number of displayed videos per dish can be adjusted by changing the slice limit.
- Designed for a clean, mobile-friendly grid layout using Tailwind (`grid grid-cols-2 gap-2`).
- Safe rendering ensures that if a thumbnail is missing, a placeholder is shown instead.
