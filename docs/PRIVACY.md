# Privacy Policy — Health Leaderboard

_Last updated: 2026-12-21. Draft for a friends-only MVP; review before any public launch._

Health Leaderboard creates sleep and recovery leaderboards for private friend
groups. It reads health data only from the source each member chooses:

- **Apple Health (HealthKit)** on the member's iPhone: sleep, heart rate
  variability, resting heart rate, respiratory rate, and blood oxygen; or
- **WHOOP**, via the official WHOOP API after the member authorizes access
  with scopes `read:recovery`, `read:sleep`, `read:cycles`, and
  `read:profile` (plus `offline` so the backend can refresh access).

## What is stored

Only a daily summary per member (date, source, sleep duration/efficiency,
HRV, resting heart rate, respiratory rate, SpO2, and the computed sleep and
recovery scores) is sent to the group backend so the leaderboard can be
computed. Raw intraday samples stay on the device / with WHOOP. WHOOP access
and refresh tokens are stored server-side only, are never shown to other
members, and are never committed to this public repository.

## What is shared

Daily summaries and scores are visible only to members of the same private
group (joined by invite code). Health data is never sold, never used for
advertising, and never shared with third parties beyond the hosting provider
running the backend.

## Control and deletion

A member can stop syncing at any time by revoking HealthKit permission in
iOS Settings or revoking the app in their WHOOP account, and can ask the
group admin to delete their stored summaries and tokens. Deleting the
backend database deletes all stored summaries.

## Contact

Questions: lokeshreddy1226@gmail.com

_This is not a medical product and does not diagnose or treat any condition._
