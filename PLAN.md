# Broadcast Production Scheduler — Build Plan

## Overview
A broadcast production scheduling pipeline that manages show lineups, segment rundowns, commercial break placement, crew assignments, and equipment planning. Designed for live TV and streaming operations where timing is everything and conflicts must be resolved immediately.

## Agents

| Agent | Model | Role |
|---|---|---|
| **lineup-reader** | claude-haiku-4-5 | Parses show lineup YAML/JSON, extracts segments, validates structure |
| **runtime-calculator** | (command phase) | python3 — calculates segment durations, total runtime, break windows |
| **crew-assigner** | claude-sonnet-4-6 | Assigns crew to segments based on skills, availability, and union rules |
| **rundown-generator** | claude-sonnet-4-6 | Builds minute-by-minute rundown with segment order, transitions, breaks |
| **conflict-resolver** | claude-sonnet-4-6 | Detects double-bookings, overtime, equipment conflicts; proposes fixes |
| **schedule-reviewer** | claude-opus-4-6 | Reviews final schedule for feasibility, flags risks, renders verdict |
| **reporter** | claude-haiku-4-5 | Generates call sheets, crew schedules, equipment lists, summary report |

## Phase Pipeline

```
1. parse-lineup          (agent: lineup-reader)
   Parse input show lineup, extract segments, validate data integrity.

2. calculate-runtimes    (command: python3)
   Calculate per-segment durations, total runtime, identify break windows,
   flag overruns vs. target slot length.

3. assign-crew           (agent: crew-assigner)
   Match crew members to segments based on role requirements, availability
   calendar, and union hour limits. Output crew-schedule.json.

4. generate-rundown      (agent: rundown-generator)
   Build the full broadcast rundown: segment order, transition types,
   commercial break placement, live-read positions, bumper timing.

5. resolve-conflicts     (agent: conflict-resolver)
   Scan for: crew double-bookings, equipment conflicts, overtime violations,
   missing roles. Auto-resolve where possible, flag blockers.

6. review-schedule       (agent: schedule-reviewer)
   Decision phase. Verdicts:
     - advance  → schedule is production-ready
     - rework   → send back to assign-crew (crew issues) or generate-rundown (timing issues)
     - fail     → lineup is infeasible, needs editorial changes

7. generate-reports      (agent: reporter)
   Produce: call sheet (per-person), master rundown PDF-ready markdown,
   equipment pull list, daily production calendar.
```

## Workflow Routing

```
parse-lineup → calculate-runtimes → assign-crew → generate-rundown
  → resolve-conflicts → review-schedule
      ├─ advance → generate-reports (done)
      ├─ rework  → assign-crew (max 3 rework loops)
      └─ fail    → parse-lineup (start over, max 1)
```

## MCP Servers

| Server | Purpose |
|---|---|
| **filesystem** | Read lineup input, write rundowns/call sheets/reports |
| **sequential-thinking** | Structured reasoning for conflict resolution and scheduling logic |

## Directory Structure

```
examples/broadcast-scheduler/
├── PLAN.md
├── README.md
├── CLAUDE.md
├── .ao/workflows/
│   ├── agents.yaml
│   ├── phases.yaml
│   ├── workflows.yaml
│   ├── mcp-servers.yaml
│   └── schedules.yaml
├── config/
│   ├── crew-roster.yaml        # Available crew with roles, skills, union status
│   ├── equipment-inventory.yaml # Cameras, audio, lighting, graphics systems
│   ├── show-template.yaml      # Default show format (30min, 60min, 90min)
│   └── union-rules.yaml        # Max hours, minimum breaks, overtime thresholds
├── input/
│   └── lineup.yaml             # Sample show lineup (segments, guests, topics)
├── templates/
│   ├── call-sheet.md           # Markdown template for per-person call sheets
│   ├── rundown.md              # Minute-by-minute rundown template
│   └── equipment-list.md       # Equipment pull list template
└── output/                     # Generated schedules, rundowns, reports
    └── .gitkeep
```

## Sample Data Design

**lineup.yaml** — A 60-minute evening news broadcast:
- Cold open (0:30)
- Top stories block (12:00) — 3 stories with live reporter hits
- Commercial break A (3:30)
- Weather segment (4:00)
- Feature/interview segment (8:00)
- Commercial break B (3:30)
- Sports roundup (6:00)
- Commercial break C (3:00)
- Kicker/closing (2:00)
- Credits roll (0:30)
- Buffer/padding allowance

**crew-roster.yaml** — 15-20 crew members:
- Anchors (2), reporters (3), camera operators (4), audio engineers (2),
  floor director (1), teleprompter operator (1), graphics operator (1),
  lighting tech (1), technical director (1), producer (1)
- Each with: availability windows, union status, max shift hours, skills

**equipment-inventory.yaml**:
- Studio cameras (3), field cameras (2), wireless mic kits (6),
  teleprompter (1), graphics system (1), lighting rigs (4)
- Each with: location, status (available/maintenance/deployed), booking calendar

## Command Phase Details

### calculate-runtimes (python3)
```bash
python3 -c "
import yaml, json, sys
# Read lineup, calculate per-segment duration
# Sum total runtime, compare to slot length
# Identify natural break windows
# Flag overruns (>2min over slot) or underruns (>3min under slot)
# Output: runtimes.json with per-segment timing + warnings
"
```

## Key AO Features Demonstrated

1. **Scheduled workflows** — daily call sheet generation, weekly production calendars
2. **Multi-agent pipeline** — 7 specialized roles from parsing to reporting
3. **Command phases** — python3 for runtime math, no external deps needed
4. **Decision contracts** — review-schedule verdict drives routing
5. **Rework loops** — crew/timing issues loop back without starting over
6. **Output contracts** — structured call sheets, rundowns, equipment lists
7. **Real-world domain** — broadcast production is timing-critical operations

## README Outline

1. What This Does — broadcast production scheduling pipeline
2. How It Works — phase-by-phase explanation with diagram
3. Quick Start — `ao daemon start`, provide lineup, get call sheets
4. Input Format — how to define a show lineup
5. Output — what reports you get (call sheets, rundowns, equipment lists)
6. Configuration — crew roster, equipment, union rules, show templates
7. Scheduling — daily/weekly automation
8. Architecture — agent roles and decision flow
