\# VLSI Design Internship — Task 04: Document Timing and Results



\## Simulation Report Overview

This report documents waveforms, timing assumptions without physical signoff, and simulation comparison results for the digital controller (`16` synthetic records, `6` fields: `case\_id`, `reset`, `enable`, `input\_a`, `input\_b`, `expected\_output`)\[cite: 9, 10, 11].



\## Timing Assumptions \& Waveform Notes (No Physical Signoff)

\- \*\*No physical signoff:\*\* All timing intervals, sample points (`10ns` per vector, sampled at `+5ns`), and waveform states represent behavioral/simulated assumptions only—no silicon signoff or physical timing signoff is claimed\[cite: 9, 10, 11].

\- \*\*Waveform progression:\*\*
First 10ns is for reset of circuit
&#x20; - `T01–T07` (`0–70ns`, sampled at `5ns`..`65ns`): `reset = 0` with at least one control/data input at `0` -> `out = 0`.

&#x20; - `T08` (`70–80ns`, sampled at `75ns`): `reset = 0`, `enable = 1`, `input\_a = 1`, `input\_b = 1` -> `out = 1` pulse/high state (`expected\_output = 1` matches `observed\_output = 1`).

&#x20; - `T09–T16` (`80–160ns`, sampled at `85ns`..`155ns`): `reset = 1` active-high overrides inputs -> `out = 0`.

\- \*\*Data hygiene:\*\* Original input files remain untouched; missing/empty values are never silently replaced, and non-binary values outside `{0, 1}` are flagged as constraint violations\[cite: 9, 10, 11].



\## Files \& Workflow

\- \*\*Original inputs (untouched):\*\* `practice-data.csv`, `data-dictionary.csv`, `validation-template.csv`\[cite: 9]

\- \*\*Working timing \& results:\*\* `working-timing-results.csv` (or Excel sheet) with `sim\_window`, `sample\_point`, `observed\_output`, `waveform\_state`, and `notes`\[cite: 9, 10, 12]

\- \*\*Validation log:\*\* `validation-working.csv` (`T01` normal input, `T02` missing/empty input, `T03` constraint violation)\[cite: 9, 10, 11]



\## Decisions \& Limitations

\- Simulated timing is illustrative and behavioral only; STA (static timing analysis), PDK corner delays, hold/setup margins, and physical signoff are outside scope\[cite: 9, 10, 11].

\- Only synthetic practice inputs are used; no credentials or personal data are included\[cite: 9, 10, 11].



\## Reproducibility

1\. Open `practice-data.csv` and `data-dictionary.csv` as reference inputs\[cite: 9].

2\. Review the simulated timing windows (`10ns` steps) and `expected\_output` vs. `observed\_output` in `working-timing-results.csv`\[cite: 9, 10, 12].

3\. Check `validation-working.csv` for normal, missing/empty input, and constraint-violation evidence\[cite: 9, 10, 11].

