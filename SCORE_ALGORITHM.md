# VitalOS Score Algorithm

Last updated: May 16, 2026

VitalOS scores are beta wellness estimates calculated from user-permitted Apple Health / HealthKit data. They are designed to be explainable, confidence-aware, and personal-baseline driven.

VitalOS is not a medical device. Scores do not diagnose, treat, cure, monitor, or prevent medical conditions.

## Score Modules

| Module | Inputs in the current beta model | Output |
| --- | --- | --- |
| Recovery | HRV, resting heart rate, prior-night sleep, recent load, respiratory rate, blood oxygen when available | 0-100 readiness estimate |
| Sleep Quality | Sleep duration, consistency, stages when available, interruptions, sleep debt | 0-100 sleep estimate |
| Daily Load | Active energy, exercise minutes, steps, workouts, recent trend against baseline | 0-100 activity burden |
| VitalOS Today Score | Recovery, Sleep Quality, Load Balance | 0-100 daily wellness summary |
| Confidence | Required signal coverage, data freshness, baseline stability | Low, medium, or high confidence |

## Baselines

VitalOS should compare most signals against the user's recent history instead of a universal ideal.

Current public target:

- Use a 28-day rolling baseline when enough samples exist.
- Use a 7-day recent trend when useful for momentum.
- Use robust median and median absolute deviation where possible.
- Cap outlier influence so one unusual reading does not dominate the score.
- Reduce confidence when the baseline is too sparse or unstable.

```text
signal_delta = clamp((today_value - rolling_median_28d) / rolling_mad_28d, -3, 3)
signal_score = map_delta_to_0_100(signal_delta)

for inverse signals such as resting heart rate:
signal_score = 100 - map_delta_to_0_100(signal_delta)
```

## Formula

The beta target weights are:

```text
recovery =
  0.30 * hrv_score +
  0.20 * resting_heart_rate_score +
  0.25 * sleep_quality_score +
  0.15 * recent_load_balance_score +
  0.10 * oxygen_respiration_score

sleep_quality =
  0.40 * duration_score +
  0.20 * consistency_score +
  0.20 * sleep_stage_score +
  0.20 * interruption_score

daily_load =
  0.35 * active_energy_score +
  0.25 * exercise_minutes_score +
  0.20 * step_score +
  0.20 * workout_intensity_score

vitalos_today =
  0.45 * recovery +
  0.35 * sleep_quality +
  0.20 * load_balance_score
```

`daily_load` is not automatically "good" or "bad." It is an activity burden score. `load_balance_score` converts activity burden into a wellness context by comparing today's load with recovery, sleep, and recent baseline.

## Confidence

Confidence is separate from the score. A high score with low confidence should be treated as weak evidence.

```text
confidence =
  0.45 * required_signal_coverage +
  0.35 * data_freshness +
  0.20 * baseline_stability
```

Suggested label thresholds:

- Low: confidence below 0.55.
- Medium: confidence from 0.55 to below 0.78.
- High: confidence at or above 0.78.

## Score Receipts

Every score should be explainable with a receipt that lists:

- Signals that raised the score.
- Signals that lowered the score.
- Missing or stale signals.
- Baseline availability.
- Confidence label and the main reason for that label.

Example:

```text
Recovery 78 - High confidence
+ HRV is above your recent baseline.
+ Resting heart rate is near baseline.
- Sleep debt increased after a shorter night.
Missing: blood oxygen was not available for this date.
```

## Missing Data Rules

- Missing optional signals should not set a score to zero.
- Missing required signals should reduce confidence and may suppress the score if the estimate would be misleading.
- If Apple Health sync is stale, show a freshness warning.
- If a user denies a HealthKit permission, explain that the related score ingredient is unavailable.

## Limits

- HealthKit samples may be inaccurate, delayed, duplicated, or affected by device fit.
- Travel, illness, medications, alcohol, stress, shift work, and unusual training can affect signals.
- The beta formula is subject to calibration as validation data improves.
- Users should not use VitalOS for medical, emergency, legal, financial, or safety decisions.
