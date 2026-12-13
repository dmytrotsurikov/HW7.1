# Run evidence: Guest adds Audi TT

- Tool: Playwright CLI for UI inspection; Playwright Test for execution.
- Command: `npx playwright test tests/add-car.spec.ts`
- Timestamp: `2026-12-13T02:49:10Z` (run start, UTC).
- Environment: Windows (`win32 x64`), Node.js `v20.16.0`, Playwright Chromium, `https://qauto.forstudy.space`.

## Setup

`npm run preflight` reported:

- Playwright CLI `1.62.1`.
- Playwright CLI Chromium ready: `true`.
- Playwright CLI config ready: `true`.
- Course project structure: `OK`.

The local browser-auth config was consumed by the tools and its contents were not copied into this evidence.

## Locator and action evidence

Current UI accessibility snapshots confirmed:

- `Guest log in` and `Add car` are buttons.
- The Add car form has comboboxes `Brand` and `Model`, a `Mileage` spinbutton, and an `Add` button.
- The form offered the requested `Audi` brand and `TT` model. Mileage accepted `12000`.
- After saving, Garage showed a list item with `Audi TT` and mileage `12000`.

## Assertions and sources

| Element | Source |
|---|---|
| Guest flow, Audi, TT, Mileage `12000`, and Garage result requirement | `specs/add-car.md` |
| Accessible names and current control roles | Playwright CLI accessibility snapshots from the current UI |
| Implemented actions and assertions | `tests/add-car.spec.ts` |
| Run result | Exact Playwright Test terminal output below |

## Actual terminal output

```text
Running 1 test using 1 worker

  ok 1 [chromium] › tests\add-car.spec.ts:3:5 › guest can add an Audi TT to Garage (2.6s)

  1 passed (3.4s)
```

## Assessment

- FACTS: The single Chromium test passed; the test asserts Garage URL and visible `Audi TT` after saving.
- ASSUMPTIONS: None.
- RISKS: Guest profile changes are temporary; the UI states they will be lost.
- HUMAN CORRECTION: None.
- DECISION: `ACCEPT` — the user requested publishing this result after the successful run.
