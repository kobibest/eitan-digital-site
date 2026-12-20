# Keyword tracking

Source of truth for which keyword each article targets, and what Google Search Console shows for it.
Data comes from the Make scenario "Search Console API (Claude)" (property `https://digital.m-eitan.co.il/`):
`POST /v3/sites/https%3A%2F%2Fdigital.m-eitan.co.il%2F/searchAnalytics/query` with
`{"startDate":"...","endDate":"...","dimensions":["query","page"],"rowLimit":250}`.

## Daily status report (every morning run, since 2026-11-18)
Kobi wants a full daily review of the site in Google Search. Each run:
1. Pull the last 28 days by page and by query+page, plus the last 7 days by page, and the sitemap status (submitted vs indexed).
2. Compare with the previous log entry: clicks, impressions, average position per page, queries that moved, new queries.
3. Report to Kobi in Hebrew: totals, top pages, top queries, notable movers, indexing status, and what was done about it. Note that Search Console data lags by 2 to 3 days.
4. Log a short dated entry below.

## Weekly review (every Sunday morning run)
1. Pull the last 28 days by query+page. Log the top queries below (date, query, page, clicks, impressions, CTR, position).
2. Act on it:
   - Position 5 to 20 with impressions: strengthen that article (cover the exact query phrasing in an h2 or FAQ, add depth, internal links from related articles). Bump `updated`.
   - Many impressions, low CTR: rewrite `title` and `description` around the query.
   - Queries with impressions and no matching article: add to the backlog in `docs/blog.md`, top priority.
   - A query landing on the wrong page: add a clear internal link to the right page.
3. Since 2026-11-18, changes to published articles are self-checked like new articles and published without waiting for approval; they are listed in the daily report.
4. After publishing anything, resubmit the sitemap: `PUT /v3/sites/https%3A%2F%2Fdigital.m-eitan.co.il%2F/sitemaps/https%3A%2F%2Fdigital.m-eitan.co.il%2Fsitemap.xml`.

