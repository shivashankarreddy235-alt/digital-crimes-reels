# EP41 sources — "A tax notice in your inbox. Real or fake?" (8:00 PM, Wed 16 Dec 2026)

Every page below was opened this run (16 Dec 2026, 9:45–10:40 AM IST) through the web-fetch tool unless marked
otherwise. "Stored copy" = the fetch tool served a cached copy (retrieval date noted where it gave one).

## The fake notice and the trap (scenes 1–3)

- **Moneylife, "Fraud Alert: 'Govt Notice' Scams Thrive because We Don't Know How Authorities Really Write to Us"**,
  Yogesh Sapkale, 6 Nov 2026 —
  https://www.moneylife.in/article/fraud-alert-govt-notice-scams-thrive-because-we-dont-know-how-authorities-really-write-to-us/82142.html
  — supports the dramatised email: a fake "income tax penalty notice", "Dear Taxpayer", a 48-hour deadline and a zip
  named "penalty order" downloaded from cloud storage; also: "A real notice does not arrive as a zip download from
  someone's cloud bucket"; real I-T notices carry a DIN and can be checked at incometax.gov.in › "Authenticate
  Notice/Order Issued by ITD", no login needed; it also notes PIB Fact Check flagged a ₹6,000 demand in August.
  (Scene 3 card "Fake 'penalty notice' e-mails · 48-hour deadline · a zip to download — Moneylife, 6 Nov 2026".)
- **Moneylife, "Fraud Alert: That 'IMP' Message from the Income Tax Department Could Be a Trap"**, 21 Aug 2026 —
  https://www.moneylife.in/article/fraud-alert-that-imp-message-from-the-income-tax-department-could-be-a-trap/81428.html
  — fakes use made-up reference numbers in the department's style (supports the on-screen "fakes copy the look:
  check it"); the sender domain is unrelated to government (supports "not a government address"); "log in yourself,
  don't click your way in".
- **Seqrite Labs (Quick Heal), "Seqrite uncovers income tax-themed phishing attack targeting Indian businesses"** —
  https://www.quickheal.co.in/media/documents/media/2026/seqrite-uncovers-income-tax-themed-phishing-attack-targeting-indian-businesses.pdf
  — tax-themed email to businesses → "Review Annexure" → fake compliance portal → forced ZIP download; the malware
  installs silently, harvests system information, can steal files and monitor activity, talks to servers abroad.
  Supports "Inside the zip: a remote-access app: it can watch your screen and take your files". (No date in the PDF
  text; URL path 2026.)
- **eSecurity Planet, "Indian Tax Phishing Campaign Delivers Persistent RAT Malware"**, 23 Dec 2025 —
  https://www.esecurityplanet.com/threats/indian-tax-phishing-campaign-delivers-persistent-rat-malware/
  — the same Seqrite campaign; "behaves like a full RAT" (remote-access trojan), tracks activity, harvests data.
- **CYFIRMA, "An Income Tax Assessment Notice Phishing Campaign Delivering Malware"**, 23 Jun 2026 —
  https://www.cyfirma.com/research/an-income-tax-assessment-notice-phishing-campaign-delivering-malware/
  — fake "assessment order" lure → ZIP → loader → RAT with persistence, activity monitoring and data exfiltration;
  targets individuals and organisations in India. (Concept only on screen; no file names, sites or steps from it.)
- **Outlook Money, "Income tax notice seeking Rs 6,000 is fake: here's what taxpayers should do"**, 17 Aug 2026 —
  https://www.outlookmoney.com/tax/income-tax-notice-seeking-rs-6000-is-fake-heres-what-taxpayers-should-do
  — "Press Information Bureau (PIB) Fact Check has flagged it as fake and warned taxpayers that it is a phishing
  attempt"; "do not click, do not share personal information, and do not pay until the demand has been independently
  verified"; open the e-filing portal separately. (RE-HOOK data card: ₹6,000 "tax demand" notice — FAKE.) The PIB
  post itself was not opened (the article gives no link or date); the claim is carried as reported by Outlook Money
  and repeated by Moneylife (6 Nov 2026).
