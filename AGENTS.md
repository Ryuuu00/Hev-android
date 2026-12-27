# Agent Guidelines: Hev-android

Repository for the Android mobile application of the Hev ecosystem.

## Responsibilities & Scope
- Develop and maintain the Android client application, UI components, background services, and offline storage.
- Interface with backend services provided by `Hev-api`.

## Key Specifications & Standards
- Refer to `Hev-specs` for specifications:
  - [business-logic-v1.0.md](file:///c:/Users/leeze/OneDrive/Desktop/Hev-ecosystem/Hev-specs/analysis/business-logic-v1.0.md) for feature requirements and user permissions.
  - [git-guidelines.md](file:///c:/Users/leeze/OneDrive/Desktop/Hev-ecosystem/Hev-specs/development/git-guidelines.md) for commit and versioning standards.
- Architecture & Best Practices:
  - Modern Android development (Kotlin, Jetpack Compose / Jetpack Architecture Components).
  - Secure local storage, privacy compliance, and proper session handling.
  - Graceful handling of network connectivity and error states.

## Commit Guidelines
- Format: `scope: Imperative summary`
- Imperative summary: sentence case, no trailing period, 50 characters or fewer.
- Preferred scopes:
  - `Hev-android/<feature>:` (e.g., `Hev-android/auth:`, `Hev-android/sync:`)
  - Cross-feature Android changes: `Hev-android:`
- Rule: Do NOT credit AI agents as author or co-author of commits, tags, releases, or PRs.

## Versioning & Branching
- Branching workflow: `main` (development & unit tests) -> `beta` (QA / device testing) -> `release` (independent release candidate testing) -> production.
- Release tag format: `ALZ.0X.Y.00Z` (where `0X` = major, `Y` = maintenance/minor, `00Z` = weekly build increment).

