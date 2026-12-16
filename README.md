        # JavaScript Week 3 Assignment — Warmup & Smart-ease (Back to the Basics)

A set of JavaScript exercises practicing array manipulation, objects, time/percentage calculations, input validation, case-insensitive search, and usage summaries.

## Exercises Included

### Warmup

- **Item Array Removal:** Finds `"Ahmad"` using `indexOf` and removes it cleanly with `splice`.
- **When Will We Be There? (`calculateTravelTime`):** Calculates hours and rounded minutes from `speed` and `destinationDistance`.
- **Series Duration of My Life (`logOutSeriesText`):** Converts series lengths (`days`, `hours`, `minutes`) into total minutes, calculates each show's percentage of an 80-year lifespan, and logs the combined total.

### NOnoN0nOYes (Note-Taking App)

- **Save a Note (`saveNote`):** Stores `{ content, id }` objects in the `notes` array.
- **Get a Note (`getNote`):** Validates that `id` is a number and returns the matching note object.
- **Log Out Notes (`logOutNotesFormatted`):** Prints each note's `id` and `content` in a readable format.
- **Search Notes (`searchNotes`):** Performs a case-insensitive substring search (`.toLowerCase()` + `.includes()`) and returns matching notes.

### cactusIO-interactive (Smartphone Usage App)

- **Add Activity & Show Status (`addActivity`, `showStatus`):** Records `{ date, activity, duration }` entries, checks for empty activity lists, sums total usage minutes, warns when exceeding `usageLimit` (**500** min), and returns a summary string.
- **App Usage Breakdown (`getAppBreakdown`):** Aggregates total minutes per app into an object and logs a formatted breakdown.

## How You Handle This Project

- **Validate inputs before processing:** In `getNote`, you check that `id` is a valid number before searching, and in `showStatus` / `getAppBreakdown`, you guard against empty arrays early.
- **Work with objects and arrays cleanly:** You model real-world records—such as `{ content, id }` notes and `{ date, activity, duration }` activities—and accumulate totals or grouped counts step by step.
- **Add practical extras thoughtfully:** Beyond the core requirements, you added case-insensitive keyword matching in `searchNotes` and a per-app summary in `getAppBreakdown`.

---

## Why You Are Doing This Project

- **Transition from simple values to structured data:** Practice combining arrays and objects (`seriesDurations`, `notes`, `activities`) to represent realistic application data.
- **Strengthen data-querying & aggregation skills:** Build confidence searching lists, filtering/matching text, summing durations, and grouping values by key.
- **Prepare for interactive UI and backend work:** These patterns—creating records, looking up by ID, searching, and summarizing data—are the core building blocks of real web apps.

Would you like to expand this into a full `README.md` with expected console outputs and edge-case notes?