## Targets
| slug | primary keyword | secondary | status |
|---|---|---|---|
| `ai-customer-service-bot` | בוט AI לשירות לקוחות | צ'אטבוט לעסק, צ'אטבוט לשירות לקוחות, העברה לנציג אנושי, מאגר ידע לבוט | published 2026-10-28 |
| `automation-roi` | החזר השקעה אוטומציה | כדאיות אוטומציה, ROI אוטומציה, תקופת החזר, חישוב חיסכון בשעות עבודה | published 2026-10-28 |
| `business-process-weak-points` | ייעול תהליכים בעסק | נקודות תורפה בעסק, צווארי בקבוק, מיפוי תהליכים עסקיים | published |
| `connecting-business-systems` | חיבור בין מערכות | אינטגרציה בין מערכות, חיבור CRM להנהלת חשבונות, חיבור סליקה למערכת, אוטומציה בין מערכות | published 2026-10-28 |
| `excel-to-system` | מעבר מאקסל למערכת | ניהול עסק באקסל, מאקסל למערכת ניהול, העברת נתונים מאקסל, חסרונות אקסל לניהול עסק | published 2026-10-28 |
| `how-to-choose-crm` | איך לבחור CRM | מערכת CRM לעסק קטן, בחירת מערכת CRM, השוואת מערכות CRM, החלפת CRM | published 2026-10-28 |
| `small-business-automation` | אוטומציה לעסק קטן | אוטומציות לעסקים, אוטומציה עסקית, כלי אוטומציה לעסקים, אוטומציה של משימות חוזרות | published 2026-10-28 |
| `small-business-digitization` | דיגיטציה לעסק קטן | טרנספורמציה דיגיטלית לעסקים קטנים, דיגיטציה של עסק, תוכנית דיגיטלית לעסק, מעבר לעבודה דיגיטלית | published 2026-10-28 |
| `system-adoption` | הטמעת מערכת בארגון | הטמעת מערכת מידע, ניהול שינוי בארגון, התנגדות עובדים לשינוי, הטמעת CRM, הדרכת עובדים על מערכת חדשה | published 2026-10-28 |
| `whatsapp-bot-for-business` | בוט ווצאפ לעסק | בוט וואטסאפ, צ'טבוט לווצאפ, בוט ווצאפ AI, מענה אוטומטי בווצאפ | published 2026-10-28 |
| `whatsapp-business-api-vs-app` | WhatsApp Business API | ווצאפ עסקי רשמי, ווצאפ ביזנס, וואטסאפ API, חסימת מספר ווצאפ | published 2026-10-28 |
| `automatic-customer-reminders` | תזכורות אוטומטיות ללקוחות | תזכורת לתור בווצאפ, אי הגעה לתור, הפחתת ביטולים, הודעות SMS ללקוחות | published 2026-10-28 |
| `conference-management-system-review` | מערכת לניהול כנסים | מערכת רישום לכנסים, ניהול נופש לארגון, שיבוץ חדרים לכנס, ניהול אירועים לארגונים | published 2026-10-30 |
| `eitan-crm-mortgage-advisors-review` | CRM ליועצי משכנתאות | מערכת לניהול משרד ייעוץ משכנתאות, תוכנה ליועצי משכנתאות, מערכת איתן, ניהול תיקי משכנתא | published 2026-11-01 |
| `official-whatsapp-eitan-connect-review` | ווצאפ רשמי לארגונים | חיבור ווצאפ ל-CRM, WhatsApp Business API לארגון, הודעות ווצאפ אוטומטיות, Eitan Connect | published 2026-11-02 |
| `recurring-payments-failed-charges` | הוראות קבע | תשלומים חוזרים, חיוב שנכשל, הוראת קבע בכרטיס אשראי, גבייה חודשית | published 2026-11-03 |
| `privacy-amendment-13-business-systems` | תיקון 13 לחוק הגנת הפרטיות | הגנת פרטיות לעסקים, אבטחת מידע לעסק קטן, מאגר מידע עסק, מדיניות פרטיות לעסק | published 2026-11-04 |
| `custom-erp-vs-off-the-shelf` | ERP מותאם אישית | מערכת ERP לעסק, ERP או מערכת מדף, מערכת ניהול לארגון, פיתוח מערכת ניהול | published 2026-11-05 |
| `customer-journey-lead-to-payment` | מסע לקוח | מיפוי מסע לקוח, תהליך מכירה בעסק, ניהול לידים, משפך מכירות | published 2026-11-06 |
| `member-management-system-organization` | מערכת לניהול חברים | ניהול חברים בעמותה, CRM לעמותות, ניהול דמי חבר, מערכת לניהול ארגון | published 2026-11-08 |
| `digital-signature-for-business` | חתימה דיגיטלית לעסק | חתימה דיגיטלית על מסמכים, חתימה אלקטרונית, טפסים דיגיטליים, מסמכים לחתימה ללקוחות | published 2026-11-09 |
| `landing-page-leads-to-crm` | דף נחיתה לידים | חיבור טופס ל-CRM, ניהול לידים, מקור ליד, טופס לידים באתר | published 2026-11-10 |
| `google-workspace-email-migration` | מעבר ל-Google Workspace | מייל ארגוני, העברת מיילים לדומיין, גוגל וורקספייס לעסק, תיבת מייל משותפת | published 2026-11-11 |
| `sms-into-business-system` | קליטת SMS למערכת | SMS ל-CRM, העברת SMS אוטומטית, הודעות SMS ללקוחות, ניהול SMS בעסק | published 2026-11-12 |
| `mailing-from-inside-the-system` | מערכת דיוור לעסק | דיוור ללקוחות, דיוור לחברי ארגון, דיוור מתוך CRM, ניוזלטר לעסק | published 2026-11-13 |
| `building-an-erp-system` | בניית מערכת ERP | פיתוח מערכת ERP, יצירת מערכת ERP, אפיון מערכת ERP, הטמעת ERP | published 2026-11-15 |
| `whatsapp-business-app-guide` | וואטסאפ ביזנס | ווצאפ ביזנס, WhatsApp Business, וואטסאפ עסקי, הגדרת וואטסאפ ביזנס | published 2026-11-16 |
| `replacing-erp-integrator` | החלפת אינטגרטור ERP | החלפת ספק מערכת, החלפת ספק תוכנה, העברת מערכת לספק אחר, שותף יישום ERP | published 2026-11-17 |
| `collecting-documents-from-clients` | איסוף מסמכים מלקוחות | קבלת מסמכים מלקוחות, רשימת מסמכים חסרים, קליטת מסמכים אוטומטית, העלאת מסמכים ללקוחות | published 2026-11-18 |
| `small-business-digitization-case-study` | דיגיטציה בעסק קטן מקרה בוחן | דיגיטציה עסקית דוגמה, אוטומציה למשרד ייעוץ משכנתאות, משרד דיגיטלי | published 2026-11-19 |
| `data-migration-to-new-system` | העברת נתונים למערכת חדשה | הסבת נתונים, ניקוי נתונים, מעבר CRM, ייבוא נתונים למערכת | published 2026-11-20 |
| `erp-for-small-business` | ERP לעסק קטן | מערכת ERP לעסקים קטנים, האם צריך ERP, מערכת ניהול לעסק קטן, חלופה ל-ERP | published 2026-11-22 |
| `eitan-pdf-review` | עריכת PDF בעברית | תוכנה חינמית ל-PDF, עורך PDF עברית, חתימה על PDF, מיזוג קבצי PDF, איתןPDF | published 2026-11-23 |
| `wa-reader-review` | לחבר וואטסאפ ל-Claude | וואטסאפ ו-AI, WA Reader, Claude וואטסאפ, סיכום שיחות וואטסאפ | published 2026-11-24 |
| `business-email-setup` | פתיחת מייל עסקי | מייל עסקי עם דומיין, מייל עסקי גוגל, כתובת מייל לעסק, SPF DKIM DMARC | published 2026-11-25 |
| `digitization-in-organizations` | דיגיטציה בארגונים | דיגיטציה ארגונית, תהליך דיגיטציה בארגון, הובלת דיגיטציה, טרנספורמציה דיגיטלית בארגון | published 2026-11-26 |
| `website-payment-integration` | שילוב מערכות תשלום באתר | סליקה באתר, דף תשלום לאתר, חיבור סליקה למערכת, תשלום באתר וחשבונית אוטומטית | published 2026-11-27 |
| `organization-member-portal` | הקמת פורטל ארגוני | פורטל חברים, אזור אישי לחברים, פורטל לעמותה, אתר לארגון חברים | published 2026-11-29 |
| `preventing-human-errors` | מניעת טעויות אנוש | טעויות אנוש בעסק, בקרה על תהליכים, התראות אוטומטיות, צמצום טעויות בעבודה | published 2026-11-30 |
| `internal-knowledge-bot` | בוט פנימי לעובדים | בוט ידע ארגוני, צ'אטבוט לעובדים, מאגר ידע פנימי, בוט AI לארגון | published 2026-12-01 |
| `business-dashboard` | דשבורד ניהולי | דשבורד לעסק קטן, דוחות אוטומטיים לעסק, מדדי ביצוע לעסק, KPI לעסק | published 2026-12-02 |
| `membership-signup-page` | דף הצטרפות לעמותה | טופס הצטרפות לחברים, הצטרפות חברים אונליין, תשלום דמי חבר, טופס הצטרפות להתאחדות | published 2026-12-03 |
| `facebook-leads-to-crm` | חיבור לידים מפייסבוק ל-CRM | לידים מפייסבוק, מודעות לידים, Facebook Lead Ads CRM, ניהול לידים מקמפיינים | published 2026-12-04 |
| `payment-reminders` | תזכורת תשלום ללקוח | גבייה מלקוחות, נוסח תזכורת תשלום, תזכורת תשלום אוטומטית, חוב של לקוח | published 2026-12-06 |
| `automated-explainer-videos` | סרטון הסבר לעסק | סרטוני הסבר אוטומטיים, הפקת סרטון הסבר, סרטון הדרכה למערכת, קריינות AI בעברית | published 2026-12-07 |
| `digital-client-file` | תיק לקוח דיגיטלי | ניהול תיקי לקוחות, מערכת לניהול תיקים, כרטיס לקוח, ניהול משרד דיגיטלי | published 2026-12-08 |
| `mortgage-advisor-leads` | לידים ליועצי משכנתאות | ניהול לידים משכנתאות, CRM ליועצי משכנתאות, פניות למשרד משכנתאות, דף נחיתה ליועץ משכנתאות | published 2026-12-09 |
| `privacy-training-for-staff` | הדרכת עובדים הגנת פרטיות | הדרכה תיקון 13, אבטחת מידע לעובדים, הדרכת פרטיות לארגון, מודעות לאבטחת מידע | published 2026-12-10 |
| `whatsapp-broadcast-messages` | הודעות תפוצה בוואטסאפ | רשימת תפוצה וואטסאפ עסקי, שליחת הודעות ווצאפ ללקוחות, דיוור בווצאפ, חסימת מספר וואטסאפ | published 2026-12-11 |
| `invoice-allocation-number` | מספר הקצאה | מספר הקצאה לחשבונית, חשבוניות ישראל, מספר הקצאה 5000, בקשת מספר הקצאה | published 2026-12-13 |
| `digital-forms-for-business` | טפסים דיגיטליים | טופס דיגיטלי לעסק, טופס מקוון, טפסים אונליין לעסקים, טופס דיגיטלי עם חתימה | published 2026-12-14 |
| `online-appointment-scheduling` | קביעת פגישות אונליין | מערכת לקביעת פגישות, זימון פגישות ללקוחות, יומן פגישות לעסק, קביעת תורים אונליין | published 2026-12-15 |
| `customer-requests-management` | ניהול פניות לקוחות | מערכת לניהול פניות, טיפול בפניות לקוחות, פניות לקוחות בוואטסאפ, שירות לקוחות לעסק קטן | published 2026-12-16 |
| `team-task-management` | ניהול משימות לצוות | ניהול משימות בעסק קטן, מערכת לניהול משימות, חלוקת משימות לעובדים, מעקב משימות | published 2026-12-17 |
| `user-permissions-in-business-system` | הרשאות משתמשים | ניהול הרשאות משתמשים, הרשאות עובדים במערכת, הרשאות לפי תפקיד, הרשאות גישה CRM | published 2026-12-18 |
| `rpa-for-business` | RPA לעסקים | מה זה RPA, רובוט תוכנה, אוטומציה רובוטית של תהליכים, החזר השקעה RPA | published 2026-12-20 |

