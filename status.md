# Website status — 2026-12-16

- WEB-01: homepage, shared stylesheet, two game pages, support and privacy hub implemented.
- WEB-02: exact owner-provided app-ads.txt prepared.
- WEB-03: version-scoped policies migrated; Orbit v1.0 contact placeholder replaced with shared studio contact pending confirmation.
- WEB-04: GitHub blob write restored; draft PR candidate. Owner review, merge, Pages deployment and Play Console changes pending.
- WEB-05: AdMob verification BLOCKED until public website and listing are configured.

Prepared ZIP SHA-256: 5fe75f30a3f80b0a0692a29759551d9ff4f7774cdf7a82fded2f8f2188e84595.
Static verification PASS on prepared package: seven HTML pages, 68 internal relative references and fragment targets, exact declaration bytes, no scripts/forms/iframes, no unresolved contact placeholder.
Browser verification BLOCKED by environment administrator navigation restriction. Device visual review, external links, live HTTPS and AdMob NOT TESTED. No production publication authorized.

## Owner acceptance — 2026-12-16

Owner reported cloning and visually reviewing the website successfully, and explicitly approved squash merge of PR #1 into main. Reviewed candidate: 82baa95303768215ffdcb836f35c678053c53f9f. Manual visual review: PASS (owner-reported); independent automated browser check remains BLOCKED and physical-device review remains NOT TESTED. Only this acceptance record changes the reviewed candidate. Merge authorization is not deployment authorization. Preserve all pending privacy gates: confirm monitored studio mailbox; review Orbit Salvager v1.0 policy against the currently distributed release; update NULL STEP policy under MON-13 before monetized distribution. Live HTTPS/app-ads.txt and AdMob verification remain pending. No monetization activation or Play Console change authorized.

## 20 December 2026 | WEB-MON-06

Draft only. Reviewed against NullStep PR #18 at c8eb352e6257a5309d7b58ad6e32d54340562af1 and StudioServices PR #4 at 833b19aa51c65bf76140065b78d1b3f00d67b5e5. Covers version 1.6 code 8, optional adult configuration fetch, separate consent, installation sync and deletion requests, stored crash reports, non-personalized advertising, and owner-reported published regional privacy messages. Current 1.5 policy remains in place.

Static checks passed for relative link targets, page anchors, viewport and no embedded scripts or forms. Mobile visual review, public HTTPS and seller verification, SDK runtime acceptance and final effective date are open. Keep this PR unpublished until owner approval.
