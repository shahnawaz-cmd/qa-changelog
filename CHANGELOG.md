# 📋 QA Production Changelog & Verification Logs

This document tracks all QA-verified defect fixes, enhancements, and production release sign-offs across **Classic Decoder (CD)**, **CWA MVP**, **DVH**, **SCC**, **KOD (Dodge)**, **Toyota**, **VHREU**, **IVR**, **MVL**, **VDB**, and **VNCA**.

---

### **January 2027**
* **Jan 01, 2027** — DVH: Localization and funnel verified across 8 locales (sitemap audit, homepage to checkout, sticker funnel, mobile check) [[V2-6110](https://empirepixel.atlassian.net/browse/V2-6110)].

### **December 2026**
* **Dec 30, 2026** — WSL: Migrated WSL to Next.js [[V2-5981](https://empirepixel.atlassian.net/browse/V2-5981)].
* **Dec 30, 2026** — Classic Decoder: Updated classic decoding flow [[V2-6137](https://empirepixel.atlassian.net/browse/V2-6137)].
* **Dec 30, 2026** — All sites: Subscription-based preview pages (x2) and members area logic [[V2-6105](https://empirepixel.atlassian.net/browse/V2-6105)].
* **Dec 23, 2026** — Production: Auction Report API optimization verified on 999 VINs (233 previously failing VINs now return records; 12 timeouts to retry; concurrent VIN payload mismatch flagged for follow-up) (QA Passed) [[V2-6110](https://empirepixel.atlassian.net/browse/V2-6110)].
* **Dec 23, 2026** — CWA MVP & Multi-platform: Owner Manual upsell on preview and checkout, and new live chat integration [[V2-6132](https://empirepixel.atlassian.net/browse/V2-6132)].
* **Dec 22, 2026** — All sites: Stripe webhook verification on DEV (report, window sticker, combo, sticker + History Report upsell, UVC and UWS subscriptions; streaming and non-streaming flows; payment events and metadata checked) (DEV QA Passed) [[V2-6110](https://empirepixel.atlassian.net/browse/V2-6110)].
* **Dec 21, 2026** — All sites: Checkout 2 with updated UI and context-specific Report / Window Sticker upsells based on the preview flow [[V2-5902](https://empirepixel.atlassian.net/browse/V2-5902)].
* **Dec 21, 2026** — All sites: Checkout flow changes now go live without rebuild or Cloudflare purge (streaming to non-streaming build structure change) [[V2-6005](https://empirepixel.atlassian.net/browse/V2-6005)].
* **Dec 21, 2026** — All sites: Cache invalidation improvements with Payload admin cache-clear screen [[V2-6004](https://empirepixel.atlassian.net/browse/V2-6004)].
* **Dec 21, 2026** — CD: Market value update [[V2-5985](https://empirepixel.atlassian.net/browse/V2-5985)].
* **Dec 18, 2026** — VDB: Added translation for iframes [[V2-6016](https://empirepixel.atlassian.net/browse/V2-6016)].
* **Dec 17, 2026** — All sites: Member area migrated from Theme 1 to Theme V2 and Garage rebuilt for both; report and sticker generation working [[V2-6110](https://empirepixel.atlassian.net/browse/V2-6110)].
* **Dec 17, 2026** — All sites: Admin pricing issue with coupon traced to the non-streaming flow; MVL moved to the non-streaming configuration and is stable [[V2-6110](https://empirepixel.atlassian.net/browse/V2-6110)].
* **Dec 17, 2026** — SCC: In App Purchase [[V2-6065](https://empirepixel.atlassian.net/browse/V2-6065)].
* **Dec 16, 2026** — All sites: Client IP fix verified; orders now pass the client IP (not the server IP) for supported and unsupported currencies (PROD CIT Passed) [[V2-6110](https://empirepixel.atlassian.net/browse/V2-6110)].
* **Dec 16, 2026** — CWA: Updated member area specs [[V2-5801](https://empirepixel.atlassian.net/browse/V2-5801)].
* **Dec 14, 2026** — All sites: Pricing updated on vinnumber.ca/pricing in CAD (Personal Platinum VN10 C$100, VNYRS subscription removed; Dealer reports VND10 C$110, VND25 C$225, VND50 C$400, VND100 C$700; Dealer stickers VNSD10 C$140, VNSD25 C$280, VNSD50 C$500, VNSD100 C$860) [[V2-6110](https://empirepixel.atlassian.net/browse/V2-6110)].
* **Dec 08, 2026** — CNV: Migrated ConsultaDeVIN.com (288 URLs, Spanish default, Payload CMS, streaming preview, checkout & pricing) to Next.js (DEV & PROD CIT Passed) [[V2-6007](https://empirepixel.atlassian.net/browse/V2-6007)].
* **Dec 08, 2026** — Resolved production issues (VIN decode delay/navigation performance & classic flow mapped data after YMM update) [[V2-5903](https://empirepixel.atlassian.net/browse/V2-5903)].
* **Dec 03, 2026** — All MPs (VHREU): Added IP/geo locale detection language suggestion bar for translations (DEV QA Passed) [[V2-6009](https://empirepixel.atlassian.net/browse/V2-6009)].

---

### **November 2026**
* **Nov 27, 2026** — SCC: Migrated SmartCarCheck.uk (228 routes, member area, preview, checkout & Payload CMS) to Next.js and released to production (DEV CIT Passed) [[V2-6015](https://empirepixel.atlassian.net/browse/V2-6015)].
* **Nov 24, 2026** — Classic Decoder: Resolved all 8 reported members/site JS errors (0 console errors across routes; DEV & PROD CIT Passed) [[V2-5964](https://empirepixel.atlassian.net/browse/V2-5964)].
* **Nov 24, 2026** — Classic Decoder: Streaming QA feedback fixes [[V2-5899](https://empirepixel.atlassian.net/browse/V2-5899)].
* **Nov 24, 2026** — PremiumVIN: Migrated to Next.js [[V2-6006](https://empirepixel.atlassian.net/browse/V2-6006)].
* **Nov 16, 2026** — Changed maintenance dataset from Firestone to Edmunds [[V2-5947](https://empirepixel.atlassian.net/browse/V2-5947)].
* **Nov 16, 2026** — Classic Decoder: Fixed incorrect VIN dropdown on preview page [[V2-5962](https://empirepixel.atlassian.net/browse/V2-5962)].
* **Nov 13, 2026** — Classic Decoder: Updates from Sergey (Sprint 101) [[V2-5900](https://empirepixel.atlassian.net/browse/V2-5900)].
* **Nov 11, 2026** — KOD: Deployed 14 KODs (ferrariwindowsticker.com, landroverwindowsticker.com, bentleywindowsticker.com, nissanwindowsticker.com, lamborghiniwindowsticker.com, astonmartinwindowsticker.com, harleydavidsonwindowsticker.com, mazdawindowsticker.com, genesiswindowsticker.com, rollsroycewindowsticker.com, rangeroverwindowsticker.com, jaguarwindowsticker.com, teslawindowstickers.com) [[V2-5961](https://empirepixel.atlassian.net/browse/V2-5961)].
* **Nov 11, 2026** — Cardatabases: Updates from Sergey [[V2-5973](https://empirepixel.atlassian.net/browse/V2-5973)].
* **Nov 11, 2026** — Cardatabases: Migrated to Payload CMS [[V2-5949](https://empirepixel.atlassian.net/browse/V2-5949)].
* **Nov 11, 2026** — Classic Decoder: Preview page design & streaming flow integration with checkout [[V2-5898](https://empirepixel.atlassian.net/browse/V2-5898)].
* **Nov 11, 2026** — Translation: Deep review, analysis, and defect fixes [[V2-5905](https://empirepixel.atlassian.net/browse/V2-5905)].
* **Nov 11, 2026** — SCC: Integrated new preview page & streaming flow [[V2-5894](https://empirepixel.atlassian.net/browse/V2-5894)].
* **Nov 10, 2026** — SCC: Removed basic credit purchase flow from members area, keeping generation only [[V2-5919](https://empirepixel.atlassian.net/browse/V2-5919)].
* **Nov 09, 2026** — VNCA: Updated meta title and description for translated pages [[V2-5968](https://empirepixel.atlassian.net/browse/V2-5968)].
* **Nov 06, 2026** — VDB: Migrated to Next.js with Payload in new codebase [[V2-5959](https://empirepixel.atlassian.net/browse/V2-5959)].
* **Nov 06, 2026** — KOD: Enabled translations for KOD sites [[V2-5917](https://empirepixel.atlassian.net/browse/V2-5917)].
* **Nov 06, 2026** — Streaming Preview Page: Added reviews and moved email/phone collection inline [[V2-5895](https://empirepixel.atlassian.net/browse/V2-5895)].
* **Nov 06, 2026** — Streaming Preview Page: Lookup form fixes [[V2-5896](https://empirepixel.atlassian.net/browse/V2-5896)].
* **Nov 04, 2026** — Panther: Supplemented missing features data [[V2-5888](https://empirepixel.atlassian.net/browse/V2-5888)].
* **Nov 04, 2026** — VSR: Web & Payload updates [[V2-5733](https://empirepixel.atlassian.net/browse/V2-5733)].
* **Nov 03, 2026** — Streaming Preview Page: Handled missing VIN & pricing display cases [[V2-5897](https://empirepixel.atlassian.net/browse/V2-5897)].
* **Nov 02, 2026** — Classic Decoder: Research pages UI & SEO feedback updates [[V2-5907](https://empirepixel.atlassian.net/browse/V2-5907)].

---

### **October 2026**
* **Oct 30, 2026** — RepairPal: Data preprocess, format & upload to DB [[V2-5950](https://empirepixel.atlassian.net/browse/V2-5950)].
* **Oct 30, 2026** — DVH: App release [[V2-5914](https://empirepixel.atlassian.net/browse/V2-5914)].
* **Oct 29, 2026** — CNV: App release [[V2-5915](https://empirepixel.atlassian.net/browse/V2-5915)].
* **Oct 29, 2026** — KOD: Completed QA fixes for 13 migrated sites [[V2-5909](https://empirepixel.atlassian.net/browse/V2-5909)].
* **Oct 29, 2026** — KOD: Migrated 13 pending sites [[V2-5908](https://empirepixel.atlassian.net/browse/V2-5908)].
* **Oct 27, 2026** — SCC: App release (payment library update & bug fixes) [[V2-5916](https://empirepixel.atlassian.net/browse/V2-5916)].
* **Oct 20, 2026** — DataFast setup for main properties [[V2-5951](https://empirepixel.atlassian.net/browse/V2-5951)].
* **Oct 20, 2026** — Updated EV API for additional files collected [[V2-5892](https://empirepixel.atlassian.net/browse/V2-5892)].
* **Oct 20, 2026** — VNCA: Site updates [[V2-5942](https://empirepixel.atlassian.net/browse/V2-5942)].
* **Oct 19, 2026** — Cardatabases (CDB): Added several samples for cars data [[V2-5889](https://empirepixel.atlassian.net/browse/V2-5889)].
* **Oct 16, 2026** — KOD (Alfa Romeo, Chevrolet, Ford by VIN): Migration to new codebase [[V2-5901](https://empirepixel.atlassian.net/browse/V2-5901)].
* **Oct 16, 2026** — CWA MVP: Fixed sticker generate issue for Theme V2 [[V2-5922](https://empirepixel.atlassian.net/browse/V2-5922)].
* **Oct 15, 2026** — KOD (Kia, Lexus, Porsche): Migration to new codebase [[V2-5901](https://empirepixel.atlassian.net/browse/V2-5901)].
* **Oct 13, 2026** — VNCA: Set static CAD price [[VF-14305](https://empirepixel.atlassian.net/browse/VF-14305)].
* **Oct 12, 2026** — Classic Decoder: Year + Year/Make pipeline [[V2-5891](https://empirepixel.atlassian.net/browse/V2-5891)].
* **Oct 10, 2026** — Completed Haynes Data UI redesign across property dashboards [[V2-5681](https://empirepixel.atlassian.net/browse/V2-5681)].
* **Oct 08, 2026** — CWA MVP: Set PayPal as default tab and Stripe as secondary from preview to checkout (currently applied on CNV) [[V2-5941](https://empirepixel.atlassian.net/browse/V2-5941)].
* **Oct 08, 2026** — Completed DVH codebase migration and integration into shared properties repository [[V2-5893](https://empirepixel.atlassian.net/browse/V2-5893)].
* **Oct 08, 2026** — CWA MVP (PV, CNV): Fixed currency not updating on preview page for main domain due to proxy issue (Severity: High; DEV & PROD) [[V2-5858](https://empirepixel.atlassian.net/browse/V2-5858)].
* **Oct 08, 2026** — Fixed coupon desync issue and pending order handling for dual-tab transactions in SCC [[V2-5829](https://empirepixel.atlassian.net/browse/V2-5829)].
* **Oct 07, 2026** — Toyota: Migration to new codebase — verified payload and UI mapping with database [[V2-5754](https://empirepixel.atlassian.net/browse/V2-5754)].
* **Oct 06, 2026** — VDB: Made Engine Oil API publicly accessible with updated documentation [[V2-5703](https://empirepixel.atlassian.net/browse/V2-5703)].
* **Oct 06, 2026** — VDB: Updated sample in license plate API, removed legacy license plate endpoint, and added custom request handling [[V2-5710](https://empirepixel.atlassian.net/browse/V2-5710)].
* **Oct 06, 2026** — Updated popup behavior on preview pages [[V2-5852](https://empirepixel.atlassian.net/browse/V2-5852)].
* **Oct 05, 2026** — VNCA: Deployed French localization and translation updates [[V2-5708](https://empirepixel.atlassian.net/browse/V2-5708)].
* **Oct 05, 2026** — VDB: Integrated CAD version of repairs API in VDB portal [[V2-5849](https://empirepixel.atlassian.net/browse/V2-5849)].
* **Oct 05, 2026** — Fixed UVC Report QR URL.
* **Oct 02, 2026** — VDB: Integrated Fluid Specs API [[V2-5848](https://empirepixel.atlassian.net/browse/V2-5848)].
* **Oct 02, 2026** — Classic Decoder: Implemented SEO strategy updates [[V2-5611](https://empirepixel.atlassian.net/browse/V2-5611)].
* **Oct 01, 2026** — Classic Decoder: Added Car Values (Classic) search by VIN and YMMT [[V2-5313](https://empirepixel.atlassian.net/browse/V2-5313)].
* **Oct 01, 2026** — Classic Decoder: Completed classifieds defect fixes, integration, and deployment verification (DEV) [[V2-5312](https://empirepixel.atlassian.net/browse/V2-5312)].
* **Oct 01, 2026** — KOD (Dodge): Migration to new codebase — verified payload and UI mapping with database [[V2-5754](https://empirepixel.atlassian.net/browse/V2-5754)].

---

### **September 2026**
* **Sept 30, 2026** — KOD (Dodge): Fixed missing coupon banner across sub-pages and restored revisit currency banner [[V2-5709](https://empirepixel.atlassian.net/browse/V2-5709)].
* **Sept 30, 2026** — CNV: Released streaming flow preview page [[V2-5827](https://empirepixel.atlassian.net/browse/V2-5827)].
* **Sept 30, 2026** — Migrated remaining DVH content pages [[V2-5843](https://empirepixel.atlassian.net/browse/V2-5843)].
* **Sept 30, 2026** — Completed DVH blog migration [[V2-5842](https://empirepixel.atlassian.net/browse/V2-5842)].
* **Sept 30, 2026** — Added new upsell images/assets for window sticker and report across all properties (streaming and non-streaming) [[V2-5846](https://empirepixel.atlassian.net/browse/V2-5846)].
* **Sept 30, 2026** — VHREU CVW + Shared properties additional integration [[V2-5731](https://empirepixel.atlassian.net/browse/V2-5731)].
* **Sept 30, 2026** — Classic Decoder: Implemented SEO strategy updates (Sprint 100) [[V2-5730](https://empirepixel.atlassian.net/browse/V2-5730)].
* **Sept 29, 2026** — Fixed checkout primary colors not updating dynamically across properties [[V2-5735](https://empirepixel.atlassian.net/browse/V2-5735)].
* **Sept 29, 2026** — Non-streaming: Fixed country flag display issue across properties [[V2-5736](https://empirepixel.atlassian.net/browse/V2-5736)].
* **Sept 29, 2026** — Fixed preview-analytics failing to record all records [[V2-5798](https://empirepixel.atlassian.net/browse/V2-5798)].
* **Sept 29, 2026** — Fixed VIN mapping error in streaming flow [[V2-5825](https://empirepixel.atlassian.net/browse/V2-5825)].
* **Sept 29, 2026** — Enabled and supplemented Pre-VIN check flow within streaming flow [[V2-5826](https://empirepixel.atlassian.net/browse/V2-5826)].
* **Sept 29, 2026** — Fixed checkout page failure when navigating from pricing page in CWA [[V2-5851](https://empirepixel.atlassian.net/browse/V2-5851)].
* **Sept 29, 2026** — Rolled out AI-generated URL logic across shared properties including DVH and KOD [[V2-5734](https://empirepixel.atlassian.net/browse/V2-5734)].
* **Sept 29, 2026** — Fixed leading space in VIN breaking sticker generation flow (%20 in URL) across all production properties [[V2-5841](https://empirepixel.atlassian.net/browse/V2-5841)].
* **Sept 24, 2026** — VDB: Integrated new Plate Decode API [[V2-5816](https://empirepixel.atlassian.net/browse/V2-5816)].
* **Sept 24, 2026** — VDB: Created Premium History Report [[V2-5702](https://empirepixel.atlassian.net/browse/V2-5702)].
* **Sept 24, 2026** — DVH: Added general database scrape and seed script [[V2-5782](https://empirepixel.atlassian.net/browse/V2-5782)].
* **Sept 24, 2026** — Resolved missing referral (`ref`) attribution on DVH orders across PayPal and Stripe checkouts [[V2-5795](https://empirepixel.atlassian.net/browse/V2-5795)].
* **Sept 23, 2026** — Resolved Apple Pay & Google Pay issues in DVH and shared properties [[V2-5824](https://empirepixel.atlassian.net/browse/V2-5824)].
* **Sept 23, 2026** — Added logic to fetch site settings for default upsell plan selection on preview page [[V2-5815](https://empirepixel.atlassian.net/browse/V2-5815)].
* **Sept 23, 2026** — Updated CTA button hierarchy and visual priority on mobile views across all preview pages (CD, CWA, DVH, SCC) [[V2-5828](https://empirepixel.atlassian.net/browse/V2-5828)].
* **Sept 22, 2026** — Fixed 17-character VIN window sticker generation failover flow break when Forum API fails in Classic Decoder [[V2-5830](https://empirepixel.atlassian.net/browse/V2-5830)].
* **Sept 22, 2026** — Resolved digital wallet modal closing issue for Google Pay & Apple Pay in CD and CWA [[V2-5823](https://empirepixel.atlassian.net/browse/V2-5823)].
* **Sept 21, 2026** — Migrated DVH license plate pages [[V2-5802](https://empirepixel.atlassian.net/browse/V2-5802)].
* **Sept 20, 2026** — DVH: Migrated VIN check state & country pages [[V2-5788](https://empirepixel.atlassian.net/browse/V2-5788)].
* **Sept 20, 2026** — DVH: Built core reusable UI components [[V2-5787](https://empirepixel.atlassian.net/browse/V2-5787)].
* **Sept 18, 2026** — Azure & decoding engine technical support and stability maintenance (Sept 10–18) [[V2-5803](https://empirepixel.atlassian.net/browse/V2-5803)].
* **Sept 18, 2026** — VDB: Investigated and resolved 429 rate limit errors from unjustified VDB API calls across properties [[V2-5807](https://empirepixel.atlassian.net/browse/V2-5807)].
* **Sept 17, 2026** — VDB: Updated email notification subjects generated from code [[V2-5699](https://empirepixel.atlassian.net/browse/V2-5699)].
* **Sept 16, 2026** — Updated payload configuration to allow multiple child nestings and crawl support for header/footer components [[V2-5732](https://empirepixel.atlassian.net/browse/V2-5732)].
* **Sept 10, 2026** — Added 'Add to Garage' button on preview pages with register user prompt flow [[V2-5755](https://empirepixel.atlassian.net/browse/V2-5755)].
* **Sept 10, 2026** — CWA MVP: Fixed streaming flow issues across home page decode, direct URL execution, and member area checkout [[V2-5799](https://empirepixel.atlassian.net/browse/V2-5799)].
* **Sept 10, 2026** — Fixed CWA MVP streaming flow for home page VIN decode, direct URL execution, Add to Garage, and Stripe credit checkout [[V2-5797](https://empirepixel.atlassian.net/browse/V2-5797)].
* **Sept 08, 2026** — Released IVR Next.js service [[V2-5780](https://empirepixel.atlassian.net/browse/V2-5780)].
* **Sept 04, 2026** — Classic Decoder: Added 17-digit VIN support for build sheet and window sticker generation [[V2-5670](https://empirepixel.atlassian.net/browse/V2-5670)].
* **Sept 04, 2026** — Classic Decoder: Added 17-digit VIN decode and report generation in Members Area [[V2-5658](https://empirepixel.atlassian.net/browse/V2-5658)].
* **Sept 04, 2026** — Classic Decoder: Updated US preview page layout and components [[V2-5791](https://empirepixel.atlassian.net/browse/V2-5791)].
* **Sept 04, 2026** — Integrated Cloudflare clear cache API for automated cache purging [[V2-5792](https://empirepixel.atlassian.net/browse/V2-5792)].
* **Sept 04, 2026** — Fixed email cache persistence across preview/checkout and debounced multi-click duplicate requests on Access Records CTA in SCC [[V2-5751](https://empirepixel.atlassian.net/browse/V2-5751)].
* **Sept 03, 2026** — Fixed coupon state persistence, 360px pre-VIN layout overflow, and location-based revisit currency banner in Classic Decoder Web & App [[V2-5752](https://empirepixel.atlassian.net/browse/V2-5752)].
* **Sept 02, 2026** — Fixed empty window sticker issue (missing colors and packages) across production properties [[V2-5656](https://empirepixel.atlassian.net/browse/V2-5656)].
* **Sept 01, 2026** — VDB: Updated Headlights Assembly API [[V2-5705](https://empirepixel.atlassian.net/browse/V2-5705)].
* **Sept 01, 2026** — VDB: Released Maintenance and Repair Estimate APIs in French [[V2-5701](https://empirepixel.atlassian.net/browse/V2-5701)].

---

### **August 2026**
* **Aug 31, 2026** — CWA MVP: Released Members Area V2 with Garage support [[V2-5614](https://empirepixel.atlassian.net/browse/V2-5614)].
* **Aug 31, 2026** — Integrated Decode API for classic VINs [[V2-5533](https://empirepixel.atlassian.net/browse/V2-5533)].
* **Aug 26, 2026** — VHREU & VSR: Completed payload and client isolation with production deployment [[V2-5549](https://empirepixel.atlassian.net/browse/V2-5549)].
* **Aug 26, 2026** — Handled AI-generated URL redirection logic across production properties [[V2-5636](https://empirepixel.atlassian.net/browse/V2-5636)].
* **Aug 26, 2026** — Fixed Help page, request a refund flow, and subscription management issues in Members Area [[V2-5638](https://empirepixel.atlassian.net/browse/V2-5638)].
* **Aug 26, 2026** — Resolved PayPal pending order issue caused by webhook misconfiguration [[V2-5668](https://empirepixel.atlassian.net/browse/V2-5668)].
* **Aug 25, 2026** — DVH: Optimized Core Web Vitals performance and page load metrics [[V2-5644](https://empirepixel.atlassian.net/browse/V2-5644)].
* **Aug 21, 2026** — Classic Decoder: Resolved pending order handling issues [[V2-5575](https://empirepixel.atlassian.net/browse/V2-5575)].
* **Aug 20, 2026** — SCC: Resolved App Store production application defects and store compliance issues [[V2-5675](https://empirepixel.atlassian.net/browse/V2-5675)].
* **Aug 20, 2026** — MVL Blog: Ensured blog is in sync with latest blog updates [[V2-5685](https://empirepixel.atlassian.net/browse/V2-5685)].
* **Aug 20, 2026** — Preview check and review sign-off [[V2-5683](https://empirepixel.atlassian.net/browse/V2-5683)].
* **Aug 20, 2026** — Resolved general production issues across properties [[V2-5737](https://empirepixel.atlassian.net/browse/V2-5737)].
* **Aug 20, 2026** — Configured changelog on all sites to route outside domain [[V2-5738](https://empirepixel.atlassian.net/browse/V2-5738)].
* **Aug 19, 2026** — Fixed preview streaming flow issues across production properties [[V2-5632](https://empirepixel.atlassian.net/browse/V2-5632)].
* **Aug 18, 2026** — Classic Decoder: Implemented SEO strategy updates (Initial Release) [[V2-5611](https://empirepixel.atlassian.net/browse/V2-5611)].
* **Aug 18, 2026** — Fixed homepage redirect HTTP status code across production properties [[V2-5612](https://empirepixel.atlassian.net/browse/V2-5612)].
* **Aug 17, 2026** — Fixed coupon banner display and plan swap logic across production properties [[V2-5664](https://empirepixel.atlassian.net/browse/V2-5664)].
* **Aug 17, 2026** — Shared Properties: Resolved pending order handling across properties [[V2-5575](https://empirepixel.atlassian.net/browse/V2-5575)].
* **Aug 15, 2026** — VNCA: Completed production deployment and post-release verification [[V2-5625](https://empirepixel.atlassian.net/browse/V2-5625)].
* **Aug 11, 2026** — SEO Enhancement: Removed animation effects across production properties [[V2-5639](https://empirepixel.atlassian.net/browse/V2-5639)].
* **Aug 10, 2026** — CWA MVP: Resolved pending order handling issues [[V2-5575](https://empirepixel.atlassian.net/browse/V2-5575)].

---

### **July 2026**
* **Jul 21, 2026** — Handled Checkout API failures with automated retries and dedicated error fallback screens for Next.js properties (Jul 17–21) [[V2-5555](https://empirepixel.atlassian.net/browse/V2-5555)].
* **Jul 17, 2026** — Released preview page & checkout streaming flow across production properties [[V2-5503](https://empirepixel.atlassian.net/browse/V2-5503)].
