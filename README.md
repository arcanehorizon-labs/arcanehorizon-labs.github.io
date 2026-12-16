# Arcane Horizon Labs website

Static HTML/CSS, no external scripts, site-added cookies, trackers, forms, paid dependencies or automatic deployment workflow. Hosting provider processing is separate from game policies.

## Routes

- `/` studio homepage
- `/app-ads.txt` studio-wide AdMob declaration (owner-supplied)
- `/nullstep/privacy.html` NULL STEP v1.5
- `/orbitsalvager/privacy.html` Orbit Salvager v1.0
- `/support/` and `/privacy/`

## Policy provenance and publication gates

- NULL STEP v1.5: [source policy](https://github.com/arcanehorizon-labs/NullStep/blob/a766d1fe1f526bf81857b8fcf9f20f0c1c371337/docs/store/PRIVACY_POLICY.md) (source ref `a766d1fe1f526bf81857b8fcf9f20f0c1c371337`).
- Orbit Salvager v1.0: [source policy](https://github.com/arcanehorizon-labs/OrbitSalvager/blob/9f3e27813a036ebe81cf6bf9921110fa55896088/docs/store/PRIVACY_POLICY.md) (source ref `9f3e27813a036ebe81cf6bf9921110fa55896088`).

Orbit Salvager's source policy contains a placeholder; used the studio address from the NULL STEP policy, subject to owner confirming it is monitored. Internal publication instructions removed from rendered Orbit policy. Preserve version scope; do not claim these policies cover later monetized releases. Verify exact currently distributed artifacts and applicable policies before assigning Play privacy URLs, particularly Orbit Salvager (source policy only covers 1.0). NULL STEP MON-13 must update policy before monetized distribution. No other game privacy policies migrated by this change.

## Owner-approved deployment only

1. Review policies, contact and AdMob declaration. Preview static files locally (open index.html).
2. Approve and squash merge PR. No direct main commits.
3. In Settings > Pages, select Deploy from a branch, main, /(root). Do not enable Pages before approval.
4. Verify HTTPS routes, status 200, content and plain-text app-ads.txt at https://arcanehorizon-labs.github.io/app-ads.txt .
5. In Play Console add https://arcanehorizon-labs.github.io/ as developer website for applicable games, and applicable verified version privacy URL under App content. Submit changes only with owner approval.
6. Once public listing reflects website, click AdMob Check for updates. Actual verification is external; do not mark PASS before console confirmation.

No paid tiers, domain, credentials, or automatic publishing. Existing game releases unaffected.
