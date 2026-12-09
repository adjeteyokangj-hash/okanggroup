# Oware World V5 — outstanding advertising consent limitation

Recorded 5 December 2026 with the pre-release privacy policy. This is a correction required before live advertising is enabled. It does not enable live advertising, change V4, or change Supabase.

## Limitation

The current V5 implementation requests a non-personalised advert when a fresh User Messaging Platform result has status `OBTAINED` or `NOT_REQUIRED` and `canRequestAds` is true. It does not read the individual purpose choices inside Google’s message.

If a player refuses only some purposes and Google still returns `OBTAINED` with `canRequestAds` true, the app can still request a non-personalised Shop banner or rewarded advert.

A result that is unknown, still required, missing, or has `canRequestAds` false does not request an advert.

## Required before live advertising

The source gate was corrected on 5 December 2026. `OBTAINED` plus `canRequestAds` is no longer enough. Every disclosed TCF purpose bit must be granted, and Google must be granted as TCF vendor 755 or as additional-consent id 755. A US privacy-string sale opt-out also blocks the request. A missing, partial, or withdrawn result does not request an advert, including a non-personalised advert. Legitimate-interest bits are not treated as consent.

Two version-code 5 bundles exist. `Builds\2026-12-05-Oware-World-1.0.4-vc5.aab` was signed before this correction and still has the limitation above. `Builds\2026-12-05-Oware-World-1.0.4-vc5-advertising-final.aab` contains the corrected gate, including the on-device consent reader. Do not upload both files: they share version code 5. Verify the final bundle on a device, and publish the prepared privacy-policy amendment, before `LIVE_ADS_ENABLED` is turned on.

The Google Play target-audience declaration remains 13+. That declaration is not approval of V5 advertising eligibility. Advertising eligibility is a separate outstanding review. The implemented rule until that review is approved is 18 or older only.
