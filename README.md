# 2026 water heater conformance test results

This repository archives CTA-2045 water heater test runs from 2026. For the latest runs, see the `jeff_conformance_test_saved_data_2027` repository.

## Find a run

Choose a test station ([WH-1](WH-1/), [WH-2](WH-2/), [WH-3](WH-3/), or [WH-4](WH-4/)) and look for the test name. The timestamp at the end of each run folder name gives the start time in Pacific time.

For example, [WH-2/ALU-Shed-Recovery-SLE1_2026_08_16_023459_PDT](WH-2/ALU-Shed-Recovery-SLE1_2026_08_16_023459_PDT/) started on August 16, 2026 at 2:34:59 AM PDT.

To compare runs, browse [Comparison_plots](Comparison_plots/) by test name. Earlier plots are in [old_plots](Comparison_plots/old_plots/).

## Review the results

Open `conformance_test_report.xlsx` when available. Some 2026 runs lack a workbook or summary plots. For those runs, start with `master_schedule.csv` for the planned phases and `orchestrator_events.csv` for the recorded sequence of events.

| What to check | Files |
| --- | --- |
| Planned CTA commands | `cta_schedule_preview.csv`, `cta_schedule_generated.csv` |
| Event timing and phase summaries | `event_timeline.csv`, `event_timeline.png`, `phase_summary.png` |
| Commands, device responses, and operational states | `cta_events.csv`, `cta_controller.log`, `operational_state_verification.png` |
| Measured power, reported energy values, and water draws | `power.csv`, `cta_commodity.csv`, `water_draw_*.csv` |
| Equipment and device details | `equipment.json`, `cta_device_information.csv` |

When checking a Shed request, match the command timestamp to the application ACK or NAK and the next reported operational state. A link ACK alone confirms receipt of the message.

## Preserve the archive

Keep each run's original files together in its timestamped folder. Save new comparisons and analysis separately so the recorded results remain intact.
