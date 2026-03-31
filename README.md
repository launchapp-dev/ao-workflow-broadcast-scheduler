# Broadcast Production Scheduler

A broadcast production scheduling pipeline that turns a show lineup YAML into locked rundowns, call sheets, crew schedules, and equipment lists — the complete production package for live TV and streaming operations.

## How It Works

```
input/lineup.yaml
       │
       ▼
┌─────────────────┐
│  parse-lineup   │  lineup-reader (haiku) — parse + validate segments
└────────┬────────┘
         │
         ▼
┌──────────────────────┐
│  calculate-runtimes  │  python3 — TC math, overrun detection, break windows
└──────────┬───────────┘
           │
           ▼
┌─────────────────┐
│  assign-crew    │◄──────────────────────────┐
└────────┬────────┘                           │
         │                                    │ rework (crew issues)
         ▼                                    │
┌──────────────────┐                          │
│ generate-rundown │                          │
└────────┬─────────┘                          │
         │                                    │
         ▼                                    │
┌──────────────────────┐                      │
│  resolve-conflicts   │                      │
└──────────┬───────────┘                      │
           │                                  │
           ▼                                  │
┌─────────────────────────────────────────┐   │
│         review-schedule (opus)          │───┘
│  advance / rework (→ assign-crew) / fail │
└──────────┬──────────────────────────────┘
           │ advance
           ▼
┌──────────────────┐
│ generate-reports │  reporter (haiku)
└──────────────────┘
           │
           ▼
output/
  ├── call-sheet.md
  ├── master-rundown.md
  ├── equipment-list.md
  └── production-summary.md
```

## Quick Start

```bash
cd examples/broadcast-scheduler
ao daemon start

# Run a full schedule build from the sample lineup
ao queue enqueue \
  --title "evening-news-2026-04-01" \
  --description "Evening News at Six — April 1 broadcast" \
  --workflow-ref broadcast-schedule

# Watch it run
ao daemon stream --pretty

# Check outputs
ls output/
```

## Scheduled Automation

```bash
# Enable daily call sheet generation (runs 6am Mon–Sat)
# and weekly production calendar (runs 8am Monday)
# Both are pre-configured in .ao/workflows/schedules.yaml
ao daemon start
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **lineup-reader** | claude-haiku-4-5 | Parses lineup YAML, validates segment data and timing |
| **crew-assigner** | claude-sonnet-4-6 | Assigns crew to segments respecting skills, availability, union rules |
| **rundown-generator** | claude-sonnet-4-6 | Builds time-coded rundown with transitions, breaks, and talent |
| **conflict-resolver** | claude-sonnet-4-6 | Detects and resolves double-bookings, overtime, equipment conflicts |
| **schedule-reviewer** | claude-opus-4-6 | Reviews complete schedule, makes advance/rework/fail decision |
| **reporter** | claude-haiku-4-5 | Generates call sheets, master rundown, equipment list, summary |

Runtime calculations run as a Python command phase (no external dependencies).

## Inputs

Edit `input/lineup.yaml` to define your show:
- Segment list with IDs, titles, types, and planned durations
- Required crew roles per segment
- Equipment needs
- Guest information

Edit `config/` files to configure your production:
- `crew-roster.yaml` — available crew, skills, availability windows, union status
- `equipment-inventory.yaml` — cameras, audio, lighting, graphics gear
- `union-rules.yaml` — shift limits, break requirements, overtime rules
- `show-template.yaml` — standard slot formats and transition defaults

## Outputs

| File | Description |
|---|---|
| `output/call-sheet.md` | Per-person call times, wrap times, assigned segments |
| `output/master-rundown.md` | Time-coded rundown table for the control room |
| `output/equipment-list.md` | Equipment pull list organized by department |
| `output/production-summary.md` | One-page EP summary with key contacts and stats |
| `output/rundown.json` | Machine-readable rundown (for downstream tools) |
| `output/crew-schedule.json` | Machine-readable crew assignments |
| `output/conflict-report.json` | Conflict scan results and auto-resolutions |

## AO Features Demonstrated

- **Scheduled workflows** — daily call sheet generation (6am Mon–Sat), weekly calendar (Monday)
- **Multi-agent pipeline** — 5 specialized agents handling distinct production tasks
- **Command phases** — Python for runtime math and TC calculations without external deps
- **Decision contracts** — reviewer emits `advance/rework/fail` with structured reasoning
- **Rework loops** — crew or timing issues loop back to the right phase (max 3 attempts)
- **Phase routing** — `fail` resets to parse-lineup; `rework` targets assign-crew
- **Output contracts** — structured JSON between phases, markdown documents for humans

## Requirements

- AO daemon (`ao daemon start`)
- Node.js (for MCP servers via npx)
- Python 3 (pre-installed on most systems; used in calculate-runtimes phase)
- No external API keys required — all processing is local

## Sample Lineup

The included `input/lineup.yaml` is a 60-minute evening news broadcast:
- Cold open → Top Stories block (3 segments) → Break A (3:30)
- Weather → Feature Interview → Break B (3:30)
- Sports Roundup → Break C (3:00)
- Kicker → Closing → Credits

Total planned runtime: 3,580 seconds vs 3,600-second slot.
