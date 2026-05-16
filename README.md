# VitalOS Beta Public Artifacts

Public beta pages and trust artifacts for VitalOS, an iOS wellness app for Apple Watch and Apple Health users.

VitalOS helps users understand recovery, sleep quality, daily load, trends, and score confidence from permitted HealthKit data. The current MVP is local-first and does not include accounts, backend sync, analytics SDKs, ads, subscriptions, cloud AI, or automatic QA export upload.

## Public Pages

- [Home](./index.html)
- [Product overview](./product/)
- [Score algorithm](./algorithm/)
- [Privacy policy](./privacy/)
- [Support](./support/)

## Public Repository Documents

- [Public artifacts guide](./PUBLIC_ARTIFACTS.md) - what should be public, what should stay private, and why.
- [Score algorithm](./SCORE_ALGORITHM.md) - current beta score ingredients, weighting, and confidence model.
- [Transparency notes](./TRANSPARENCY.md) - limits, privacy posture, caveats, and non-medical positioning.
- [Contributing](./CONTRIBUTING.md) - public feedback rules and private health-data handling.
- [Security](./SECURITY.md) - how to report security issues privately.

## What The Product Does

VitalOS reads user-permitted Apple Health data and computes wellness summaries:

- Recovery: how ready the body may be to absorb stress today.
- Sleep Quality: how supportive last night's sleep appears.
- Daily Load: how much activity burden is accumulating today.
- VitalOS Today Score: a simple daily wellness summary weighted toward recovery and sleep.
- Confidence: whether available data is complete, fresh, and stable enough to trust.
- Score Receipts: plain-language reasons a score moved up or down.

VitalOS is for general wellness and fitness insight. It is not a medical device and does not provide medical advice.

## How To Use The Beta

1. Install the VitalOS iOS beta build.
2. Grant the Apple Health permissions you choose to share.
3. Let VitalOS sync recent HealthKit samples from the device.
4. Review Recovery, Sleep Quality, Daily Load, and Confidence.
5. Open score receipts to understand which signals affected the score.
6. Report beta issues without posting raw health data publicly.

## Why VitalOS

Apple Health contains useful signals, but those signals often live as separate charts. VitalOS is built around explainability: one daily view, personal baselines, transparent scoring, confidence labels, and explicit missing-data notes.

## License

No open-source license has been added yet. Unless a license is added later, all rights are reserved by the repository owner.
