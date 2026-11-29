# EP15 sources — Your phone's 15-digit ID: IMEI, blocking a stolen phone, and why changing an IMEI is a crime

Every page below was opened in this run (29 Nov 2026). Quotes are short; the rest is paraphrase.

## The law

1. **The Telecommunications Act, 2023 (Act 44 of 2023), India Code PDF** —
   https://indiacode.nic.in/bitstream/123456789/20101/1/A2023-44.pdf
   - s.2(r): "telecommunication identifier" means "a series of digits, characters and symbols, or a combination thereof",
     used to identify uniquely a user, a service, a network, network elements, **telecommunication equipment** or an
     authorised entity. (Printed as 2(r), with no "(1)".)
   - s.42(3): "Whoever, —" … (c) "tampers with telecommunication identifiers;" … (e) obtains SIMs or other
     telecommunication identifiers through fraud, cheating or personation; (f) "wilfully possesses radio equipment
     knowing that it uses unauthorised or tampered" telecommunication identifiers — "shall be punishable with
     imprisonment for a term which may extend to three years", or a fine "up to fifty lakh rupees, or with both".
   - s.42(6): abetting, attempting or conspiring — the abettor gets the punishment for the offence if it is committed as a
     result.
   - s.42(7): all offences under section 42 are cognizable and non-bailable (the text says "notwithstanding" the CrPC,
     1973; BNSS 2023 has since replaced the CrPC — stated in the caption only as "cognizable and non-bailable").
   Supports: the law card (s.42(3)(c): up to 3 years, fine up to ₹50 lakh, or both), the caption's s.42(3)(c), (6), (7)
   and the outro's "Laws cited".

