# Blog: daily SEO articles

Source lives in `content/blog/<slug>.html` (JSON meta block + body HTML). `tools/blog.py` generates
`blog/<slug>.html`, `blog/index.html`, and the blog blocks in `sitemap.xml` and `llms.txt`.
`content/`, `tools/` and `docs/` are excluded from the deploy (`.vercelignore`). Always commit the generated files.

## Daily workflow (self-check, then publish)
Since 2026-11-18 Kobi does not approve each article. He asked that every fact be checked carefully and that the run approve its own work, then publish.
1. Pick the next topic from the backlog below (or a better one found by keyword research). Skip anything already published (`ls content/blog`).
2. Research the Hebrew search intent: WebSearch for the keyword, look at what ranks, find what is missing there. Optionally use the hofit&goni `seo_meta` / `seo_schema` / `seo_audit` tools.
3. Write `content/blog/<slug>.html`. Latin kebab-case slug. Set `date` and `updated` to the publish day.
4. Self-check before publishing, every time:
   - Every claim about Kobi's work exists on the site (index.html, conferences.html, whatsapp.html, eitan.html) or was said by Kobi in chat. Nothing inferred or embellished.
   - Every external fact (law, platform rule, date) was verified in at least one reliable source this run; anything disputed between sources is left out. Legal topics say they are not legal advice.
   - Every number is either from a source, Kobi, or clearly marked as an illustration ("נניח"), and calculations are re-done.
   - No em dashes or " – ", no banned phrases, Kobi is "מומחה להטמעת דיגיטציה בעסקים", internal links point to existing slugs.
   - `python3 tools/blog.py` succeeds and the page renders on mobile and desktop.
5. Publish: rebuild, commit, push to `main` (production), resubmit the sitemap.
6. Report to Kobi in chat: the daily Google Search status (see `docs/keywords.md`) and the published article (link, keyword, what it covers, anything worth his attention).

## Writing rules
- Practical and genuinely useful: concrete steps, checklists, examples, a small table or calculation where it helps. 1,000 to 1,800 words.
- Hebrew that sounds like Kobi: direct, plain, "אתם" voice. No AI phrasing ("בעולם של היום", "חשוב לציין", "לסיכום,"), no hype, no em dashes.
- One primary keyword in `title`, `h1`, the first paragraph and one `h2`; related keywords used naturally. `description` up to about 155 characters.
- 5 to 8 `<h2 id="...">` sections (the TOC is built from them), plus 2 to 4 FAQ items in meta (they become FAQPage JSON-LD).
- Only real facts about Kobi's work (see `index.html`: the association of about 1,900 members, Eitan CRM, the conference system, his own office). Never invent clients, numbers, quotes or results.
- Link to a relevant service page where it fits (`/conferences`, `/whatsapp`, `/eitan`, `/#method`) and to earlier articles.
- Present Kobi as "מומחה להטמעת דיגיטציה בעסקים". Not as an organizational consultant, and never "licensed".

