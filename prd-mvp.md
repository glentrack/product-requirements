# Glen Track — MVP Product Requirements Document

## Purpose

This document defines the minimum viable product for Glen Track. The scope is intentionally constrained to the smallest possible product that solves the core problem: highland games organizers spending too long calculating results manually, with high risk of error. Every feature not listed here was explicitly considered and deferred.

---

## Problem Statement

Highland games piping and drumming competitions run entirely on paper. Judges write placings on scoresheets, stewards carry them to a central area, and organizers perform weighted arithmetic by hand under time pressure. The result is slow announcements and a high risk of calculation error. Glen Track replaces the calculation step with instant, automatic results the moment the last placing is entered.

---

## Users

| User | Access model | Description |
|---|---|---|
| Organizer | Persistent account | Creates and manages games and events; views results; announces winners |
| Steward | Event-scoped access code | Enters judge placings for their assigned events on the day |

> Do we need some middleground account that an Organizer can create that allows for longer term access and some elevated privileges?

Judges, participants, and governing body administrators are explicitly out of scope for MVP.

---

## Core User Flows

### 1. Organizer: Account & Game Setup (Pre-event)

The organizer creates an account and sets up a games before the event day.

**Account creation:**
- Email and password registration
- Single organizer per account (no team management in MVP)

**Create a games:**
- Games name, date, and location
- Organizer can have multiple games in their account (past and future)
- Games list is persistent — organizer can return to any previous games and view its data

**Create competitions within a games:**
- Select competition type (e.g. "Grade 3 Solo Piping", "Grade 2 Band MSR")
- Selecting a type auto-configures the scoring logic — no manual configuration required
- Organizer adds competitor names to each competition
- Organizer assigns one or more judges to each competition (name only in MVP — no judge accounts)
- Organizer assigns a steward to each competition

**Generate steward access codes:**
- Organizer enters the steward's email address when assigning them to a competition
- The steward receives an email containing their unique access code
- The code is scoped to only the competitions that steward has been assigned to

---

### 2. Steward: Score Entry (Day-of)

The steward enters the event on the day using their access code. They see only the competitions they are assigned to.

**Competitor check-in (solo events only):**
- The steward sees the pre-populated competitor list for their event
- Before or during the event, the steward marks each competitor's status: **Checked In**, **Scratched**, or **No-Show**
- Scratched and no-show competitors are excluded from scoring and do not appear in the results
- Check-in and score entry are part of the same view — the steward does not navigate between screens

**Score entry flow:**
- Steward selects their assigned competition
- For each judge assigned to the competition, enters that judge's placings against the active competitor list
  - Band competitions: enters placings for each judge separately (piping judges, ensemble judge, drumming judge)
  - Solo competitions: enters a single judge's placings (1st through 6th only; remaining competitors left unranked)
- Placings can be entered as each judge's sheet arrives — partial entry is supported
- Once all judges' placings are entered, the result is calculated automatically

**Validation rules enforced by the app:**
- No ties permitted through the ranked positions
- Solo: only 1st–6th can be assigned a placing
- Band: all competitors must be ranked with no ties
- Scratched and no-show competitors cannot be assigned a placing

---

### 3. Organizer: View Results (Day-of)

- Organizer sees a live results view for all competitions within their games
- Each competition shows one of three states: **Pending** (no placings entered yet), **In Progress** (partial placings entered), or **Complete** (all placings entered, result calculated)
- Complete competitions display the final ranked result on screen
- Organizer reviews and announces — no export or print required in MVP

---

## Scoring Logic

### Band Competitions

- Judges: 2 piping judges, 1 ensemble judge, 1 snare drumming judge (4 total)
- Each judge ranks all competing bands with no ties
- Weighted composite score calculated per band:
  - Piping: average of 2 piping judges' placings × 0.50
  - Drumming: ensemble judge placing × 0.25
  - Ensemble: snare drumming judge placing × 0.25