2. **PIB factsheet "IMEI Tampering", 23 Sep 2026** — https://pib.gov.in/FactsheetDetails.aspx?Id=151039 (and the
   Malayalam version, https://pib.gov.in/FactsheetDetails.aspx?Id=151044, same content)
   - "Section 42(3)(c) prohibits tampering with telecommunication identifiers"; s.42(3)(e) SIMs by fraud; s.42(6) abettors
     liable to the same punishment; s.42(7) "cognizable and non-bailable"; up to three years, fine up to ₹50 lakh, or
     both. Tampering covers intentionally removing, obliterating, changing or altering an IMEI.
   - Citizens: dial *#06# to see the IMEI; verify it on Sanchar Saathi (portal or app: brand, model, manufacturer) or SMS
     "KYM <15-digit IMEI number>" to 14422; buy from authorised sellers; repairs at authorised service centres.
   - Lost or stolen: (1) police report, keep a copy; (2) duplicate SIM from the operator — SMS is restricted for 24 hours
     after a re-issued SIM is activated (TRAI), so wait 24 hours before the Sanchar Saathi request; (3) block on the
     Sanchar Saathi (CEIR) portal or app with the police report and ID proof → Request ID; (4) recovered: tell the police
     first, then unblock with the Request ID.
   - Manufacturers and importers must register IMEIs before first sale / import (Device Setu–ICDR portal).
   - Does **not** say that buying or owning a phone with a tampered IMEI is itself an offence → the reel does not say so;
     it only tells a buyer to check (KYM).
   Supports: the IMEI-ID link to s.42(3)(c), the block steps, the *#06# check, the KYM row on the screenshot card.

   Not readable in this run: the two DoT caution PDFs on sancharsaathi.gov.in ("Cautions Citizens about Consequences of
   IMEI Tampering…" — HTTP 4xx; "…Manufacturers, Importers and Resellers…" — URL too long for the fetcher). Nothing
   from them is used.

## How CEIR blocking and tracing work

3. **CEIR Mobile User Manual (English v02), DoT** —
   https://ceir.sancharsaathi.gov.in/HelpDocuments/English/CEIR_Mobile_User_Manual_English_v02.pdf
   - 1.3: "Reported mobile device will be blocked across all the service provider networks."
   - 1.3(iv): "If the stolen device is used with any SIM, the details of user will be recorded and shared with police
     authorities for tracing."
   - 2.1 to block: police complaint (FIR/LR), ID proof, invoice (optional), a SIM for your number for the OTP → an
     18-digit Request ID; keep it. 2.2 unblock with the Request ID. 3: KYM by SMS ("KYM <IMEI>" to 14422), app or web —
     shows the device details, or that it is invalid or blocked.
   - Dated (2022 data, old ceir.gov.in host); the live portal is ceir.sancharsaathi.gov.in
     (https://ceir.sancharsaathi.gov.in/Home/index.jsp lists Block / Unblock / Check status — opened).
   Supports: "blocked on every network", "used with any SIM → details shared with police for tracing", the Request ID.

4. **IANS, 29 Nov 2026** (Mann Ki Baat, 140th episode) —
   https://ianslive.in/sanchar-saathi-helped-recover-over-14-lakh-lost-phones-prevented-cyber-fraud-worth-crores-says-pm-modi--20261129115728
   - The PM: "more than 14 lakh lost mobile phones have been recovered so far and returned to their owners"; with the IMEI
     submitted after a police complaint, "no one will be able to use the phone, even if they insert a new SIM card";
     police can track it when a SIM is inserted; over ₹5,000 crore of potential losses prevented.
5. **DD India, 29 Nov 2026, 12:53 PM IST (credited PIB)** —
   https://ddindia.co.in/2026/11/over-14-lakh-lost-mobile-phones-recovered-through-sanchar-saathi-pm-modi/
   - Same figures: "more than 14 lakh missing devices have been traced and returned to their owners".
6. **The420, 29 Nov 2026** —
   https://the420.in/sanchar-saathi-helps-recover-over-14-lakh-lost-phones-prevents-rs-5000-crore-cyber-fraud-losses-pm-modi/
   - Same figures ("traced and returned to their rightful owners nationwide").
   Supports: the data card "14 LAKH+ lost phones traced and returned · Mann Ki Baat, 29 Nov 2026 (DD India)" and the
   hook's "a new SIM won't hide it". The ₹5,000 crore figure is about fraud reporting (Chakshu-type reports), not IMEI
   blocking, so it is not used.
   Opened but not used (different events): Gulf News, 30 Sep 2025 ("one phone a minute", 6 lakh+) —
   https://gulfnews.com/world/asia/india/one-phone-a-minute-sanchar-saathi-brings-lost-mobiles-back-to-families-1.500289112 ;
   News On AIR, 28 Aug 2026 (77,692 phones recovered in July 2026) —
   https://newsonair.gov.in/communications-minister-jyotiraditya-scindia-hails-record-recovery-of-lost-mobile-handsets/

7. **India TV News, 20 Jul 2025** —
   https://www.indiatvnews.com/technology/news/bought-used-phone-a-simple-sms-can-confirm-if-it-s-stolen-to-avoid-major-loss-2025-07-20-999703
   - The IMEI is "usually written on the phone's box"; dial *#06# to show the 15-digit IMEI; KYM SMS example.
   Supports: "it's also on the box" in the check scene.

## What an IMEI is

8. **IETF RFC 7254 (May 2014), "A Uniform Resource Name Namespace for the GSMA and the IMEI"** —
   https://www.rfc-editor.org/rfc/rfc7254.html
   - "The IMEI is 15 decimal digits long"; the 8-digit TAC "identifies the type of the Mobile Equipment" (the model);
     the 6-digit serial number "uniquely identifies each Mobile Equipment device within the TAC"; the last digit is a
     check / spare digit; managed by the GSMA; the IMEI "is permanently assigned to the mobile device" and is "not
     modified when the ownership of the mobile device changes"; "the IMEI identifies the mobile device".
9. **TÜV SÜD, "IMEI number structure"** —
   https://www.tuvsud.com/en-gb/services/product-certification/imei-numbers/number-structure
   - TAC = first 8 digits, serial = 6, the fifteenth is a check digit "calculated from the other fourteen digits … using
     the Luhn formula".
   Supports: the 8 + 6 + 1 diagram ("MODEL · THIS PHONE · CHECK"), "SIM = your number, IMEI = your phone" (the IMEI
   belongs to the device, so changing the SIM does not change it).
   Not used: dual-SIM phones showing two IMEIs — no page opened in this run states it, so the reel does not say it.
   GSMA's own IMEI page returned an error.

## Dropped or kept off screen
- "IMEI tampering is non-bailable": true (s.42(7)) but kept to the caption, so the law card stays one plain idea.
- Buying a tampered phone as an offence: not stated by any source → not said. s.42(3)(f) (wilfully possessing radio
  equipment knowing it uses tampered identifiers) is in the Act but not explained on screen, to avoid overstating it.
- How IMEIs are changed: never shown or described (explain, never enable).
- The ₹5,000 crore figure (fraud reports) and per-month recovery figures: not needed for one idea.
