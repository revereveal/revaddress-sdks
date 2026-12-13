# RevAddress USPS v3 SDKs

[![RevAddress API Status](https://api.revaddress.com/api/badge/status.svg)](https://revaddress.com/status/)
[![DOT NAD Rooftop Coverage](https://api.revaddress.com/api/badge/nad-coverage.svg)](https://revaddress.com/data/)
[![USPS v3 Lane](https://api.revaddress.com/api/badge/usps-v3.svg)](https://revaddress.com/pricing/)

Idiomatic client SDKs for the modern **USPS v3 REST API** — Python, Node.js, and PHP — plus the shared OpenAPI contract they implement. One history-preserving monorepo, one release surface.

> These SDKs replace the dead USPS Web Tools wrappers (410 Gone since Web Tools shut down 2026-01-25). Same shape, new v3 OAuth + token-refresh plumbing. MIT-licensed.

| SDK | Package | Install | Source |
|-----|---------|---------|--------|
| **Python** | [`usps-v3`](https://pypi.org/project/usps-v3/) · PyPI | `pip install usps-v3` | [`packages/python`](packages/python) |
| **Node.js / TS** | [`usps-v3`](https://www.npmjs.com/package/usps-v3) · npm | `npm install usps-v3` | [`packages/node`](packages/node) |
| **PHP** | [`revaddress/usps-v3-php`](https://packagist.org/packages/revaddress/usps-v3-php) · Packagist | `composer require revaddress/usps-v3-php` | [`packages/php`](packages/php) |

## The shared contract

All three SDKs implement the same surface — the **RevAddress USPS v3 API** — captured in [`spec/openapi.yaml`](spec/openapi.yaml). Endpoints span address validation, city/state lookup, batch, rates, international prices, labels (+ download / void), tracking, pickup, locations, and service standards. See [`spec/`](spec/) and [`spec/SOURCE.md`](spec/SOURCE.md) for the contract origin and the per-package publish architecture.

## Layout

```
packages/python/   usps-v3  (PyPI)     — httpx, 9 modules, 67 tests
packages/node/     usps-v3  (npm)      — zero-dep, TypeScript-first, 12 modules, 58 tests
packages/php/      revaddress/usps-v3-php (Packagist) — zero-dep, PSR-4, 59 tests
spec/              OpenAPI contract + raw USPS fragments
```

Each package keeps its own README, tests, CI leg, and independent version (tag prefixes `py-v*` / `node-v*` / `php-v*`).

## Hosted API, Postman & Bruno Collections & AI Reference

[RevAddress](https://revaddress.com) handles USPS v3 OAuth, rate limits, and token refresh — plus DOT NAD rooftop geocoding, FEMA flood/wildfire property risk, 2026 legislative & school districts, Signed SHA-256 Decision Packets, and USITC 10-digit HS/HTS landed cost.

- **Free API key (500 monthly credits, no card):** https://revaddress.com/signup/
- **Pricing (free tier, prepaid Pay-As-You-Go credit blocks from $10, monthly API plans, CSV/Excel file runs):** https://revaddress.com/pricing/
- **OpenAPI 3.0.3 Spec & Interactive Explorer:** https://revaddress.com/openapi.yaml · https://revaddress.com/docs/openapi/
- **Postman & Bruno Collections (118 requests, zero cloud lock-in):**
  - Postman v2.1: https://revaddress.com/postman-collection.json
  - Bruno JSON: https://revaddress.com/bruno-collection.json (open Bruno Desktop → **Import Collection → Bruno Collection JSON** to run all 118 requests locally with zero account creation)
- **Terminal Quickstart:** `curl -sL https://api.revaddress.com/quickstart`
- **LLM / Coding-Agent Reference (`llms.txt` & `llms-full.txt`):** https://revaddress.com/llms.txt · https://revaddress.com/llms-full.txt
- **Technical Guides:**
  - [Fix USPS v3 `app_not_approved` & "Shipping Suite 0" Errors](https://revaddress.com/blog/usps-v3-app-not-approved-and-shipping-suite-0-fix/)
  - [Rooftop Geocoding vs Street Interpolation](https://revaddress.com/blog/rooftop-geocoding-vs-street-interpolation/)
  - [Permit System Address Migration Guide](https://revaddress.com/blog/permit-system-address-migration-guide/)
  - [FEMA Flood Zone & Wildfire Risk by Address API](https://revaddress.com/blog/fema-flood-zone-and-wildfire-risk-by-address-api/)
  - [Signed SHA-256 Decision Packets Compliance API](https://revaddress.com/blog/signed-sha256-decision-packets-compliance-api/)
  - [USPS International Landed Cost & 3D Box Sizer API](https://revaddress.com/blog/usps-international-landed-cost-and-box-sizer-api/)

## License

MIT — see [LICENSE](LICENSE). Consolidated from three separate repos (history preserved via subtree merge, 2026-07-01).