- Lowest composite score wins
- Tie-breaker: ensemble judge placing

> What about competitions like Chicago where there are 8 judges? The application schema supports 1 or more judges

### Solo Competitions

- Minimum 1 judge
- Judge assigns placings to 1st through 6th place only; all other competitors are unranked
- No ties permitted through 6th place
- If multiple judges are present (e.g. quartets), they collaborate to a single ranking before entry — the app records the agreed final placing, not individual judge scores

### Grade Templates

Selecting a competition type (e.g. "Grade 4 Solo Snare", "Grade 1 Band Medley") automatically applies the correct scoring logic. The organizer does not configure scoring rules manually.

> Perhaps we could make this a bit more generic? Whenever a competition is created we should have a "tie breaker" judge (e.g. Ensemble). I'm not sure what the rules are for Chicago but I'd have to assume it'll need to come down to a single tie breaking judge. I like the idea of having "ready to go" templates that take the thinking out of it.

---

## Competition Types Supported in MVP

### Band competitions
- Grades 1–5 (MSR and Medley)
- Public Performance Band

### Solo piping
- Grades 5–1, Open
> Grade 4 Sr., Grade 4 Jr., and Practice Chanter?

### Solo snare drumming
- Grades 5–1, Open

### Solo tenor drumming
- Grades 4–1, Open
> I don't know if the associations have numbers for tenor drumming grades? Some do and some don't? We'd have to handle this I think.

### Solo bass drumming
- Grades 4–1, Open
> Same comment for tenor grades

### Drum Major
- Amateur, Open

> **Note:** Open and Premier are treated as a single "Open" grade across all instrument types in MVP.

---

## What Is Explicitly Out of Scope for MVP

| Feature | Reason deferred |
|---|---|
| Judge accounts / digital score entry | Too large a behavior change; judges stay on paper |
| Participant-facing view | Solves a different problem; PA announcement is sufficient |
| Export / print results | Screen is sufficient for announcement in MVP |
| Season standings and year-end points | Cross-game reporting; not needed to solve the core problem |
| Offline mode | Unlikely scenario; connectivity required (see Assumptions) |
| Scoresheet scanning / OCR | Future capability |
| Governing body submission formatting | Manual process post-event; out of scope |
| Protest management | Handled verbally on the day |
| Payment processing | Not relevant to MVP |
| Multi-organizer / governing body admin view | Future GTM feature |

> At the very least, I think organizers should be able to make the results public so that anyone can view them?
> We already have the print mode working
> I think we need some type of CSV import so that way organizers can upload which contestants have paid?

---

## Assumptions and Known Risks

**Connectivity is required.**
Glen Track requires an internet connection to function. Games are occasionally held in locations with poor cellular coverage. This is acknowledged as a potential adoption objection. Prepared response: modern highland games venues increasingly have reliable coverage, and organizers can use a personal hotspot as a fallback. Offline mode is a future consideration if adoption data shows it to be a consistent blocker.

**Organizers know their competitor lists in advance.**
The app assumes competitors are entered during pre-event setup, 2–3 weeks before the games. Walk-up registrations on the day are not supported in MVP; the organizer would need to manually add a competitor before score entry begins.

**One organizer per games.**
A single organizer account manages a single games. Collaborative organizer access is not supported in MVP.

**Scoring rules are fixed per governing body.**
MVP is built to EUSPBA scoring logic. The architecture should allow scoring rules to be configurable in future to support RSPBA, WUSPBA, PPBSO, and other associations, but no multi-association configuration is exposed in MVP.

---

## Success Criteria for MVP

The MVP is considered successful if:

1. An organizer can set up a full games (25–30 competitions) in the app before the event day
2. A steward can enter all placings for their assigned competitions on the day without requiring training beyond a brief walkthrough
3. The organizer sees a correct, calculated result on screen within seconds of the last placing being entered
4. Zero calculation errors on results announced using Glen Track
