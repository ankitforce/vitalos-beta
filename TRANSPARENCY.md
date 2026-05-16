# VitalOS Transparency Notes

Last updated: May 16, 2026

VitalOS is built for explainable wellness insight. The public beta should be clear about what it does, what it does not do, how scores are calculated, and what data stays private.

![VitalOS local-first data posture](./assets/vitalos-local-first.svg)

## What VitalOS Is

VitalOS is an iOS wellness app for Apple Watch and Apple Health users. It reads user-permitted HealthKit data and summarizes recovery, sleep quality, daily load, trends, and confidence.

## What VitalOS Is Not

- Not a medical device.
- Not medical advice.
- Not a diagnostic, treatment, disease-monitoring, or emergency tool.
- Not a replacement for a clinician, coach, or Apple Health source data.
- Not a guarantee that a user should train, rest, sleep, or make a health decision.

## Data Posture

The current MVP:

- Stores HealthKit-derived metrics, scores, guidance, preferences, and sync status locally on device.
- Does not automatically send HealthKit data to a VitalOS backend.
- Does not include accounts, backend sync, analytics SDKs, crash-reporting SDKs, subscriptions, ads, or cloud AI.
- May include an explicit QA export tool that creates a local export only when the user chooses it.

## Score Posture

VitalOS should show:

- The score.
- The confidence label.
- The score receipt.
- Missing or stale signals.
- Caveats when a score is based on weak evidence.

VitalOS should not show false certainty. If confidence is low, the product should say so plainly.

## Claim Boundaries

Public copy should avoid:

- "Diagnoses fatigue."
- "Prevents overtraining."
- "Predicts illness."
- "Guarantees recovery."
- "Clinically proven" unless actual clinical evidence exists and is cited.

Safer copy:

- "Helps explain wellness signals."
- "Uses available HealthKit data to estimate recovery."
- "Shows score confidence and missing-data notes."
- "For general wellness and fitness insight."

## Public Feedback Safety

Public issue reports should not include raw health samples, QA exports, TestFlight invite links, private beta group details, or screenshots with identifiable health data.

Use private email for sensitive reports:
[ankit.kumar3514@gmail.com](mailto:ankit.kumar3514@gmail.com)
