# VitalOS Public Artifact Guide

Last updated: May 16, 2026

This guide defines what should be public for the VitalOS beta and what should remain private. The goal is to make the product understandable and trustworthy without exposing personal health data, security details, or unfinished claims.

## Public Now

| Artifact | Why it should be public | Location |
| --- | --- | --- |
| Product overview | Explains what VitalOS is, who it is for, how to use it, and why it exists. | [`product/`](./product/) |
| Privacy policy | Apple requires clear disclosure of data collection, use, and sharing. Health and fitness data is especially sensitive. | [`privacy/`](./privacy/) |
| Support page | Gives beta users a safe reporting path and warns them not to post health data publicly. | [`support/`](./support/) |
| Score algorithm | Explains the current beta scoring ingredients, weights, confidence, and limits. | [`algorithm/`](./algorithm/), [`SCORE_ALGORITHM.md`](./SCORE_ALGORITHM.md) |
| Transparency notes | States non-medical posture, known limits, missing-data behavior, local-first posture, and claim boundaries. | [`TRANSPARENCY.md`](./TRANSPARENCY.md) |
| Security policy | Gives private reporting instructions for vulnerabilities or data exposure concerns. | [`SECURITY.md`](./SECURITY.md) |
| Contribution and issue rules | Allows public feedback while protecting health data and private beta details. | [`CONTRIBUTING.md`](./CONTRIBUTING.md), [issue template](./.github/ISSUE_TEMPLATE/beta-feedback.yml) |
| Visual diagrams | Helps visitors understand the product and score pipeline without showing real user data. | [`assets/`](./assets/) |

## Keep Private

- Raw Apple Health / HealthKit samples.
- QA exports unless sent through an agreed private support channel.
- Screenshots containing identifiable health data, location, device identifiers, emails, or TestFlight information.
- TestFlight invite links, beta participant lists, and private feedback threads.
- API keys, secrets, signing certificates, provisioning profiles, and build credentials.
- Internal crash logs or debug logs that include health samples or device identifiers.
- Unreleased roadmap claims that sound like medical, diagnostic, treatment, or guaranteed performance promises.
- Security implementation details that would make exploitation easier.

## Later Public Artifacts

Add these only when the underlying product behavior exists and can be described accurately:

- App Store listing, screenshots, privacy nutrition label summary, and TestFlight public beta instructions.
- Changelog with build numbers and notable scoring changes.
- Validation notes showing how scores were tested against fixtures and expected HealthKit edge cases.
- Data deletion instructions once the in-app deletion flow is available.
- Third-party SDK list if analytics, crash reporting, backend sync, subscriptions, or AI features are added.
- Accessibility notes once the app UI has been audited.

## Research Basis

This artifact set is based on:

- [GitHub README guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes): public repositories should explain what the project does, why it is useful, how to get started, where to get help, and who maintains it.
- [GitHub community profile guidance](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/about-community-profiles-for-public-repositories): public repositories benefit from contribution rules, issue templates, security policy, license posture, and support resources.
- [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/): apps must clearly disclose what data is collected, how it is collected, and how it is used.
- [Apple HealthKit privacy guidance](https://developer.apple.com/documentation/healthkit/protecting_user_privacy): health and fitness data is sensitive, must not be used for advertising or marketing data mining, and specific health data collection should be disclosed.
- [Apple App Privacy Details guidance](https://developer.apple.com/app-store/app-privacy-details/): app privacy answers must remain accurate and up to date, and on-device-only data is treated differently from data transmitted off device.
- [FTC Health Products Compliance Guidance](https://www.ftc.gov/business-guidance/resources/health-products-compliance-guidance): health-related product claims should be truthful, not misleading, and supported by adequate evidence; public copy should avoid implied clinical claims that the beta cannot substantiate.

## Public Copy Rules

- Say "wellness estimate" instead of "diagnosis" or "medical assessment."
- Say "may indicate" instead of "proves."
- Say "confidence is low" when data is incomplete instead of hiding uncertainty.
- Avoid guarantees about recovery, performance, sleep, health outcomes, or disease risk.
- Keep algorithm explanations clear enough for users, but update them whenever scoring behavior changes.
