# EP15 sources — Call a stranger now. Your name shows up. (CNAP caller-name display)

New version, 29 Nov 2026 (evening): the owner replied CHANGES ("Change the topic, I don't want this topic") to the
IMEI reel, so EP15 was rebuilt on a new topic. Every page below was opened in this run (29 Nov 2026). Quotes are
short; the rest is paraphrase. The IMEI version's sources are in git history (commit a971f65).

## The rule: CNAP on by default from 1 Nov 2026

1. **News On AIR (All India Radio), 15 Oct 2026** —
   https://newsonair.gov.in/government-mandates-caller-name-display-for-telecom-users-from-next-month/
   - DoT "has directed all telecom service providers to introduce the Calling Name Presentation (CNAP) service"
     across all service areas from 1 November; the name shown is "the name of the caller, as recorded in the
     subscriber database of the originating telecom service provider"; given "without requiring a separate request";
     2G/3G to be "considered separately"; unsaved international calls show "International Call".
2. **ThePrint, 15 Oct 2026** —
   https://theprint.in/india/no-more-unknown-callers-govt-makes-caller-name-display-mandatory-from-1-november/3072774/?amp=
   - DoT Licensing Policy Wing circular dated 13 October; operators "shall provide the calling name presentation
     service to each user without the requirement of any separate request from such user"; 4G and 5G users see the
     name from 1 November; 2G, 3G and landlines later; the name is the one recorded at the KYC process; saved contact
     names take precedence; "The circular does not mention an option for users to switch off the service";
     CLIR users' names are not shown; businesses may show a trademark or GST trade name; grievances redressed "in a
     time-bound manner"; the name is not retained after the call; legal basis Rule 48 of the Telecommunications
     (Authorisation for Provision of Principal Telecommunication Services) Rules, 2026.
3. **Business Standard, 15 Oct 2026** —
   https://www.business-standard.com/amp/industry/news/govt-mandates-caller-name-display-from-nov-1-here-s-what-the-new-rules-say-126101500399_1.html
   - Circular "dated October 13"; CNAP from 1 Nov 2026; "provided to users without requiring them to submit a separate
     request"; name from the originating operator's subscriber records; complaints through the operator's grievance
     mechanism; Rule 48(1) of the 2026 Authorisation Rules.
4. **MediaNama, 16 Oct 2026** — https://www.medianama.com/2026/10/223-dot-caller-name-4g-5g/
   - "registered names by default on 4G and 5G networks across India from November 1, 2026"; the name in the caller's
     subscriber records "which operators collect during know-your-customer (KYC) verification for the SIM"; "gives
     most users no way to opt out" (TRAI had agreed to a default with an opt-out in Oct 2025; the final circular has
     none). The circular PDF it links (medianama.com/wp-content/uploads/2026/10/circular-no-01-reg-cnap.pdf) could
     not be opened by the fetcher in this run, so the reel relies on the three reports above for its wording.
5. **Business Today, 15 Oct 2026** —
   https://www.businesstoday.in/technology/news/story/no-more-guesswork-with-unknown-calls-govt-mandates-caller-name-display-from-november-1-561729-2026-10-15
   - "enabled by default for users on 4G and newer networks, including 5G, starting November 1, 2026"; "only the
     registered name will be displayed".
   Supports: scene 2 (from 1 Nov 2026, 4G and 5G, on by default, no request needed, no switch-off in the order, 2G/3G
   later), the hook, the caption, the screenshot card's "wrong name? complain to your operator".

## How it works (the name comes from the SIM's KYC record, not an app)

6. **TRAI, Recommendations on Introduction of Calling Name Presentation (CNAP), 23 Feb 2024** —
   https://trai.gov.in/sites/default/files/2024-11/Recommendation_23022024_0.pdf
   - para 2.23: the originating provider supplies "the telephone number as well as name of the calling party"; para
     2.28–2.30: the name from the Customer Acquisition / Application Form (CAF), "verified against Government recognized
     identity proofs"; para 1.7: third-party apps use crowd-sourced data that "may not be reliable"; para 2.14 and
     2.22(a): purpose — curbing fraudulent and spam calls.
7. **TRAI response to DoT's back-reference, 28 Oct 2025** —
   https://www.trai.gov.in/sites/default/files/2025-10/Response_CNAP_28102025_0.pdf (and TRAI PR No. 122 of 2025,
   https://www.trai.gov.in/sites/default/files/2025-10/PR_No.122of2025.pdf)
   - para 2.4: each operator keeps "a database containing subscriber's name against the telephone number"; the receiving
     network fetches the name from the calling operator's database and presents it; para 2.2: DoT wanted CNAP "by
     default". History only; the 13 Oct 2026 circular is the rule.
