# Oware World V5 — outstanding advertising consent limitation

Recorded 5 December 2026 with the pre-release privacy policy. This is a correction required before live advertising is enabled. It does not enable live advertising, change V4, or change Supabase.

## Limitation

The current V5 implementation requests a non-personalised advert when a fresh User Messaging Platform result has status `OBTAINED` or `NOT_REQUIRED` and `canRequestAds` is true. It does not read the individual purpose choices inside Google’s message.

If a player refuses only some purposes and Google still returns `OBTAINED` with `canRequestAds` true, the app can still request a non-personalised Shop banner or rewarded advert.

A result that is unknown, still required, missing, or has `canRequestAds` false does not request an advert.

## Required before live advertising

Correct this gate so a partial refusal cannot request an advert, including a non-personalised advert, and verify that correction on a device before `LIVE_ADS_ENABLED` is turned on.

The Google Play target-audience declaration remains 13+. That declaration is not approval of V5 advertising eligibility. Advertising eligibility is a separate outstanding review. The implemented rule until that review is approved is 18 or older only.