- **Outlook Money, "Urgent alert: Income Tax Department flags fake AY 2025-26 demand notices"**, 11 Mar 2026 —
  https://www.outlookmoney.com/tax/urgent-alert-income-tax-department-flags-fake-ay-202526-demand-notices
  — PIB (10 Mar 2026): a fake "Assessment Order" demand email; check on the e-filing portal using the DIN; forward
  suspicious emails to webmanager@incometax.gov.in. (Background; caption.)

## What the department says it never does + where to report (scene 4, caption)

- **Income Tax Department, "Reporting and Identification of Phishing, Fraudulent Refund E-mail Scams"** —
  https://www.incometaxindia.gov.in/report-phishing (stored copy)
  — "The Income Tax Department does not send e-mail requesting your PIN numbers, passwords or similar access
  information for credit cards, banks or other financial accounts." · "does not request detailed personal
  information through e-mail." · report: "forward the e-mail or website URL to webmanager@incometax.gov.in" (copy
  may go to incident@cert-in.org.in). On screen: "never e-mails for your PIN or password", "never e-mails for bank or
  card details", "Fake tax e-mail? Forward it to webmanager@incometax.gov.in".
- **The Tribune (ANI), "Income Tax Department cautions taxpayers against rise in fake emails, SMS scams"**, 13 Dec
  2025 — https://www.tribuneindia.com/news/business/income-tax-department-cautions-taxpayers-against-rise-in-fake-emails-sms-scams/
  — use only https://www.incometax.gov.in; the department never asks for OTPs, passwords or personal details by
  email, SMS or phone; report to webmanager@incometax.gov.in, cc incident@cert-in.org.in. (Corroboration.)

## The law card and the caption sections

- **IT Act 2000, s.66D** — SHERLOC (UNODC) https://sherloc.unodc.org/cld/fr/legislation/ind/the_information_technology_act_2000/chapter_xi/sections_66c66d/sections_66c-66d.html
  and LawX https://lawx.in/acts/section/17/224/2231 — both opened, same text: "Whoever, by means of any communication
  device or computer resource cheats by personation, shall be punished with imprisonment of either description for a
  term which may extend to three years and shall also be liable to fine which may extend to one lakh rupees." Law
  card (plain words): "Cheating by pretending to be someone else through a phone or computer: up to 3 years in jail
  + fine up to ₹1 lakh."
- **BNS 2023, s.204** (personating a public servant) — LawX https://lawx.in/acts/section/99/840/7328, verified for
  EP31 (see `episodes/2026-12-09-am/sources.md`): "Whoever pretends to hold any particular office as a public
  servant, knowing that he does not hold such office…"; imprisonment "not be less than six months but which may
  extend to three years and with fine". Caption only.
- **BNS 2023, s.319** (cheating by personation) — verified for EP31/EP38 (LawX, advocatekhoj). Caption only.

## The answer: the DIN and how to check it (scene 5)

- **CBDT Circular No. 4/2026**, New Delhi, 31 Mar 2026 — https://www.incometaxindia.gov.in/documents/d/guest/circular-4-2026-pdf
  (stored copy, OCR-garbled) — issued under s.119 of the Income-tax Act, 1961; para 2(a): any "notice, letter, order
  or draft order, summons" issued to a person carries a computer-generated DIN; para 3 lists exceptions (technical
  difficulty, officer away from office, PAN migration, PAN not available, functionality not available); such a
  communication "shall state that it is issued" without a DIN, needs post-facto approval within 15 days and is
  uploaded with a DIN within 15 working days; Circular 19/2019 ceases to have effect. No "invalid / non est" clause
  in the 2026 text.
- **Business Standard, "CBDT issues new DIN guidelines, replaces 2019 circular"**, 31 Mar 2026 —
  https://www.business-standard.com/economy/news/cbdt-issues-new-din-guidelines-replaces-2019-circular-126033101127_1.html
  — confirms the circular number and date, the listed exceptions and post-facto approval, Circular 19/2019 "withdrawn
  with immediate effect", and the Finance Act 2026's s.292BA (retrospective from 1 Oct 2019): a notice is not invalid
  "merely due to any mistake or omission in quoting the DIN" if one was generated and can be linked.
- **Business Today, "Got an income tax notice? What you must check before trusting any tax notice"**, 4 Apr 2026 —
  https://www.businesstoday.in/personal-finance/tax/story/got-an-income-tax-notice-what-you-must-check-before-trusting-any-tax-notice-524002-2026-04-04
  — "Always verify the presence of DIN on any tax notice"; Circular 4/2026 in effect from 31 Mar 2026.
