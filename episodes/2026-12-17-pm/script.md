# EP43 — “Your card limit is going up.” Why the OTP?

**Series:** SCAM ALERT · **Primary audience:** everyday credit-card holders (salaried people, small-business owners) and
their families (second: parents and older relatives who get "bank" calls). Send line: "Send this to whoever in your
family has a credit card."
Slot: 2026-12-17 pm (8:00 PM IST, Thu) · on-screen text English · voice **Hindi** (AI voice: the ElevenLabs voice set in
the owner's account) · dark format, this repo's engine (owner's voice + the engine's own music and sounds) · **36.1 s**
(voice not sped up) · **open hook / close hook** (owner's instruction, 13 Dec 2026), `EPISODE.loop = true`.

**One idea:** a caller says your card limit is going up and asks for "just the OTP". That OTP isn't for a limit — it
approves a payment from your card. A card-issuer can't raise your limit on its own (RBI), and you can set your card's
limits yourself in your bank app.

**The loop:** frame 1 opens the question "Your card limit is going up — then why the OTP?" (hook line + section title
"Why The OTP?") over a dramatised incoming call (invented, masked number) and a card whose limit counts up. The payoff
is promised without being given: on screen at 2.0 s (chip "WHAT THAT OTP REALLY DOES · AT THE END") and in the voice at
≈ 2.9 s ("आख़िर में: वो OTP असल में करता क्या है"). **Re-hook at 12.8 s** (voice 12.9 s): "And it really happened:
OTPs taken in the name of a 'limit' — ₹98,534 gone." **Close hook at 23.0 s (the question echoed, voice 23.1–24.3 s); answer at ≈ 24.9 s ("not for a
limit") and ≈ 26.6 s ("it approves a payment") — the last 11.2–9.5 s of 36.1 s (measured on the mix).** It echoes frame 1 ("Why the
OTP?") and leads straight into the one-minute check (mock screen: bank app › Cards › Card controls — international
use off, online limit set by you); then the send line and the FOLLOW pill; the last 0.8 s cuts back to frame 1's call.

| # | Scene | Starts at | Role | Title (key in red) | On screen | Caption (English, word by word) | Voiceover (Hindi) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | hook | 0.0 s (voice 0.1 s) | **OPEN HOOK** + **OPEN LOOP** (payoff promised by ≈ 3 s) | Why The **OTP?** | "“Your **card limit** is going up.”" · phone: incoming call, +91 98•••••210, "Unknown number" → on call · generic credit card (no bank, no network logo), •••• 4821 · CARD LIMIT ₹50,000 → ₹2,00,000 (illustrative) · bubble "“Your limit goes up today. Just tell me the OTP.”" · pulsing OTP chip · DRAMATISED · invented caller, masked · from 2.0 s red chip WHAT THAT OTP REALLY DOES · AT THE END | “Your card limit is going up. Just tell me the OTP.” At the end: what that OTP really does. | “आपकी limit बढ़ रही है — बस OTP बताइए।” आख़िर में: वो OTP असल में करता क्या है। |
| 2 | trick | 6.45 s | how it works | The Limit **Trick** | Card with "4821" glowing red · bubble "“Your card ends in 4821, right?”" · "He knows the last 4 digits." · fake page "card-limit-upgrade.•••/offer" · CREDIT LIMIT UPGRADE · "Pre-approved: ₹2,00,000 · today only" · fields Card number •••• •••• •••• 4821, Expiry ••/••, CVV (3 digits on the back) ••• (red) · UPGRADE NOW tapped · "DRAMATISED · pattern reported by The Quint, 2 Dec 2025 · ETV Bharat, 8 Dec 2026" | He knows your card’s last 4 digits. Then a link: card number, CVV. | Caller को card के आख़िरी चार अंक पता हैं, फिर link: card number, CVV। |
| 3 | real | 12.77 s (voice 12.9 s) | **RE-HOOK** (new visual: data card) | It **Happened** | Pill IT REALLY HAPPENED · data card **₹98,534** (counts up) "gone in two transactions: a fake 'limit update' site, then OTPs — Jhalawar, Rajasthan (₹47,500 later returned)" · "Reported: ETV Bharat, 8 Dec 2026" · row "About ₹17 lakh · 12 people — an app sent for a 'limit increase' — Kalyan–Dombivli · Reported: Free Press Journal, 30 Nov 2026" · row "₹1.4 lakh still not back — a 'limit increase' call — Bareilly · Reported: Amar Ujala, 15 Dec 2026" | And it really happened: OTPs taken in the name of a “limit”. ₹98,534 gone. | और ये सच में हुआ: limit के नाम पर OTP — अट्ठानवे हज़ार गए। |
| 4 | rule | 16.99 s | the law (the one **law card**) | The RBI **Rule** | **Law card** RBI · CREDIT CARD DIRECTIONS 2025 · Para 34 (banks): "A card-issuer **can’t raise your credit limit on its own.** Your **explicit consent** is needed." · panel crossed-out OTP chip · NEVER SHARE AN OTP "not even with someone who says he’s from your bank" · "SBI Card advisory · reported by Business Today, 15 Nov 2026" · "Text: RBI Credit Cards and Debit Cards Directions for commercial banks, 28 Nov 2025, para 34" | RBI’s rule: no limit increase without your consent. Never share an OTP, not even with “the bank”. | RBI का नियम: आपकी मंज़ूरी बिना limit नहीं बढ़ सकती। और OTP — bank वाले को भी नहीं। |
| 5 | answer | 22.98 s → "not for a limit" ≈ 24.9 s → "payment" ≈ 26.6 s → check 28.0 s | **CLOSE HOOK** (loop paid off; echoes frame 1) + the **one-minute check** (mock screen) | Why The **OTP?** | Card + "“Your card limit is going up.” **Why the OTP?**" → "Not a limit." · OTP chip → arrow → PAYMENT ✓ approved · "It approves a payment **or a transfer.**" · quote "“That OTP confirms a fraudulent transaction or fund transfer, not a limit increase.” — Business Standard, 28 Oct 2025" → mock bank app: "Your bank app › Cards › Card controls": Online payments ON · International use ON → OFF · Online limit (per day) ₹2,00,000 → ₹5,000 "YOU set it" · "RBI: card issuers must offer this, 24x7 · app · net banking · ATM · IVR (Directions, 27 Nov 2026)" · MOCK SCREEN · menu names vary by bank · amounts illustrative | Why the OTP? Not for a limit: it approves a payment. Set your limit yourself, in your bank app. | तो limit के लिए OTP क्यों? वो limit के लिए नहीं — आपके card से payment मंज़ूर करता है। Limit खुद set कीजिए — bank app में। |
| 6 | outro | 31.57 s | send line (voice 31.67–34.8 s, inside the last 5 s) | **Send** This | Send chip "Whoever in your family has a credit card" · logo · "A 'limit' call? Hang up. Call the number on your bank’s own app or website." · Legal awareness only · Not legal advice · Law cited: IT Act 2000 s.66C, s.66D · BNS s.318(4), s.319 · RBI: Card Directions 2025, para 34 · Card Directions 2026 · Money lost to a scam? 1930 · cybercrime.gov.in · pill FOLLOW · A NEW CYBER CASE EVERY DAY | Send this to whoever in your family has a credit card. | ये परिवार में उसे भेजिए, जिसके पास credit card है। |
| 7 | loop | 35.28 s | loop back | Why The **OTP?** | Frame 1's call fades back in (no voice) | (frame 1's caption, not yet spoken) | — |