8. **TelecomTalk, 29 Dec 2025** — https://telecomtalk.info/cnap-truecaller-why-indias-new-caller-id/1003059/
   - CNAP "displays the registered name of the caller, sourced from telecom KYC records collected when a SIM is issued";
     unlike app-based caller ID, it does not rely on "contact syncing, or user-generated labels".
   Supports: scene 3 (YOUR CALL → OPERATOR'S KYC RECORD → THEIR SCREEN; apps = names other users saved).

## The catch: the name is the SIM owner's, not proof of who is talking

9. **Outlook Business, 5 Sep 2025** —
   https://www.outlookbusiness.com/corporate/whose-name-should-show-up-on-caller-id-telcos-ask-govt-for-guidance
   - "CNAP uses the details from the customer acquisition form (CAF) for caller identification, rather than the actual
     user's name"; operators asked whether a family or business connection should show the buyer or the user.
10. **The Logical Indian, 11 Mar 2026** —
    https://thelogicalindian.com/beyond-the-caller-id-five-critical-things-that-cnap-wont-tell-you-about-unknown-calls/
    - CNAP takes the name from the CAF and KYC records; with a mule SIM, "CNAP will show a verified name that belongs to
      an innocent person".
   Supports: scene 4 ("SIM in your father's name? His name shows"; "your SIM in someone else's hand → your name on their
   calls"; NAME ≠ PROOF). Family example is the reel's own illustration of the CAF rule (source 9).

## The risk and the law

11. **The Telecommunications Act, 2023, s.42 (bare Act, AdvocateKhoj)** —
    https://www.advocatekhoj.com/library/bareacts/telecommunications/42.php
    - s.42(3): "Whoever, -" … (e) "obtains subscriber identity modules or other telecommunication identifiers through
      fraud, cheating or personation;" … "shall be punishable with imprisonment for a term which may extend to three
      years" or "with fine which may extend up to fifty lakh rupees, or with both."
    - s.42(6): an abettor or conspirator "be punished with the punishment provided for the offence" if the act is
      committed in consequence; s.42(7): "all offences specified under this section shall be cognizable and
      non-bailable".
    (The India Code PDF used for the IMEI version could not be opened by the fetcher in this run; the same Act text was
    read on the bare-Act page above and matches the Ministry's own summary in source 12.)
12. **The Tribune (ANI), 4 Mar 2025 — Ministry of Communications statement** —
    https://www.tribuneindia.com/news/business/department-of-telecommunications-dot-says-on-job-to-prevent-misuse-of-telecom-resources
    - "Section 42 (3) (e) prohibits a person from obtaining subscriber identity modules … through fraud, cheating or
      impersonation"; up to three years, fine up to ₹50 lakh, or both; s.42(6) same punishment for abettors; s.42(7)
      cognizable and non-bailable; "some persons procure SIM cards in their name and give them to others for using.
      Sometimes the persons to whom the SIM has been given, misuses it for cyber-frauds, making the original user also
      an offender."
13. **Digit, 21 Sep 2026** —
    https://www.digit.in/news/general/is-a-sim-registered-in-your-name-being-misused-dot-warns-users-here-is-how-to-check.html
    - DoT cautioned users against "sharing SIM cards registered in their names"; quotes a DoT post of 21 Sep 2026:
      "Such violations may attract up to 3 years' imprisonment and a fine of up to ₹50 lakh"; check the connections
      issued in your name on the Sanchar Saathi portal or app and report numbers you don't recognise.
   Supports: scene 5 (a SIM in your name given away and misused → you can become an offender too), the law card
   (s.42(3)(e)), the abetment row (s.42(6)), the caption's s.42(7).

## The one-minute check

14. **Business Today, 4 Dec 2025** —
    https://www.businesstoday.in/technology/news/story/sanchar-saathi-app-reveals-how-many-sim-cards-have-been-issued-in-your-name-504958-2025-12-04
    - "Users log in with any active mobile number and complete an OTP verification"; the app shows the SIM cards
      associated with the same identity; an unrecognised number can be marked "Not My Number" and is then blocked.
   Plus source 13 (portal or app). Supports: scene 7 (mock list, OTP, "Not my number") and the screenshot card.
   No government or portal logo is shown; the mock screen is generic and masked.

## Opened, not used
- Vikaspedia, Sanchar Saathi portal page — body text did not load.
- Deccan Herald CNAP report — did not load. The CNAP circular PDF (source 4) and the DoT caution PDFs on
  sancharsaathi.gov.in — not readable by the fetcher.
- SIM-swap and e-SIM fraud reports (trend scan) — different topic; see trends.md.