- **Delhi High Court, CIT (International Taxation)-1 v. Brandix Mauritius Holdings Ltd.**, ITA 163/2023, 20 Mar 2023,
  2023:DHC:2502-DB — https://delhihighcourt.nic.in/app/showFileJudgment/59020032023ITA1632023_120140.pdf — under the
  2019 circular a no-DIN order "can have no standing in law". **Not used on screen**: the 2019 circular has been
  replaced and the Finance Act 2026 changed the position, so the reel does not say "no DIN = invalid".
- **e-Filing portal help, "Authenticate Notice/Order issued by ITD"** —
  https://www.incometax.gov.in/iec/foportal/help/all-topics/e-filing-services/authenticate-noticeorder-issued-itd
  and the user manual https://www.incometax.gov.in/iec/foportal/help/all-topics/e-filing-services/authenticate-noticeorder-issued-itd-UM
  (stored copies, retrieved 15 Dec 2026) — "available to both registered and unregistered users… as a pre-login
  service"; Quick Links › "Authenticate Notice / Order issued by ITD"; option 2: Document Identification Number +
  Mobile Number → 6-digit OTP (valid 15 minutes); valid: "Yes Notice/order/letter is issued by Income Tax Authority
  for the details entered"; not found: "No record found for the given Document Number". (Mock screen in scene 5;
  generic design, not the real site's.)
- **e-Filing portal FAQ, "Authenticate the Notice issued by ITD"** —
  https://www.incometax.gov.in/iec/foportal/help/all-topics/e-filing-services/%20Authenticate%20the%20Notice%20issued%20by%20ITD%20-FAQ
  — no login needed; the mobile number need not be the registered one; a DIN is "a computer generated unique
  number". (Its "invalid / non est" line reflects the 2019 circular and is not used — see above.)
- **e-Filing portal, "Respond to e-Proceedings" FAQ** — https://www.incometax.gov.in/iec/foportal/help/respond-to-e-proceedings-faq
  (stored copy, retrieved 15 Dec 2026) — FAQ 7: "All notices / intimations / letters issued by the Income Tax
  Department and CPC are made available under e-Proceedings"; path Dashboard › Pending action › E-proceeding.
  Supports the outro line "Not confirmed? Don't use its link or pay through it. Log in yourself › e-Proceedings" (worded so
  nobody ignores a genuine notice: a mistyped DIN, or a genuine no-DIN notice still within its 15-working-day upload
  window, can also return "No record found").

## Dropped or not claimed
- "A notice without a DIN is invalid / never issued" — true under Circular 19/2019 (and the e-filing FAQ still says
  so), but Circular 4/2026 replaced it and the Finance Act 2026 (s.292BA) narrowed it. Not claimed.
- "Real notices also come by e-mail" as a re-hook — the e-Proceedings FAQ confirms e-mail only for defective-return
  notices (s.139(9)); not used.
- "Official e-mails come only from @incometax.gov.in" (Outlook Money, Mar 2026) — not on the department's own page
  this run; on screen the reel only says the sender in the dramatised mail is "not a government address".
- A 31 Dec 2026 revised-return deadline and a 2026 CBDT "NUDGE" campaign — not confirmed this run (the NUDGE
  reports found are from Dec 2025). Not used.

## Trend-scan news (trends.md; not on screen)
- Delhi Police IFSO, 41 arrested, ~₹84 crore, NBFC ₹41.27 crore (PTI via Deccan Herald, 13 Dec 2026); Newsgram 18 Nov
  2026; CBI ₹26 crore fintech case (Inc42 13 Dec, Dynamite News 12 Dec 2026); Delhi APK case (The Statesman, 15 Dec 2026).

## Independent check
A separate fact-check agent (16 Dec 2026, 10:15–10:20 AM IST) re-opened every source above: claims 1, 3–6, 8–10
supported; "remote-access app can watch your screen" was overstated (sources say tracks user activity, exfiltrates
data) and the DIN line was mildly overstated (exceptions; fakes have carried DIN-style numbers). Both fixed before
review (see script.md). BNS s.319(2) allows up to 5 years; the caption's "up to 3 years" is for s.66D only.