## Search Console log
- 2026-10-27: property verified, sitemap submitted 2026-10-24 (11 URLs, 0 indexed yet). No query data yet, the site is new.
- 2026-11-01 (28 days to 2026-10-31): first data. 0 clicks overall, 25 URLs submitted, 0 reported indexed in the sitemap report (impressions show some pages are already served).
  - Pages by impressions: /conferences 10 (avg pos 29.7), /eitan 7 (pos 4.3), blog/small-business-automation 7 (pos 71.6), /privacy 6, /terms 6, /en 5, /en/conferences 4 (pos 11.5), /, /blog, /whatsapp, blog/connecting-business-systems (pos 14.3), blog/whatsapp-business-api-vs-app (pos 28) 3 each.
  - Queries: "אוטומציה לעסקים קטנים" 6 impr pos 69.5 (small-business-automation); "איך לבצע אינטגרציה בין מערכת הסליקה לבין מערכת הנהלת החשבונות שלי?" 2 impr pos 5 (connecting-business-systems); "הטמעת מערכת מידע חדשה בארגון" 2 impr pos 19 (system-adoption); "רישום לכנסים" 3 impr pos 59.7 and "מערכת רישום לכנסים" 1 impr pos 73 (/conferences); "וואטסאפ עסקי יתרונות וחסרונות" 1 impr pos 14 and "וואטסאפ ביזנס" 2 impr pos 35 (whatsapp-business-api-vs-app); "שילוב מערכות תשלום באתר" 1 impr pos 33; "איך לעשות אוטומציה לעסק" 1 impr pos 84.
  - Approved and applied 2026-11-01 (updated dates bumped). Actions: clearing-to-accounting FAQ in connecting-business-systems; "מערכת מידע חדשה" phrasing in system-adoption; a pros/cons section in whatsapp-business-api-vs-app. /eitan ranks well (pos 4.3), so the Eitan CRM review was written to support it.