## Topic backlog (Hebrew keyword in parentheses)
- [x] Weak points in business processes (ייעול תהליכים בעסק): published 2026-10-27 as business-process-weak-points
- [x] Which tasks to automate first in a small business (אוטומציה לעסק קטן): published 2026-10-28
- [x] WhatsApp bot for a business: what it can and cannot do (בוט ווצאפ לעסק): published 2026-10-28
- [x] How to choose a CRM without regretting it a year later (איך לבחור CRM): published 2026-10-28
- [x] When Excel stops being enough (מעבר מאקסל למערכת): published 2026-10-28
- [x] Official WhatsApp Business API vs regular WhatsApp Business (ווצאפ עסקי API): published 2026-10-28
- [x] Connecting systems: accounting, payments, CRM (חיבור בין מערכות / אינטגרציה): published 2026-10-28
- [x] Conference system review (מערכת לניהול כנסים): published 2026-10-30 as conference-management-system-review. Replaces the how-to draft Kobi rejected on 2026-10-29 (he prefers a review of his own system). Prefer product-focused articles for his systems.
- [x] Eitan CRM review (CRM ליועצי משכנתאות), covers automatic document reading: published 2026-11-01 as eitan-crm-mortgage-advisors-review
- [x] Digital transformation for small businesses: where to start (דיגיטציה לעסק קטן): published 2026-10-28
- [x] How to calculate the ROI of automation (החזר השקעה אוטומציה): published 2026-10-28
- [x] Getting a team to actually adopt a new system (הטמעת מערכת בארגון): published 2026-10-28
- [x] Official WhatsApp system review (ווצאפ רשמי לארגונים): published 2026-11-02 as official-whatsapp-eitan-connect-review
- [x] Recurring payments and standing orders: avoiding failed charges (הוראות קבע / סליקה): published 2026-11-03 as recurring-payments-failed-charges
- [x] AI bots for customer service: a practical guide (בוט AI לשירות לקוחות): published 2026-10-28
- [x] Amendment 13 to the Privacy Protection Law for small businesses (תיקון 13 לחוק הגנת הפרטיות): published 2026-11-04 as privacy-amendment-13-business-systems
- [x] Automatic reminders that cut no-shows (תזכורות אוטומטיות ללקוחות): published 2026-10-28 as automatic-customer-reminders
- [x] Custom ERP vs off-the-shelf: when each makes sense (ERP מותאם אישית): published 2026-11-05 as custom-erp-vs-off-the-shelf
- [x] Mapping a customer journey from lead to payment (מסע לקוח): published 2026-11-06 as customer-journey-lead-to-payment
- [x] Member management system for organizations and nonprofits (מערכת לניהול חברים): published 2026-11-08 as member-management-system-organization
- [x] Digital signature for business documents (חתימה דיגיטלית לעסק): published 2026-11-09 as digital-signature-for-business
- [x] Landing pages that feed leads straight into the CRM (דף נחיתה לידים ל-CRM): published 2026-11-10 as landing-page-leads-to-crm
- [x] Moving an organization's email to Google Workspace (מעבר ל-Google Workspace לעסק): published 2026-11-11 as google-workspace-email-migration
- [x] Getting SMS messages into the business system (קליטת SMS למערכת / GreenFlow): published 2026-11-12 as sms-into-business-system
- [x] Mailing to members or customers from inside the system (מערכת דיוור לעסק / לארגון): published 2026-11-13 as mailing-from-inside-the-system
- [x] Building an ERP system step by step (בניית מערכת ERP): from GSC query "בניית מערכת erp" (10 impr pos 30.5); published 2026-11-15 as building-an-erp-system
- [x] Choosing or replacing an ERP/system integrator (החלפת אינטגרטור ERP): GSC query at pos 9; published 2026-11-17 as replacing-erp-integrator
- [x] WhatsApp Business: features of the free app explained (וואטסאפ ביזנס): "וואטסאפ ביזנס" 10 impr pos 29; note searchers spell it וואטסאפ; published 2026-11-16 as whatsapp-business-app-guide
- [x] Collecting documents from clients without chasing (איסוף מסמכים מלקוחות): demo bot, Eitan CRM document reading; published 2026-11-18 as collecting-documents-from-clients
- [x] Case study: digitizing Kobi's own mortgage office (דיגיטציה בעסק קטן מקרה בוחן): supports "דיגיטציה עסקית" (pos 15); claims only from the "עסק קטן" card on index.html; published 2026-11-19 as small-business-digitization-case-study. Kobi (chat, 2026-11-19): case handling time in his office dropped from 6 weeks to 2 weeks.
- [x] Data migration to a new system (העברת נתונים למערכת חדשה / הסבת נתונים): no Hebrew guide ranks (English only); Kobi facts from index.html (association members and standing orders cleanup, recurring payments cleanup before every system change) and eitan.html (moving files without losing history); published 2026-11-20 as data-migration-to-new-system
- [x] ERP for a small business (ERP לעסק קטן): Hebrew results are vendor pages; supports the ERP query cluster; Kobi facts: "לא כל עסק צריך ERP" (index.html) and his office (index.html + 6 to 2 weeks from chat); published 2026-11-22 as erp-for-small-business
- [x] EitanPDF review (עריכת PDF בעברית / תוכנה חינמית ל-PDF): Kobi's own product, added to the site 2026-11-22; facts only from index.html and the README at github.com/kobibest/eitan-pdf (pdf.m-eitan.co.il not reachable from the run). Hebrew results are online tools with unclear RTL support; published 2026-11-23 as eitan-pdf-review
- [x] WA Reader review (לחבר וואטסאפ ל-Claude): facts only from the README at github.com/kobibest/wa-reader (Web Store page not reachable from the run); no Hebrew guide ranks; positioned as a personal read-only assistant, not a business channel (official API stays the recommendation); published 2026-11-24 as wa-reader-review
- [x] Opening a business email with a domain (פתיחת מייל עסקי): from GSC "פתיחת מייל עסקי" 4 impr pos 28 and "מייל עסקי גוגל" landing on the migration article; SPF/DKIM/DMARC wording from Google's Email sender guidelines (support.google.com/mail/answer/81126), no prices; published 2026-11-25 as business-email-setup
- [x] Digitization in organizations (דיגיטציה בארגונים): from GSC "דיגיטציה בארגונים" landing on the home page at pos 19.5; method and association facts from index.html; digitization vs transformation per MIT Sloan; published 2026-11-26 as digitization-in-organizations
- [x] Website payment integration (שילוב מערכות תשלום באתר): GSC query at pos 9.7 on connecting-business-systems; PCI wording from PCI SSC FAQs (SAQ A needs all card fields from a validated provider), no providers named, invoice type left to the accountant; published 2026-11-27 as website-payment-integration
- [x] Organization member portal (הקמת פורטל ארגוני): GSC "הקמת פורטל ארגוני" 2 impr pos 29.5 on member-management-system-organization; association facts from index.html (portal is still being built, said so); published 2026-11-29 as organization-member-portal
- [x] Conference check-in: Kobi confirmed in chat 2026-12-11 that the conference system includes on-site check-in. Added to conferences.html and en/conferences.html (feature card + FAQ + JSON-LD) and to conference-management-system-review (team section + FAQ). No further details (QR, devices) are known; do not invent them.
- [x] Preventing human errors (מניעת טעויות אנוש): service "חסימת נקודות טעות" on index.html; HSE guidance (hse.gov.uk/humanfactors/topics/humanfail.htm) on controls via process change; Hebrew results are industrial only; published 2026-11-30 as preventing-human-errors
- [x] Internal knowledge bot for employees (בוט פנימי לעובדים): service "בוטים למענה פנימי וחיצוני" on index.html; Hebrew results are vendor pages; published 2026-12-01 as internal-knowledge-bot
- [x] Business dashboard (דשבורד ניהולי לעסק): service "דיווחים שקורים בלי שמישהו יקליד" and "אין תמונה אחת אמינה" on index.html; output vs outcome metrics per Databox/Metricswatch; no external numbers; published 2026-12-02 as business-dashboard
- [x] Membership sign-up page (דף הצטרפות לעמותה): association "דף הצטרפות חדש" on index.html; no Hebrew guide ranks (only health-fund and bank forms); bank standing order timing kept general; published 2026-12-03 as membership-signup-page
- [x] Facebook leads to CRM (חיבור לידים מפייסבוק ל-CRM): GSC query pos 58 on landing-page-leads-to-crm; Meta docs: Leads Center in Business Suite, partner/webhook integration, manual download "not recommended"; the 90-day retention claim was not verified at the source and is left out; Eitan CRM lead/campaign facts from eitan.html; published 2026-12-04 as facebook-leads-to-crm
- [x] Payment reminders (תזכורת תשלום ללקוח): Hebrew results are invoicing-tool help pages; sample messages marked as illustration; legal steps left to a lawyer; published 2026-12-06 as payment-reminders
- [x] Automated explainer videos (סרטון הסבר לעסק): Kobi's "הפקת סרטונים אוטומטית" project on index.html, nothing added beyond it; Hebrew results are vendor pages; no tool names or numbers; published 2026-12-07 as automated-explainer-videos
- [x] Digital client file (תיק לקוח דיגיטלי): Eitan CRM facts from eitan.html and index.html; Hebrew results are job ads and vendor help pages; published 2026-12-08 as digital-client-file
- [x] Mortgage advisor leads (לידים ליועצי משכנתאות): Eitan CRM facts from eitan.html (lead management, campaign tracking, landing page per advisor, multi-office, mobile); Hebrew results are bank pages and directories; published 2026-12-09 as mortgage-advisor-leads
- [x] Privacy training for staff (הדרכת עובדים הגנת פרטיות): Amendment 13 in force 14.8.2025 (several sources agree); training frequency in the security regulations is disputed between sources, so left out and sent to the authority or a lawyer; Kobi fact: Amendment 13 learning material for advisors (index.html); published 2026-12-10 as privacy-training-for-staff
- [x] WhatsApp broadcast messages (הודעות תפוצה בוואטסאפ): Meta pricing docs (per-message since 1.7.2025, marketing/utility/authentication, free replies and utility in the 24h window); consent per WhatsApp policy and Israeli law kept general, not legal advice; no prices; Eitan Connect facts from whatsapp.html; published 2026-12-11 as whatsapp-broadcast-messages
- [x] מספר הקצאה לחשבונית (מספר הקצאה) → invoice-allocation-number, published 2026-12-13. Facts checked in gov.il service snippets (request by the issuer or anyone authorized; request includes the customer's dealer number, invoice number, amount before VAT and VAT; automatic via connected software or manual in the personal area; vendor invoice verification service) and the Chamber of Commerce notice (5,000 ש"ח before VAT from 1.6.2026, previously 10,000). Only tax invoice and tax invoice-receipt get numbers (Green Invoice help center). Earlier 2024/2025 thresholds left out. Not tax advice. website-payment-integration now links to it.
- [x] טפסים דיגיטליים לעסק (טפסים דיגיטליים) → digital-forms-for-business, published 2026-12-14. Gap found: Hebrew results are general articles and vendor pages (Google Forms, Zoho Forms), no practical guide on connecting forms to the business system. No external facts or numbers beyond general practice; no product feature claims; signature and privacy sections say not legal advice and link to existing articles.
- [x] קביעת פגישות אונליין (קביעת פגישות אונליין) → online-appointment-scheduling, published 2026-12-15. Hebrew results are vendor pages (Google Calendar appointment schedules, Microsoft Bookings, Wix Bookings, Calendly). Article names tool types only (Google Calendar booking pages, Microsoft Bookings, platform modules), no prices or feature claims; says to check capabilities and prices with each vendor. No external numbers.
- [x] ניהול פניות לקוחות (ניהול פניות לקוחות) → customer-requests-management, published 2026-12-16. Hebrew results: Salesforce IL blog, jdn, kipa (general). Gap: a concrete process (one place, owner, 4 statuses, response time, metrics). Claim about Kobi's WhatsApp system (bot answers and hands off to a human agent) is from whatsapp.html. No external numbers.

## Daily report artifact (since 2026-12-16)
Kobi asked for the daily report as a light, site-branded artifact instead of a long chat message. Source: `docs/daily-report.html` (excluded from deploy). Each run edits only the `R` data object, checks it at 390 and 1000 px, and republishes from the same path so the link stays https://claude.ai/artifact/4ucnqBUfS7sPnBjAt37TWB. The chat message is then one line with the main finding plus the two links.
- [x] ניהול משימות לצוות (ניהול משימות לצוות) → team-task-management, published 2026-12-17. Hebrew results: financa, Tasksboard vendor page, Website Planet; English Homebase/Salesforce. Gap: concrete per-task fields, assignment flow, auto-created tasks from business events, weekly routine. No product claims, no external numbers, no claims about Kobi.
- [x] הרשאות משתמשים במערכת (הרשאות משתמשים) → user-permissions-in-business-system, published 2026-12-18. Hebrew results are vendor help pages (Finbot, Hashavshevet, Wix, Indeed); no editorial guide. External: Privacy Protection (Data Security) Regulations 2017 cover access permissions and access logging by security level (gov.il guide to reg. 10, regulation text via search); amendment 13 in force 14.8.2025 with wider enforcement (from our privacy article). Kobi claim from index.html: implementation includes team and permissions setup. Not legal advice.
- [x] RPA לעסקים (RPA) → rpa-for-business, published 2026-12-20. Triggered by "כמה זמן לוקח לראות החזר השקעה בפרויקט rpa" landing on automation-roi. Hebrew results: one translated hosting blog; the rest English vendor pages (IBM, SAP, Google Cloud). External facts from IBM/SAP: RPA works through the GUI, unlike API; attended vs unattended bots; most bots do not learn, AI is a separate layer. No numbers, no claims about Kobi beyond his title.
- [x] טופס הרשמה לכנס (טופס הרשמה לכנס) → conference-registration-form, published 2026-12-21. Supports /conferences, where registration queries rank 36 to 51. Hebrew results are actual forms (Google Forms, Jotform) and Webex help, no guide. Kobi claims from conferences.html: registration fields (spouse, children ages, food preferences, accessibility, passport name and birth date for flights), room and flight allocation, failed-payment alert, check-in, implementation steps. No external numbers.
- [x] ניהול מלאי לעסק קטן (ניהול מלאי לעסק קטן) → inventory-management-small-business, published 2026-12-22. Supports the ERP cluster ("erp לחנויות", "erp לענף הסיטונאות", "erp לעסקים קטנים"). Hebrew results: Salesforce IL blog, Shopify help; English Xero, PayPal. ABC grouping and reorder point are standard concepts (Xero guide); the reorder example is marked as illustration (4x5+8=28). No claims about Kobi beyond his title.
