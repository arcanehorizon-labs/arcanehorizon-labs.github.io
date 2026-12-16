# Issues log

## WEB-01 — AdMob ownership verification failed
Observed: NULL STEP added to AdMob but app-ads.txt verification failed; owner reported no developer website.
Root cause: no confirmed developer site serving the account's authorized declaration. Exact crawler result not independently verified.
Fix candidate: shared GitHub Pages site with owner-provided root app-ads.txt.
Prevention: validate public endpoint and Play listing website after approved deployment; reuse declaration for studio games.
Status: BLOCKED on owner approval, live deployment, listing and AdMob recrawl.

## WEB-02 — GitHub connector write denied
Observed: HTTP 403 Resource not accessible by integration when creating a blob; remote main unchanged at 5cd5edfa2fdcdc2ae6589423783d8fcbf12d7106; no feature branch or PR observed after first failed attempt.
Root cause: integration lacked effective write access; specific installation restriction not independently verified.
Fix: owner updated repository access; retry creating exact app-ads.txt blob succeeded (76e7ae4efb4293c04c503334eb7e635ac19a62d8).
Prevention: verify effective connector permissions for new repos before mutation.
Status: resolved for blob write.

## WEB-03 — Browser verification blocked
Observed: headless Chromium navigation rejected by administrator policy for local file and intercepted test URL.
Root cause: execution environment navigation restriction.
Fix: local owner browser review remains required; do not classify as website failure or PASS.
Prevention: keep static and browser results separate.
Status: BLOCKED in current environment.
