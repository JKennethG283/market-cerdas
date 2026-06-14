# ASX Announcement Source Decision

Issue: #21

## Decision

Selected source for the live ingestion spike: licensed ASX ComNews file delivery, mirrored into a local directory configured with `ASX_COMNEWS_DIR`.

Production dependency remains gated on ASX Information Services licensing and account setup. Until the licensed feed is available, live mode fails clearly and fixture mode remains the supported demo path.

## Candidate Options

| Source | Licensing | Reliability | Data shape | Timestamp quality | PDF access | Cost | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ASX ComNews | Official ASX Information Services product; requires subscription and terms approval. | Best fit: official, complete ASX-listed announcement feed. | PDF plus ASCII header metadata. The manual defines fields for report classification, release date/time, ASX code, sensitivity, headline, and announcement number. | Strong: release date and release time are first-party feed fields. | Strong: each announcement is supplied as a PDF, paired one-to-one with a header file. | Paid ASX product. | Selected for spike. |
| ASX ComNews Direct | Official ASX product delivered through ASX Online web front-end. | Official source, but more analyst/search oriented than automated ingestion. | Searchable by company, announcement type/sub-type, and date range. | Good, assuming access exposes release metadata. | Good through ASX Online UI. | Paid ASX product. | Consider for manual review or back-office workflow, not first ingestion implementation. |
| ASX public website announcement search | Public ASX website. Commercial use requires ASX authority, and the terms prohibit spiders/screen scrapers/robots without permission. | Useful for manual lookup; not suitable as an automated foundation without explicit ASX approval. | HTML/search results rather than a stable licensed feed contract. | Site terms note market announcement headlines may not be available promptly or at all. | PDF links are available for manual use. | Free for private/personal use; commercial use needs permission. | Rejected for this slice. |
| Licensed third-party/vendor feed | Depends on vendor contract and redistribution rights. | Can be strong if backed by ASX ComNews or an approved vendor channel. | Usually API-friendly, but transformed by vendor. | Depends on vendor; must verify first-party release time preservation. | Depends on vendor. | Paid/vendor-specific. | Acceptable later if legal approves the vendor and field mapping. |
| Official macro feeds and free market-news APIs | RBA feeds are public official releases; API terms vary by provider. | Useful for broad macro/market context, not complete ASX company announcements. | RSS/JSON. | Good for official macro feeds; varies by API. | Usually links to source articles, not ASX announcement PDFs. | Free tiers available. | Implemented as `npm run sentiment:free` for prototype market context. |
| Social/forum/arbitrary website scraping | No reliable redistribution rights for ASX announcements. | Incomplete and noisy. | Uncontrolled. | Unreliable. | Unreliable. | Variable. | Rejected. |

## Implementation Notes

The spike implements `AsxComNewsFileFetcher` behind the existing `SourceFetcher` interface. It reads the licensed ComNews delivery mirror, parses `*.TXT` header files, attaches the paired `*.PDF` bytes when present, and emits `NormalizedSourceItem` records compatible with the existing normalization, clustering, and worker pipeline.

Required runtime configuration:

- `ASX_COMNEWS_DIR`: path to the licensed ComNews file mirror.
- `ASX_COMNEWS_PUBLIC_PDF_BASE_URL`: optional base URL used when the paired PDFs are mirrored somewhere the app can link to.

Live mode behavior:

- Without `GEMINI_API_KEY` or `GOOGLE_API_KEY`, live mode keeps the existing fixture fallback.
- With a Gemini key but no `ASX_COMNEWS_DIR`, live mode exits with a clear configuration error.
- Fixture mode does not depend on the live source and continues to work.

## Sources Checked

- ASX Company News: https://www.asx.com.au/connectivity-and-data/information-services/company-news
- ASX Information Services Rules, News, Delivery and Support: https://asxonline.com/public/landing-pages/asx-market-information/rules--news--delivery-and-support.html
- ASX ComNews Manual: https://www.asxonline.com/content/dam/asxonline/public/documents/asx-comnews-manual.pdf
- ASX Terms of Use: https://www.asx.com.au/legals/terms-of-use