Voice: 6 lines, 101 words (by render.py's count); 36.1 s. Two takes: the first ran ≈ 44 s with the promise at ≈ 4.4 s
and the close answer ≈ 11 s from the end, so the middle lines were cut (Jhalawar named on screen only; shorter trick and
rule lines) and the hook and close were tightened, never cut (take 2). The voice was not sped up. The close beats are
synced to the voice measured on the mix.

Structure notes: the open hook and the payoff were written first. The middle is the trick (last 4 digits + a "limit
upgrade" link asking for card number and CVV), the real case (₹98,534, Jhalawar) and the RBI rule + never share an OTP.
One law card (RBI's credit-card rule in plain words); IT Act s.66C, 66D and BNS s.318(4), 319 are in the caption and the
outro's "Law cited" line only. The EP17-template screenshot card is left out so the payoff lands in the last 10 s (the
13 Dec instruction wins); the one-minute check is the payoff's own mock screen.

Lawful, educational only: the reel does **not** say "no bank ever calls about a limit" (RBI allows card-issuers'
representatives to call between 10:00 and 19:00) or that "the OTP SMS always names the amount" (no source); it says a
card-issuer can't raise your limit on its own, don't share an OTP even with "the bank", and the limit OTP in this scam
approves a payment or transfer (Business Standard, The Quint). The caller, number, card, page and amounts are invented and masked;
no bank name, logo, network logo or real website design (mock screens labelled). RBI, ETV Bharat, FPJ, Amar Ujala,
Business Standard and SBI Card appear only as credited sources; nothing presents the reel as a bank, RBI or police alert.
The fake page is shown as a concept (no real address, no steps). The accused in the Jhalawar case are not named
(allegations). Nothing about the owner's practice; the FOLLOW pill is on screen only.

Covers (open hook = cover hook): A "CARD LIMIT UP? / WHY THE OTP?" (cover.jpg) · B "“LIMIT GOING UP?” / DON’T SAY
THE OTP." · C "THAT OTP ISN’T / FOR A LIMIT." (gives the answer away). Written and dropped: "BANK CALLED? / IT WASN'T
THE BANK" (not always true) · "YOUR CARD WILL BE EMPTIED" (fear beyond the facts). Photo: grey_blazer (EP42 used
grey_blazer_tie).

Independent fact-check (a separate agent that hadn't seen the work, 17 Dec 2026): case facts, IT Act sections and advice
lines supported. Fixed before review: the RBI law card now cites the **2025** card Directions, **para 34** (the 2022
Master Direction's para 11(b), same words, was repealed for banks), and the card-controls line cites the **27 Nov 2026**
Card-based transaction Directions (which repealed the 15 Jan 2020 circular; same duty, "one or more of" app / net
banking / ATM / IVR); "from your card" → "or a transfer" on screen; Jhalawar card adds "₹47,500 later returned"; caption
"Offences that may apply". Music and voice unchanged (visual-only fixes; same mix).
