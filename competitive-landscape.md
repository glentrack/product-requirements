# Glen Track — Competitive Landscape

---

## The Current "Competitor": Pen and Paper

There is no meaningful digital competition in this space. The current workflow is entirely paper-based:

- **Evaluation Sheets** — pre-printed paper forms given to each judge before the contest. Judges write qualitative comments and assign a numeric placing per competitor.
- **Tally Sheets** — the judge signs these to certify results. Stewards physically collect them from the field.
- **Band Tabulation Sheet** — tabulators manually enter each judge's placings and calculate the weighted score (Piping 50%, Drumming 25%, Ensemble 25%). Arithmetic is done by hand or on a personal calculator/spreadsheet.
- **Results submission** — the Director of Piping and Drumming must forward completed tabulation forms to the governing body recording office within 3 days of the contest.

### Why the paper workflow fails

| Failure mode | Root cause | Consequence |
|---|---|---|
| Delayed results | Stewards must physically collect sheets and carry them to a tabulation area | Competitors wait 30–90+ minutes for results at large games |
| High risk of calculation error | Weighted band scoring (50/25/25) done by hand across 4 judges | Incorrect placements announced publicly |
| Corrections after announcement | No validation layer before results go public | Morale damage to competitors |
| Lost or illegible sheets | Paper in outdoor/weather conditions, handwriting variance | Events must be reconstructed or results voided |
| No audit trail | Paper is the only record until governing body submission | Protests are difficult to adjudicate cleanly |

---

## Adjacent Tools (Not Direct Competitors)

### General sports scoring apps
Apps like **ScoreVision**, **Heja**, or generic tournament bracket tools exist but are not built for the piping and drumming placement model. They don't understand weighted multi-judge scoring, the 1st–6th solo placement rule, or discipline-specific judging panels. Adapting them would require significant workaround.

> MWPBA heavily uses CompetitionSuite. Seems like that would be one of our biggest competitors.

### Spreadsheets (Excel / Google Sheets)
Some more organised events have moved tabulation from paper to a laptop spreadsheet. This partially solves the arithmetic error problem but:
- Still requires manual data entry from paper sheets
- No mobile-friendly entry for stewards on the field
- No structured workflow; every games invents their own sheet
- Results are still delayed because data entry is the bottleneck

### Highland games management platforms
There are a handful of general highland games administration tools (primarily for athletics events like caber toss, hammer throw, etc.) but none address piping and drumming scoring in any meaningful way.

### RSPBA (Scotland)
The Royal Scottish Pipe Band Association, the dominant governing body in Scotland, has invested in digital tools for their competitions. However, their system is not available to North American games, and their rule structures differ enough that a direct port would not be compliant.

---

## Glen Track's Competitive Position

Glen Track is purpose-built for the piping and drumming competition rule structure. No existing tool does this. The competitive moat is domain specificity — understanding the exact scoring logic, judge panel composition, grade structures, and tabulation rules so that organizers don't have to configure anything.

### Key differentiators

**Rule compliance baked in:** Weighted band scoring, solo 1st–6th placement rules, no-tie enforcement, discipline-qualified judge assignment — all handled automatically.

**Mobile-first for field use:** Built for a steward moving between events on a fairground, not a desktop spreadsheet.

**Zero-configuration results:** The organizer sets up the event; the app knows the scoring rules. No spreadsheet formulas to maintain or verify.

**Speed:** From the moment the last placing is entered, results are available instantly. No transit time, no arithmetic step.

---

## Risks to Monitor

- **Rule changes** — Governing body rulebooks are updated annually. Glen Track's scoring engine must stay current, creating an ongoing maintenance obligation.
- **Adoption friction** — Judges and stewards are volunteers. If the app requires more effort than paper on the day, adoption will fail. Onboarding and UX must be extremely simple.
- **Connectivity at games** — Highland games are often held in fields, parks, or fairgrounds with poor cellular coverage. The app must handle offline or low-connectivity conditions gracefully.
