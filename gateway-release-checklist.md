# Gateway release controls

- Accepted HTML blob: 16e8ea796dfa9a003154ffe968dd0778cbf2e865.
- Primary URL: https://tracescout-site.onrender.com/rural-canada/index.html
- Secondary URL: https://landing-page-nl8s.onrender.com/tracescout-site/rural-canada/index.html
- Both services auto-deploy main. Treat merge as public release on both surfaces.
- Before merge: verify applicable contractual and legal requirements, exact diff and rollback commit; no unrelated changes.
- After merge: verify both HTTPS endpoints, exact content, noindex, no active collection, existing homepage availability; revert the isolated merge if any check fails.
- Do not publish this checklist: remove it from release diff before merge. Prefer cherry-picking only the accepted HTML commit into the release branch.