- 2026-11-08 (28 days to 2026-11-07): still 0 clicks; 31 URLs submitted. Impressions grew on the blog.
  - Pages: blog/small-business-automation 24 impr (pos 72.7), blog/whatsapp-business-api-vs-app 16 (pos 23.6, was 28), blog/small-business-digitization 14 (pos 16.2, new), blog/connecting-business-systems 12 (pos 12.7, was 14.3), /conferences 10 (29.7), blog/automatic-customer-reminders 9 (25.3), blog/automation-roi 9 (37.3), /eitan 8 (4.3), blog/ai-customer-service-bot 7 (67.6), blog/system-adoption 6 (25.3), /en/conferences 6 (10.2), /en/eitan 5 (6.4), blog/recurring-payments-failed-charges 1 (pos 8).
  - Movers after the 2026-11-01 changes: clearing-to-accounting query 6 impr pos 6.2 (was 2 impr pos 5); "שילוב מערכות תשלום באתר" pos 15.5 (was 33); "וואטסאפ עסקי יתרונות וחסרונות" pos 12.3 (was 14); "הטמעת מערכת מידע חדשה בארגון" pos 16 (was 19).
  - New in 5-20: "דיגיטציה עסקית" 14 impr pos 16.2 (small-business-digitization); "אוטומציה למתחילים" pos 18 (small-business-automation). Near: "וואטסאפ ביזנס api" pos 21.3, "תוכנה לניהול וואטסאפ עסקי" pos 24.
  - Approved and applied 2026-11-08: "דיגיטציה עסקית" phrasing in small-business-digitization; a beginners FAQ in small-business-automation; an FAQ on software to run WhatsApp Business as a team in whatsapp-business-api-vs-app.
- 2026-11-15 (28 days to 2026-11-14): still 0 clicks; 37 URLs submitted.
  - small-business-digitization: "דיגיטציה עסקית" 44 impr pos 14.1 (was 14 impr pos 16.2 before the 2026-11-08 heading/FAQ change). Many impressions, 0 clicks.
  - whatsapp-business-api-vs-app: 29 impr pos 21.7; "וואטסאפ עסקי יתרונות וחסרונות" 11 impr pos 15.8; "תוכנה לניהול וואטסאפ עסקי" pos 16.3 (was 24 before the team FAQ); "וואטסאפ ביזנס" 10 impr pos 29. Searchers write וואטסאפ, the site writes ווצאפ.
  - custom-erp-vs-off-the-shelf (new): 23 impr; "בניית מערכת erp" 10 impr pos 30.5; "מה חשוב לבדוק כשמחליפים אינטגרטור או שותף יישום למערכת erp קיימת?" pos 9.
  - system-adoption: "הטמעת מערכת מידע חדשה בארגון" pos 15.4 (was 16). recurring-payments-failed-charges pos 17. /eitan pos 5.6.
  - automation-roi: "החזר השקעה מחסן אוטומטי" 8 impr pos 35.8: warehouse intent, not ours, ignore.
  - Approved and applied 2026-11-15: rewrite title/description of small-business-digitization around "דיגיטציה עסקית"; whatsapp-business-api-vs-app title with "וואטסאפ ביזנס" spelling and "יתרונות וחסרונות"; an FAQ on replacing an ERP integrator in custom-erp-vs-off-the-shelf.
- 2026-11-18 daily (28 days to 2026-11-17): 233 impr, 0 clicks, avg pos 30.5. Sitemap resubmitted: 41 submitted, 0 reported indexed (impressions show pages are served). 7 days by date: 8 to 17 impr/day, data up to 2026-11-15.
  - Pages: small-business-digitization 47 (pos 14.6), whatsapp-business-api-vs-app 38 (21.3), custom-erp-vs-off-the-shelf 31 (43.6), small-business-automation 24 (72.7), automation-roi 17 (38.4), connecting-business-systems 12 (12.7), /eitan 12 (5.6), /conferences 11 (29.3), automatic-customer-reminders 10 (24.9), system-adoption 10 (20.3).
  - Queries: "דיגיטציה עסקית" 47 pos 14.6; "וואטסאפ עסקי יתרונות וחסרונות" 14 pos 16.4; "בניית מערכת erp" 14 pos 34.4; "וואטסאפ ביזנס" 13 pos 26.2; clearing-to-accounting 6 pos 6.2; "הטמעת מערכת מידע חדשה בארגון" 5 pos 15.4.
  - No changes today: the 2026-11-15 title changes need another week of data. Published collecting-documents-from-clients.
