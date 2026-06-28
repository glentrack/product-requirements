# Glen Track — Product Brief

## The Problem

Highland games piping and drumming competitions rely entirely on paper-based processes to collect judge scoresheets, tally results, and announce winners. This manual workflow creates a compounding failure: results are slow, and the risk of error is high.

### Why results are slow

Events finish at staggered times throughout the day, but because calculation is manual, nothing gets tallied until the end when everything piles up at once. The organizer receives the final paper sheets from stewards minutes before the award ceremony begins, then must perform weighted arithmetic by hand across multiple judges before they can announce anything. The process creates an artificial bottleneck at the worst possible moment.

### Why the risk of error is high

Band scoring requires a weighted calculation across 4 judges (Piping 50%, Drumming 25%, Ensemble 25%) for every band in the field. With 20+ bands across multiple grades, manual arithmetic under time pressure carries significant risk of error. Incorrect results are not always caught on the day — sometimes they surface days later, after the band has already gone home believing they had won.

## The Core Promise

> Fast, accurate results — calculated the moment the last placing is entered, with no manual arithmetic and no risk of tabulation error.

## The Solution

Glen Track is a digital platform for highland games organizers to manage piping and drumming competition results end-to-end. Competitor lists and judge assignments are set up in advance, and on the day, stewards enter judge placings into the app as each event closes. Results are calculated instantly and available continuously throughout the day, so by the time the last event finishes, most results are already confirmed and ready to announce.

## How It Works (v1 Workflow)

**Pre-event (organizer, days/weeks before):**
- Creates the event in the app
- Builds competitor lists per event and grade
- Assigns judges and stewards to each event
- Grade-specific configuration (scoring rules, placement depth) is templated automatically — selecting "Grade 3 Solo Piping" pre-configures the event correctly

**Day-of (steward, as each event closes):**
- Receives paper scoresheet from judge
- Opens the event in the app — competitor list is pre-populated
- Enters the judge's placings, one judge at a time as sheets arrive
- App calculates and displays the result the moment all judge placings are entered

**Results (organizer):**
- Sees confirmed results in real-time as events close throughout the day
- No arithmetic step, no delay
- Result is ready to announce as soon as the last placing is entered

## Scoring Logic

**Band events:**
- 4 judges: 2 piping, 1 ensemble, 1 snare drumming
- Weighted composite: Piping 50%, Drumming 25%, Ensemble 25%
- All bands ranked with no ties; lowest composite score wins
- Tie-breaker: Ensemble placing

**Solo events:**
- Minimum 1 judge per event
- Judge ranks 1st through 6th place only; competitors beyond 6th are unranked
- No ties through 6th place

## Event Scale

A fully-loaded games typically includes:
- ~15–20 solo events (2–3 events per grade, Grades 5–1, plus Open/Premier)
- ~10 band events (MSR and Medley across Grades 5–1)
- Totaling 25–30 discrete events, each with their own competitor list, judge assignment, and result calculation

## Key Design Decisions

**Judges stay on paper in v1.** Asking judges to enter their own scores digitally is too large a behavior change. The steward is the data entry point — they transcribe placings from the judge's paper sheet into the app.

**Continuous workflow, not end-of-day batch.** The app should encourage organizers to process results event by event throughout the day. By the time the award ceremony begins, results should already be done.

**Grade-templated setup.** Selecting a grade and event type auto-configures the scoring rules. Organizers should not need to know the rulebook to use the app correctly.

## Secondary Benefits

Beyond result calculation, Glen Track serves as an organizational tool for the full event day:

**Competitor visibility:** A clear, structured list of who is competing in each event and grade. Gives stewards and organizers a single source of truth for who should be on the field and when.

**Staff assignment:** Judges and stewards are assigned to specific events within the app. The organizer can see the full staffing picture at a glance — which judge is covering which grade, which steward is responsible for which event.

Together these benefits position Glen Track as the central operational hub for running a piping and drumming program at a games.

## Out of Scope (v1)

- Judge-side digital score entry
- Scoresheet scanning / OCR (flagged as future capability)
- Competitor registration and pre-event scheduling
- Public-facing live leaderboard for spectators
- Payment processing
- Integration with governing body databases

## Key Assumptions to Validate

- Organizers know their competitor lists 2–3 weeks ahead of the event
- Stewards are willing to use a phone or tablet on the field to enter placings
- Games venues have sufficient connectivity for the app to function; offline mode may be required
- Grade-templated configuration covers the majority of events without needing manual override
- Scoring rules vary by governing body; the engine must be configurable to support multiple associations over time
