# EP22 sources — GhostPairing: a hidden linked device reading your WhatsApp

Checked 4 Dec 2026 (morning build). Pages were opened through a fetch agent; quotes are exact from the page text.
Three pages could not be opened this run (fetch permission not answered, or robots.txt unreachable): the PRS PDF and
Income Tax Department copies of the IT Act, and two faq.whatsapp.com pages. Each claim below rests on the pages that
did open; nothing rests on an unopened page.

## The scam (scenes 1–5, screenshot card)

| Claim in the reel | Source (opened) | Used in |
| --- | --- | --- |
| CERT-In issued an advisory on "GhostPairing", rated **high severity** | Deccan Herald (PTI): "Rated as high severity", advisory "issued by the Cert-In on Friday night" — https://www.deccanherald.com/india/indian-cyber-agency-flags-whatsapp-hijack-3837923 · SFLC.in RightsLine guide quotes CERT-In and gives the advisory as CIAD-2025-0055 — https://rightsline.sflc.in/guide/11/whatsapp-ghostpairing-scam-guide/ | Data card "HIGH"; voice scene 5; caption |
| Date: December 2025 | AIR / NewsOnAir, "MeitY issues advisory on GhostPairing cyber campaign targeting WhatsApp accounts", 21 Dec 2025 — https://www.newsonair.gov.in/meity-issues-advisory-on-ghostpairing-cyber-campaign-targeting-whatsapp-accounts · Malwarebytes, 18 Dec 2025 — https://www.malwarebytes.com/blog/news/2025/12/the-ghosts-of-whatsapp-how-ghostpairing-hijacks-accounts | Data card source line "CERT-In advisory, Dec 2025" |
| The lure: "Hi, check this photo", from a trusted contact | Deccan Herald: "Hi, check this photo" from a "trusted" contact, "a link with a Facebook-style preview"; NewsOnAir: "such as Hi, check this photo, from a trusted contact" | Scene 2 (mock chat), voice, caption, screenshot card row 1 |
| The link opens a fake viewer that asks you to "verify" with your phone number | Deccan Herald: fake Facebook viewer prompts users to "verify"; attackers trick users "into entering their phone numbers"; NewsOnAir: the link "leads to a verifying process via phone number"; Malwarebytes: told to "log in with their phone number … to verify before viewing the photo" | Scene 2 (generic fake page, no brand), voice, caption, card row 2 |
| A code is shown; the victim types it into WhatsApp; the attacker's browser is added as a hidden linked device | Deccan Herald: exploits WhatsApp's "link device via phone number" feature; the victim is shown a pairing code "that looks authentic"; the attacker's browser is added "as an additional trusted and hidden device"; Malwarebytes: "a numeric code" the victim is told to "enter into WhatsApp to confirm a login" — "the attacker's preferred approach" | Scene 3, voice, caption, card row 2 |
| No password and no SIM swap needed | Deccan Herald: "without needing password or SIM swaps"; NewsOnAir: "without any password theft or SIM swapping" | Data card rows, voice scene 5, caption |
| It uses WhatsApp's own device-linking feature | Deccan Herald (above); NewsOnAir: "exploit WhatsApp's device-linking feature" | Scene 5 line |
| They can read your chats and message your contacts and groups as you | Deccan Herald: attackers "can read messages that sync to their device, receive new messages in real-time, view photos, videos and voice notes, and they can send messages to the victim's contacts and group chats"; Malwarebytes: "impersonate you in direct and group chats" | Scene 4 (office chats, "SENT AS YOU" — dramatised), voice, caption |
| Warn your contacts; log out every browser you don't use | Malwarebytes: tell contacts not to click "photo" links; "go to Settings → Linked Devices and log out of all browsers and desktops you do not explicitly use" | Screenshot card row 5 |
| Don't click such links even from known contacts; never enter your number on outside sites | Deccan Herald (CERT-In advice): "Do not click suspicious links even if they come from known contacts. Never enter your phone number on external sites claiming to be WhatsApp/Facebook"; NewsOnAir: "check linked WhatsApp device settings regularly" | Screenshot card rows 1–2, caption |

## WhatsApp's own help pages (scene 7, screenshot card)

