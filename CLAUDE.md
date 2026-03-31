# Broadcast Production Scheduler — Project Context

## What This Is

An AO workflow that automates broadcast production scheduling for live TV and streaming.
It takes a show lineup YAML and produces locked rundowns, call sheets, and crew schedules.

## Domain: Broadcast Production

Key concepts agents must understand:

**Rundown** — The master document for a broadcast. Every row is a segment with a time code,
duration, type, talent, and transition. The control room runs the show from the rundown.

**Timecode (TC)** — HH:MM:SS format. Every segment has a start TC, end TC, and duration.
Running time = cumulative from top of show. Back-time = remaining to end.

**Commercial breaks** — Fixed-duration gaps where the network airs ads. Spots are typically
30s each. Break placement is strict: not in the first or last 5 minutes, minimum 8 minutes
between breaks on a 60-minute show.

**Bumpers** — Short 5-10 second transition segments: "Coming up after the break" or
"You're watching [show name]". Required before and after every commercial break.

**Crew roles** in this production:
- anchor — on-camera news presenter (AFTRA union)
- reporter / correspondent — field or in-studio reporter
- weather-anchor — meteorologist on camera
- camera-op / studio-camera — operates studio cameras
- audio-engineer / A1 — controls audio mix and talent mics
- floor-director / stage-manager — runs the studio floor
- teleprompter-op — operates prompter for anchors
- graphics-op / CG-op — operates Chyron/graphics system
- lighting-tech / gaffer — studio lighting
- technical-director / TD — switches cameras, runs MCR
- producer / EP — show producer, overall responsibility

**Union rules matter** — AFTRA, IATSE, and DGA all have shift limits, minimum break
requirements, and overtime thresholds. Violations are not optional items to skip.

## File Structure

```
input/lineup.yaml           ← Operator provides this to start a run
config/                     ← Production configuration (edit for your facility)
output/                     ← All generated files land here (not committed)
.ao/workflows/              ← AO workflow definitions
```

## Phase Flow

1. `parse-lineup` → reads input/lineup.yaml → writes output/parsed-lineup.json
2. `calculate-runtimes` → python3 → reads parsed-lineup.json → writes output/runtimes.json
3. `assign-crew` → reads crew-roster + runtimes → writes output/crew-schedule.json
4. `generate-rundown` → reads runtimes + crew-schedule → writes output/rundown.json + .md
5. `resolve-conflicts` → reads all output → writes output/conflict-report.json
6. `review-schedule` → reads all output → verdict: advance / rework / fail
7. `generate-reports` → reads rundown + crew-schedule → writes call-sheet, equipment-list, summary

## Key Rules for Agents

- Never assign a crew member outside their availability window
- Never exceed max_shift_hours for any crew member's union
- Always include BUMP segments before and after commercial breaks in the rundown
- Commercial break placement: not in first/last 5 min, min 8 min apart (60-min show)
- Total runtime must match slot_seconds ± 90 seconds for schedule-reviewer to advance
- All output goes to the output/ directory
- Use the filesystem MCP server for all file reads and writes
