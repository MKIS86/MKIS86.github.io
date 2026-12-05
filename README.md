# cognisecadvisory.com — static deployment mirror

Built output of the CogniSec Advisory website, published via GitHub Pages.

- **Source of truth:** private repo `MKIS86/cognisec-advisory` (this repo holds build output only).
- **Build:** `npm ci && npm run build` → Next.js static export (`output: 'export'`) → `out/`.
- **Why Pages:** interim host while the Azure subscription behind the original
  Azure Static Web Apps deployment is reactivated.

## Known limitations vs. the Azure Static Web Apps deployment

- The `api/lead` managed function is **not** available, so contact, newsletter
  and careers form submissions do not work here.
- Security headers from `staticwebapp.config.json` (CSP, HSTS, X-Frame-Options)
  are **not** applied — GitHub Pages cannot set custom response headers.