- 2026-11-19 daily (28 days to 2026-11-18, data through 2026-11-17): 252 impr (was 233), 0 clicks, avg pos 30.8. Sitemap: 41 submitted, 0 reported indexed.
  - whatsapp-business-api-vs-app 44 impr pos 19.8 (was 38, 21.3); last 7 days pos 17, first sign of the 2026-11-15 title change. "וואטסאפ ביזנס" 16 impr pos 23.7 (was 26.2); "וואטסאפ עסקי יתרונות וחסרונות" pos 15.7.
  - small-business-digitization 50 impr pos 15.2 (7 days: pos 19.9, slipping); "דיגיטציה עסקית" 50 impr. Published a case study that links to it to support the cluster.
  - custom-erp-vs-off-the-shelf 33 (pos 44.1); "בניית מערכת erp" 15 impr pos 35.5. whatsapp-bot-for-business picks up "בוט לעסקים" / "בוט ווטסאפ לעסק" at pos 77-84 (watch for Sunday).
  - Published small-business-digitization-case-study.
  - 2026-11-19: home page "עסק קטן" card (he + en) now states case handling time dropped from 6 weeks to 2 (from Kobi). Track whether the home page and the case study gain impressions.
- 2026-11-20 daily: no new GSC data since yesterday (latest day still 2026-11-17): 252 impr, 0 clicks, avg pos 30.8. Sitemap: 41 submitted, 0 reported indexed (last read 2026-11-19 05:47, before the case study URL was counted). 7 days by page: whatsapp-business-api-vs-app 17 impr pos 17.2; small-business-digitization 8 impr pos 22.6; custom-erp-vs-off-the-shelf 12 impr pos 50.4.
  - Published data-migration-to-new-system (supports "החלפת מערכת מידע", ERP/CRM switch queries).
- 2026-11-22 daily + weekly (28 days to 2026-11-21, data through 2026-11-19): 279 impr (was 252), 0 clicks, avg pos 31.1. Sitemap: 43 submitted, 0 reported indexed (read 2026-11-22).
  - Top queries: "דיגיטציה עסקית" 56 impr pos 15.7 (7d pos 21.8); "וואטסאפ ביזנס" 17 pos 23.4 (lands on api-vs-app, not the app guide); "בניית מערכת erp" 15 pos 35.5 on custom-erp and 4 pos 49 on building-an-erp-system; "וואטסאפ עסקי יתרונות וחסרונות" 15 pos 15.7; "בוט ווטסאפ לעסק" 5 pos 79.8; clearing-to-accounting 6 pos 6.2.
  - Pages: small-business-digitization 56 (15.7), whatsapp-business-api-vs-app 48 (20.0; 7d 17.4), custom-erp 33 (44.1), small-business-automation 25 (70), automation-roi 20 (40.5), /eitan 15 (5.3), /conferences 12 (31). New: eitan-crm review pos 9 and official-whatsapp review pos 9 in the last 7 days.
  - Weekly changes applied 2026-11-22 (self-checked): small-business-digitization links to the case study with the 6-to-2-weeks result; custom-erp-vs-off-the-shelf links to building-an-erp-system in the intro (query landing on the wrong page); whatsapp-business-api-vs-app links to whatsapp-business-app-guide in the intro; whatsapp-bot-for-business title uses the "וואטסאפ" spelling and keywords add "בוט ווטסאפ לעסק", "בוט לעסקים".
  - Published erp-for-small-business.
- 2026-11-23 daily (28 days to 2026-11-22, data through 2026-11-21): 300 impr (was 279), 0 clicks, avg pos 31.2. Sitemap: 43 submitted (local sitemap has 44; erp-for-small-business not yet counted), 0 reported indexed.
  - whatsapp-business-api-vs-app 7d pos 15.9 (was 17.4); "וואטסאפ עסקי יתרונות וחסרונות" 18 impr pos 14.2. small-business-digitization 7d pos 18.8 (was 21.8); "דיגיטציה עסקית" 59 impr pos 15.5. building-an-erp-system now gets "בניית מערכת erp" impressions (8, pos 56.9) next to custom-erp.
  - New queries: "איסוף מסמכים" pos 17 (collecting-documents), "חיובים חוזרים" pos 18, "מייל עסקי גוגל" pos 28, "שרת דואר ארגוני" pos 34 (google-workspace-email-migration).
  - Published eitan-pdf-review.
- 2026-11-24 daily: no new GSC data (latest day still 2026-11-21): 299 impr, 0 clicks, avg pos 31.3. Sitemap: 44 submitted (eitan-pdf-review not yet counted), 0 reported indexed. 7 days: whatsapp-business-api-vs-app 14 impr pos 17.5; small-business-digitization 10 impr pos 17.9; building-an-erp-system 12 impr pos 54.8. Published wa-reader-review.
- 2026-11-25 daily (28 days to 2026-11-24, data through 2026-11-23): FIRST CLICK: 1 click on 2026-11-22 to official-whatsapp-eitan-connect-review. 323 impr (was 299), avg pos 31.2. Sitemap: 45 submitted, 0 reported indexed.
  - New: replacing-erp-integrator pos 2 for the long ERP-integrator question; google-workspace-email-migration 13 impr in 7 days (pos 26.8): "פתיחת מייל עסקי" 4 pos 28.3, "מייל עסקי גוגל" 2 pos 28. "ווצאפ ביזנס" pos 8 (1 impr). "חיובים חוזרים" 3 impr pos 22.
  - 7 days: whatsapp-business-api-vs-app 17 impr pos 16.9; small-business-digitization 10 pos 18.7; building-an-erp-system 17 pos 51.6; /eitan pos 4.6.
  - Published business-email-setup (targets "פתיחת מייל עסקי").