| Claim | Source (opened) | Used in |
| --- | --- | --- |
| Menu path and log-out steps: Android "Tap > Linked devices" (the ⋮ menu), iPhone "WhatsApp Settings > tap Linked Devices"; "Tap a device." "Tap Log out." | WhatsApp Help Center, "How to unlink a device" — https://whatsapp.com/faq/en/web/28080003 · Android path "Tap more options > Linked devices" also in https://faq.whatsapp.com/1317564962315842?cms_platform=android | Scene 7 (generic mock, no logo), its two path lines, caption, card row 4 |
| The phone-number linking code is meant for linking your own computer: you "enter your phone number on WhatsApp Web to receive a one-time code, which you can use on your phone to enable device linking" | WhatsApp blog, 25 Apr 2023 — https://blog.whatsapp.com/one-whatsapp-account-now-across-multiple-phones · Android Central, 10 Jul 2023 (code shown on the computer, typed into WhatsApp on your primary phone) — https://www.androidcentral.com/apps-software/whatsapp-link-with-phone-number | "The one rule" (voice scene 8, caption, card row 3); scene 3 |
| Up to four linked devices | faq.whatsapp.com/1317564962315842 ("link up to four devices"); WhatsApp blog ("up to four additional devices") | Background only (not on screen) |

Not used: the device-name list and "last active" details (the official pages opened don't describe them, so the mock
shows only an invented device name and "Web"); a "new device linked" notification (not stated on any page opened);
two-step verification (recommended by Malwarebytes and Moneylife, but no page opened says it blocks this trick, so
the reel doesn't suggest it does); the "8-character" code length (only in a 2023 beta report and SFLC; the mock shows
8 boxes with an invented code but the reel never states a length).

## The law (scene 6, caption, outro)

| Claim | Source (opened) | Used in |
| --- | --- | --- |
| IT Act s.66: "If any person, dishonestly or fraudulently, does any act referred to in section 43, he shall be punishable with imprisonment for a term which may extend to three years or with fine which may extend to five lakh rupees or with both." | lawgist.in — https://lawgist.in/information-technology-act-2000/66 · CIS India — https://cis-india.org/internet-governance/resources/section-66-it-act.txt (identical text) | Law card; voice ("तीन साल तक की जेल हो सकती है" — may); caption |
| IT Act s.43(a): a person who, "without permission of the owner", "accesses or secures access to such computer, computer system or computer network or computer resource" is "liable to pay damages by way of compensation" | Verified from the Income Tax Department copy of the IT Act by the EP14 run (29 Nov 2026; episodes/2026-11-29-pm/sources.md) and the EP06 run (PRS copy); this run's re-open of those two pages was refused (fetch permission), and no amendment to s.43 was found in this run's search of the last 30 days | Law card wording "without permission"; caption |
| IT Act s.66C: "Whoever, fraudulently or dishonestly make use of the electronic signature, password or any other unique identification feature of any other person, shall be punished with imprisonment of either description for a term which may extend to three years and shall also be liable to fine which may extend to rupees one lakh." | lawx.in — https://lawx.in/acts/section/17/224/2230 · UNODC SHERLOC — https://sherloc.unodc.org/cld/fr/legislation/ind/the_information_technology_act_2000/chapter_xi/sections_66c66d/sections_66c-66d.html | Caption only, as "may also apply, depending on the facts" |
| IT Act s.66D: "Whoever, by means of any communication device or computer resource cheats by personation, shall be punished with imprisonment of either description for a term which may extend to three years and shall also be liable to fine which may extend to one lakh rupees." | UNODC SHERLOC (above) | Caption only, as "may also apply" (e.g. when messages sent as you are used to cheat) |

Accuracy notes: the law card says "done dishonestly or fraudulently" because s.66 needs that; it gives the full
punishment ("up to 3 years in jail, or a fine up to ₹5 lakh, or both") and the voice says "हो सकती है" (may).
s.66C and s.66D are described as possibly applying, not as the offence in every case. No FIR, case or person is shown.

## Why today (trends.md)

- Reuters via TimesLIVE, 2 Dec 2026 — WhatsApp resists India's SIM-binding order; the order would also "periodically log
  out WhatsApp users on computers"; 31 Dec ultimatum — https://www.timeslive.co.za/news/sci-tech/2026-12-02-whatsapp-resists-india-order-to-disable-app-after-sim-removal/
  (review email only; not in the reel or the caption).

## On screen, invented (DRAMATISED / MOCK SCREEN)

"Neha (Sales)", the chat names (Accounts Team, Directors, Vendor · Payments, HR · Payroll), "photo-view●●●.com",
"+91 98●●● ●●●●●", the code RQ7K-M29X, "Google Chrome (Windows)" / "Desktop app (Mac)", the "Release the vendor payment
today" message. No real person, company, number, domain, logo or case. No step that would help anyone run the trick.
