# EP17 sources — Tower dump (Forensics File)

Every page below was opened in this run (30 Nov 2026) unless marked "verified earlier", with what it supports.
Pages that are third-party reproductions are labelled; nothing was copied beyond short quotes.

## What a tower dump is, what it holds, how it is matched

- **MediaNama, "Explained: How Police in India Is Using Metadata"** (Sarasvati NT, 23 Nov 2023, updated 27 May 2024):
  https://www.medianama.com/2023/11/223-india-police-metadata-use-tracking/
  — a tower dump is "data on thousands of mobile numbers active on towers of a service provider in a particular area";
  the analyser uses the phone's IMEI, so it works "even when the target person has changed their SIM card"; "the data
  obtained is large given that the numbers active on a particular tower may be high"; a CDR shows "call duration,
  incoming and outgoing calls, tower location of the callers involved". Police request metadata under the old CrPC s.91
  (now BNSS s.94) and IT Act s.69/69B. Privacy critique (no way for citizens to know; "mass surveillance leads to a
  greater noise").
  → Supports: "every phone active on the nearby towers", "thousands of numbers", "number, IMEI, time, tower", "most are
  bystanders" (the dump is everyone active there, not a suspect list).
- **The Tribune, "Mobile tower dump under police lens"** (Amit Sharma, Chandigarh, 17 Dec 2019):
  https://www.tribuneindia.com/news/chandigarh/mobile-tower-dump-under-police-lens-12791/
  — "The dump provides information about the cellphones active in a particular area where the mobile towers are
  located"; dumps are collected "from all mobile service providers"; example window: "a period between an hour before
  and 15 minutes after the incident"; investigators analyse "thousands or even more mobile phone numbers"; in a 2010
  Mohali case, a number common to the areas of five STD booths, active at the times of the ransom calls, led to the
  arrest; shortlisted numbers are then checked in person.
  → Supports: the time window (shown as "e.g. 1 hour before → 15 min after"), cross-matching several scenes to the one
  common number, and "a lead, not proof" (the shortlist is checked further).
- EP01 (23 Nov 2026) sources, verified earlier: tower sectors, Cell ID, CDR fields (episodes/2026-11-23-am/sources.md).

## The law card — BNSS 2023, Section 94

- **BNSS 2023, s.94(1)** (bare text reproduced at WritingLaw, opened in this run):
  https://www.writinglaw.com/section-94-bnss/ — "Whenever any Court or any officer in charge of a police station
  considers that the production of any document, electronic communication, including communication devices, which is
  likely to contain digital evidence or other thing is necessary or desirable for the purposes of any investigation,
  inquiry, trial or other proceeding", the Court may issue a summons, or the officer "may, by a written order, either in
  physical form or in electronic form", require the person in whose possession or power it is to produce it.
  (LatestLaws' s.94 page returned only metadata.) Also verified for EP07 (episodes/2026-11-26-am/sources.md).
- Used for CDRs and tower location, verified earlier (EP01): SCC Online, 25 Nov 2025 (P&H HC on production of call
  details): https://www.scconline.com/blog/post/2025/11/25/production-of-call-details-right-to-privacy-criminal-trial-miscarriage-of-justice-ph-hc/
- **Bar & Bench, 18 Nov 2025** (opened in this run): https://www.barandbench.com/amp/story/news/fair-trial-over-privacy-rajasthan-high-court-allows-ndps-accuseds-plea-for-cdr-tower-location-of-police-officer
  — Rajasthan HC (Avinash Sharma v. State of Rajasthan, order of 6 Nov 2025): the trial court had refused under BNSS
  s.94; the HC allowed an accused's plea for a police officer's CDR / tower location, holding the accused's Article 21
  right "would prevail over the right to privacy of the police officials", with incoming and outgoing numbers removed.
  → Background only (the records cut both ways); not in the reel.
  → Reel wording: "A court, or the officer in charge of a police station, can order whoever holds a record — like a
  telecom company — to produce it. The police order is in writing, on paper or electronic." The Act does not name
  telecom companies; "like a telecom company" is an example, as the HC cases show.

## The Supreme Court, 1 Oct 2026

- **State of Himachal Pradesh v. Anchla @ Chanchla, Criminal Appeal No. 166 of 2019, 2026 INSC 1074** (Manoj Misra and
  Vijay Bishnoi JJ., judgment of 1 Oct 2026).
  - The Law Advice, 5 Oct 2026 (opened): https://www.thelawadvice.com/news/failure-to-collect-mobile-tower-location-a-serious-investigational-lapse-supreme-court
    — para 51: the CDRs "do not disclose tower location of the concerned mobiles"; "Non-collection of tower location of
    the two mobiles is a serious investigational lapse in the facts of the case." The State's appeal was dismissed and
    the High Court's acquittal stood.
  - LawWeb, 6 Oct 2026 (reproduces the judgment; opened): https://www.lawweb.in/2026/10/supreme-court-under-which-circumstances.html
    — same para; adds that the tower-location data "had the potential to either corroborate or demolish the prosecution
    story".
  → Reel: one quote card, "Not collecting tower location … 'a serious investigational lapse'", cited as Supreme Court,
  1 Oct 2026 (2026 INSC 1074). The accused's name is not shown in the reel (only in this file). The voice says "एक केस
  में … चूक थी" (in one case … was a lapse), matching "in the facts of the case". The reel does not say the acquittal
  was because of this alone.

## The one-minute check — SIM PIN

- **Apple Support, "Use a SIM PIN for your iPhone or iPad"** (19 Jan 2026, opened): https://support.apple.com/en-gb/118228
  — "To protect your SIM card or eSIM from others using it for phone calls or mobile data, you can use a SIM PIN";
  after it is on, "every time you restart your device or remove the SIM card, your SIM card or eSIM will be locked
  automatically"; path Settings > Mobile Service (Cellular) > SIM PIN; "If you've never used one, enter the default SIM
  PIN from your network provider"; "Don't try to guess your SIM PIN. The wrong guess can lock your SIM card or eSIM
  permanently."
- **Vodafone device guide, Samsung Galaxy A53 5G** (opened): https://deviceguides.vodafone.co.uk/samsung/galaxy-a53-5g-android-12-0/basic-use/turn-use-of-pin-on-or-off/
  — "The PIN protects your SIM from unauthorised use if your phone should get stolen. If use of PIN is turned on, it
  needs to be keyed in when you turn on your phone." (The step list did not load; the reel therefore says "Settings →
  search 'SIM PIN' or 'SIM lock'" rather than naming an Android menu path.)
  → Reel: "Lock your SIM with a PIN" · mock screen labelled MOCK SCREEN · "First time? Use your operator's default PIN.
  Never guess it." The reel does not claim a SIM PIN stops every misuse (a phone already switched on stays unlocked
  until it restarts; that detail is left out rather than overstated: the claim is "no one can use your SIM in another
  phone without the PIN").

## Caption only

- BSA 2023, s.63: electronic records in court come with a certificate (Schedule) — verified for EP09
  (episodes/2026-11-27-am/sources.md: bare-Act Schedule; LiveLaw 28 May 2026; SCC Online 8 Jul 2026).

## Dropped / not used

- Operators' 2-year CDR retention (DoT licence amendment, 21 Dec 2021) — verified earlier (EP01, EP07) but left out to
  keep one idea and one number card.
- Kolkata, Sep 2026 (UNI): a police sergeant allegedly leaked a businessman's tower location — paywalled, names private
  accused persons; not used.
- Any figure for how many numbers one dump holds beyond "thousands" — no source gives one; the reel's "thousands" is
  the sources' word, and the hook scene's list is marked DRAMATISED.
- Supreme Court, 30 Nov 2026 (frozen funds released within 48 hours of a release order; The420 only) — noted in
  trends.md for the next build; not in this reel.