- 2026-11-26 daily (28 days to 2026-11-25, data through 2026-11-24): 330 impr, 1 click, avg pos 31.3. Sitemap: 46 submitted, 0 reported indexed.
  - New: "דיגיטציה בארגונים" 2 impr pos 19.5 on the home page; erp-for-small-business already shows ("erp לעסקים קטנים" pos 75); "מייל עסקי" pos 17. google-workspace-email-migration 16 impr in 7 days (pos 25.4). whatsapp-business-api-vs-app 7d pos 15.5.
  - Published digitization-in-organizations.
- 2026-11-27 daily: no new GSC days (latest still 2026-11-24); 28-day window 322 impr, 1 click, avg pos 30.7. Sitemap: 48 submitted, 0 reported indexed. "שילוב מערכות תשלום באתר" now pos 9.7 (was 15.5) on connecting-business-systems; whatsapp-business-api-vs-app 7d pos 15.5. Published website-payment-integration.
- 2026-11-29 daily + weekly (28 days to 2026-11-28, data through 2026-11-27): 355 impr (was 322), 1 click, avg pos 30.4. Daily impressions rising: 14, 19, 26 on 25 to 27.11. Sitemap: 49 submitted, 0 reported indexed (read 2026-11-28).
  - Top: small-business-digitization 65 impr pos 17.0 ("דיגיטציה עסקית" 62 pos 15.1, but 7d pos 29.7: watch); whatsapp-business-api-vs-app 62 pos 18.2 (7d 13.1); custom-erp 33 pos 44; building-an-erp-system 27 pos 48 (7d 42.9); google-workspace-email-migration 20 pos 27.5; erp-for-small-business 10 pos 41.3.
  - New in 5-20: "erp לחנויות" pos 9 (erp-for-small-business); "הטמעת מערכת erp בארגון" pos 12 (building-an-erp-system); "וואטסאפ ביזנס" pos 12 on whatsapp-business-app-guide; privacy-amendment-13 pos 4; /en/whatsapp pos 1. "עמדות רישום לכנסים" 8 impr pos 26 on /conferences (needs Kobi's input). "הקמת פורטל ארגוני" pos 29.5.
  - Weekly changes applied 2026-11-29 (self-checked): FAQ "איך מטמיעים מערכת ERP בארגון?" in building-an-erp-system; FAQ "חנות קטנה צריכה ERP?" in erp-for-small-business. Published organization-member-portal.
- 2026-11-30 daily (28 days to 2026-11-29, data through 2026-11-28): 350 impr, 1 click, avg pos 29.8 (best so far). Sitemap: 49 submitted, 0 reported indexed (organization-member-portal not yet counted).
  - "עמדות רישום לכנסים" 12 impr pos 24.9 (still waiting for Kobi on check-in). "איך עושים וואטסאפ עסקי" pos 8 and whatsapp-business-app-guide 7d pos 16.8; whatsapp-business-api-vs-app 7d pos 14.3; building-an-erp-system 7d pos 39.6 (was 42.9); google-workspace-email-migration 20 impr pos 26.3. Published preventing-human-errors.
- 2026-12-01 daily (28 days to 2026-11-30, data through 2026-11-29): 356 impr, 1 click, avg pos 30.1. Sitemap: 51 submitted, 0 reported indexed. Home page 7d pos 14.7 (7 impr); "מערכת איתן" pos 4 on /eitan; "וואטסאפ עסקי יתרונות וחסרונות" 21 impr pos 14.2; member-management 7d pos 20; "עמדות רישום לכנסים" 12 impr pos 24.9 (waiting for Kobi). Published internal-knowledge-bot.
- 2026-12-02 daily: no new GSC days (latest still 2026-11-29); 28-day window 351 impr, 1 click, avg pos 30.1. Sitemap: 51 submitted (internal-knowledge-bot not yet counted), 0 reported indexed. Home page 7d pos 12.8; building-an-erp-system 7d pos 37.9; whatsapp-business-api-vs-app 7d pos 13.9. Published business-dashboard.
- 2026-12-03 daily (28 days to 2026-12-02, data through 2026-11-30): 347 impr, 1 click, avg pos 30.0. Sitemap: 52 submitted, 0 reported indexed. "דיגיטציה בארגונים" 6 impr pos 25.8 on the home page (the new article not ranking for it yet); case study 7d pos 37.8 on "דיגיטציה עסקית"; /eitan 7d pos 4.7; building-an-erp-system 7d pos 36.1. Published membership-signup-page.
- 2026-12-04 daily (28 days to 2026-12-03, data through 2026-12-01): 352 impr, 1 click, avg pos 30.5. Sitemap: 53 submitted, 0 reported indexed. "דיגיטציה בארגונים" 11 impr pos 23.5 on the home page (growing; digitization-in-organizations not yet showing; consider a home page link on Sunday). Home page 7d 14 impr pos 20.2. "וואטסאפ עסקי יתרונות וחסרונות" 23 impr. Published facebook-leads-to-crm.
- 2026-12-06 daily + weekly (28 days to 2026-12-05, data through 2026-12-04): 369 impr, 1 click, avg pos 30.9. Daily impressions softer (12, 15, 8 on 2 to 4.12). Sitemap: 55 submitted, 0 reported indexed.
  - Pages 28d: small-business-digitization 54 (pos 18.7; 7d 34.8, slipping), whatsapp-business-api-vs-app 62 (17.1), building-an-erp-system 40 (47.5), custom-erp 33, google-workspace-email-migration 32 (28.3), erp-for-small-business 21, /conferences 21, home page 20 (18.6), /eitan 14 (10.7), whatsapp-business-app-guide 11 (22.1).
  - Queries: "דיגיטציה בארגונים" 12 impr pos 22.6 on the home page; "פתיחת מייל עסקי" 7 impr pos 37.3 still on the migration article; "וואטסאפ עסקי" pos 6 on the app guide; case study 7d pos 29.6 on "דיגיטציה עסקית" (overlap with small-business-digitization); conference registration queries ("מערכת/מערכות רישום לכנסים") land on /conferences at 39 to 62, the review article does not show.
  - Weekly changes applied 2026-12-06 (self-checked): home page association result line links to digitization-in-organizations; google-workspace-email-migration intro links to business-email-setup; case study description and keywords no longer target "דיגיטציה עסקית"; conference-management-system-review title and an h2 now say "רישום". Published payment-reminders.
- 2026-12-07 daily (28 days to 2026-12-06, data through 2026-12-05): 357 impr, 1 click, avg pos 31.3. 5.12 had 16 impr at avg pos 19.8 (best single day). Sitemap: 55 submitted (payment-reminders not yet counted), 0 reported indexed. New: "תוכנת erp לניהול עסק" pos 3 on erp-for-small-business; "ארגון כנסים" pos 18.5 on /conferences; data-migration-to-new-system shows (pos 34.5). Published automated-explainer-videos.
- 2026-12-08 daily: no new GSC days (latest still 2026-12-05); 28-day window 345 impr, 1 click, avg pos 31.5. Sitemap: 56 submitted, 0 reported indexed. Articles published since 2026-11-25 (business-email-setup onward) have no impressions yet except erp-for-small-business and data-migration; watch. Published digital-client-file.
- 2026-12-09 daily (28 days to 2026-12-08, data through 2026-12-06): 369 impr, 2 clicks (second click: wa-reader-review at pos 1 on 6.12, query hidden by Google), avg pos 30.3. 6.12: 30 impr at avg pos 17.9 (best day so far). Sitemap: 58 submitted, 0 reported indexed.
  - 7d: whatsapp-business-api-vs-app pos 10.4 ("וואטסאפ ביזנס" pos 9, "יתרונות וחסרונות" pos 7); app guide "וואצאפ ביזנס" pos 4; google-workspace-email-migration 14 impr pos 19.9; building-an-erp-system pos 31.1; ai-customer-service-bot pos 5.5; recurring-payments pos 9.5; "ארגון כנסים אונליין" pos 12. Published mortgage-advisor-leads.
- 2026-12-10 daily (28 days to 2026-12-09, data through 2026-12-07): 373 impr, 3 clicks (third click: member-management-system-organization on 7.12, pos 7), avg pos 30.9. 7.12: 21 impr. Sitemap: 58 submitted, 0 reported indexed. 7d: home page pos 5.7; google-workspace-email-migration 16 impr pos 15.6; whatsapp-business-api-vs-app pos 11; recurring-payments pos 11.7; business-dashboard first impression. Published privacy-training-for-staff.
- 2026-12-11 daily (28 days to 2026-12-10, data through 2026-12-08): 386 impr (new high), 3 clicks, avg pos 29.9. 8.12: 26 impr at avg pos 13.6 (best average so far). Sitemap: 59 submitted, 0 reported indexed. 7d: whatsapp-business-api-vs-app pos 8.4 and whatsapp-business-app-guide pos 9.2 (both page 1); facebook-leads-to-crm first impression pos 10; "מערכת erp לעסקים" pos 10; google-workspace-email-migration 17 impr pos 15.9; wa-reader-review 3 impr pos 6.3. Published whatsapp-broadcast-messages.
- 2026-12-13 daily + weekly (28 days to 2026-12-12, data through 2026-12-11): 421 impr (new high, was 386), 3 clicks, avg pos 29.4. Daily impressions 14 to 26 on 8 to 11.12. Sitemap: 61 submitted, 0 reported indexed (downloaded 2026-12-12).
  - Pages 28d: building-an-erp-system 59 (pos 43; 7d 35.8, "בניית מערכת erp" 48 impr pos 44.5), whatsapp-business-api-vs-app 55 (15.7; 7d 8.8), google-workspace-email-migration 54 (23.0; 7d 22 impr pos 15.3), small-business-digitization 38 (22.3; 7d 18.8, recovering), erp-for-small-business 36 (48; "erp לעסקים קטנים" 24 impr pos 61), /conferences 31 (27.7), home page 24 (18.1), whatsapp-business-app-guide 22, /eitan 15 (8.9; 7d 3.4).
  - Watch items: "עמדות רישום לכנסים" 13 impr pos 24.8 on /conferences (check-in added 12-11, too early to see); "דיגיטציה בארגונים" 13 impr pos 21.8 still on the home page; "פתיחת מייל עסקי" 8 impr pos 35.9 still on the migration article, business-email-setup not showing yet; "דיגיטציה עסקית" now mostly on small-business-digitization (32 impr pos 16.2), case study 10 at 34.8.
  - Weekly change: website-payment-integration links to the new article. No title changes this week (last week's changes need more time). Published invoice-allocation-number.
- 2026-12-14 daily (28 days to 2026-12-13, data through 2026-12-12): 429 impr (new high), 3 clicks, avg pos 29.1. 12.12: 22 impr. Sitemap: 61 submitted (invoice-allocation-number not yet counted), 0 reported indexed.
  - 7d: small-business-digitization pos 10.8 (was 18.8); erp-for-small-business 17 impr pos 35.1 ("מערכת erp לניהול עסק" pos 3.5, "erp לענף הסיטונאות" pos 18); /eitan pos 2.7; privacy-amendment-13 pos 2; wa-reader-review pos 9; google-workspace-email-migration 12 impr pos 18.4; building-an-erp-system 16 impr pos 36.6. Published digital-forms-for-business.
- 2026-12-15 daily: no new GSC days (latest still 2026-12-12); 28-day window 420 impr, 3 clicks, avg pos 29.1. Sitemap: 63 submitted, 0 reported indexed. 7d (to 12.12): small-business-digitization pos 8; erp-for-small-business 13 impr pos 21.3 (was 35); google-workspace-email-migration pos 14.6; member-management pos 8.7; /eitan pos 2.5. Published online-appointment-scheduling.
- 2026-12-16 daily (28 days to 2026-12-15, data through 2026-12-14): 446 impr (new high), 3 clicks, avg pos 29.3. 13.12: 17 impr, 14.12: 19. Sitemap: 63 submitted, 0 reported indexed. New: "תיק דיגיטלי" pos 6 on digital-client-file; "ניהול ספרים באוטומציה" pos 13.8 on /blog; "erp לארגון נדלן" pos 29.5. 7d: small-business-digitization pos 11.7; whatsapp-business-api-vs-app 11.8; building-an-erp-system 19 impr pos 36.4; erp-for-small-business 37.3; /conferences 36.6 (down from 27). Published customer-requests-management.
- 2026-12-17 daily (28 days to 2026-12-16, data through 2026-12-15): 441 impr, 3 clicks, avg pos 29.4. 15.12: 14 impr. Sitemap: 65 submitted, 0 reported indexed. 7d: privacy-amendment-13 pos 4, /blog 5.3, /eitan 5.5, digital-client-file 6, small-business-digitization 11.3, whatsapp-business-api-vs-app 12.3, building-an-erp-system 20 impr pos 35.6, /conferences 37. The Make Search Console tool is now reached via mcp__Make__scenario_run on scenario 6764446 (inputs url, method, body). Query+page pull skipped today (session restarts). Published team-task-management; report artifact updated.
- 2026-12-18 daily (28 days to 2026-12-17, data through 2026-12-16): 451 impr (new high), 3 clicks, avg pos 29.4. 16.12: 10 impr (lowest in two weeks). Sitemap: 66 submitted, 0 reported indexed. 7d: privacy-amendment-13 pos 4, /blog 5.3, digital-client-file 6, /eitan 10, whatsapp-business-api-vs-app 12.3, small-business-digitization 14.7, facebook-leads-to-crm 11 impr pos 24.5, building-an-erp-system 16 impr pos 39.2, erp-for-small-business 34.9, /conferences 34.4. Queries 28d: "בניית מערכת erp" 54 impr pos 43; "erp לעסקים קטנים" 30 pos 59.5; "דיגיטציה עסקית" 29 pos 15.7 on small-business-digitization; "החזר השקעה מחסן אוטומטי" 17 pos 61.6 on automation-roi (off-topic); "וואטסאפ ביזנס" 16 pos 12.6; "דיגיטציה בארגונים" 13 pos 21.8 still on the home page. Published user-permissions-in-business-system.
- 2026-12-20 daily + weekly (28 days to 2026-12-19, data through 2026-12-18): 474 impr (new high, was 451), 3 clicks, avg pos 28.8 (best so far). 17.12: 27 impr, 18.12: 16. Sitemap: 67 submitted, 0 reported indexed.
  - 7d pages: privacy-amendment-13 4, digital-client-file 6, /blog 8, /eitan 10, home page 10.8 (5 impr), whatsapp-business-api-vs-app 13.8, small-business-digitization 16.8, whatsapp-business-app-guide 13 impr pos 17.7, facebook-leads-to-crm 12 impr pos 23.8, erp-for-small-business 17 impr pos 33.4, building-an-erp-system 20 impr pos 36.2, /conferences 13 impr pos 36.5.
  - Queries 28d: "בניית מערכת erp" 51 pos 41.5; "erp לעסקים קטנים" 34 pos 56; "דיגיטציה עסקית" 28 pos 14.8 (small-business-digitization); "דיגיטציה בארגונים" 16 pos 19.8 (home page); "וואטסאפ ביזנס" 14 pos 12; "וואטסאפ עסקי" 9 pos 15 (app guide); "חיבור לידים מפייסבוק ל-crm" 8 pos 15.6; "מייל עסקי" 8 pos 30.9 (migration article); "מערכות עבור רישום לכנסים" 6 pos 45; "ארגון כנסים" 5 pos 19.6; "מערכת וואטסאפ" 4 pos 17.5 (/whatsapp); replacing-erp-integrator question pos 2.3; "וואטסאפ עסקי לרואי חשבון" pos 6.5.
  - Weekly changes applied 2026-12-20 (self-checked): erp-for-small-business title and description now lead with "ERP לעסקים קטנים"; whatsapp-business-app-guide FAQ for small offices (accountants, lawyers); landing-page-leads-to-crm links to facebook-leads-to-crm; automation-roi links to the new RPA article. Published rpa-for-business.
