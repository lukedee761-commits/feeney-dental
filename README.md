# Ronan Feeney Dental Surgery — Demo Homepage

Demo website built to pitch web design services to **Ronan Feeney Dental Surgery**, 4 Leinster Crescent, Old Dublin Road, Carlow, R93 N239.

- **Live demo:** https://feeney-dental.vercel.app
- **Status:** UNAPPROVED DEMO — `noindex` meta + `robots.txt Disallow: /` are ON deliberately. Remove both only when the practice approves a real launch.
- **Local preview:** `powershell -ExecutionPolicy Bypass -File serve.ps1` → http://localhost:8085

## Verified facts used (public sources, July 2026)
| Fact | Source |
|---|---|
| Address 4 Leinster Crescent, Old Dublin Road, Carlow, R93 N239 | Golden Pages |
| Phone (059) 916 4089 | Golden Pages |
| Email ronan.feeney@yahoo.ie | bizireland.com (verified July 2026) |
| Facebook page exists (patient recommendations) | facebook.com/p/Ronan-Feeney-Dental-Surgery-100067438941606 |
| General dentist practice | Golden Pages category |

## To confirm with the client before launch
- Opening hours — a directory (opening-hours-ireland.com) shows Tue/Thu/Fri 09:15–18:00 but this is UNVERIFIED, so hours were omitted from the demo
- Exact treatment list (generic dentistry shown, with on-page "to be confirmed" note)
- "Recommended by patients" wording — links to their own Facebook page; no review text copied (22 recommendations visible on WhoDoYou/Facebook as of July 2026)
- Real photography, team details, established date

## Launch checklist
1. Client approves content and supplies corrections/photos.
2. Remove `<meta name="robots" content="noindex, nofollow">` from index.html.
3. Replace robots.txt with one that allows crawling + add sitemap.
4. Point their domain at Vercel; update canonical/og URLs.
