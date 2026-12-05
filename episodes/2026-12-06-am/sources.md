# EP25 sources — "Nothing to hide?" (3 privacy myths), opened 5 Dec 2026, 6:45–7:10 PM IST

Every claim on screen, in the voice and in the caption, with the page opened this run and what it supports.

## Myth 1 — Incognito
- **Incognito stops the device keeping your history, but websites, your network (school, employer) and your internet
  provider may still observe your activity.** VERIFIED (primary: Google's own help page).
  Google Chrome Help, "Browse in Incognito mode": "After your Incognito session ends, Chrome doesn't retain site data or a
  record of the sites you visited." / "Websites you visit, including Google sites, and organizations that manage your
  network, like your school, employer, or internet service provider, may be able to observe your activity in Incognito."
  Also: bookmarks and downloads are kept.
  Sources: https://support.google.com/chrome/answer/95464 ; https://support.google.com/chrome/answer/9845881 (same article)
  - Script: "website और internet provider देख सकते हैं" / on screen "may still see" (Google's "may be able to observe").

## The trail — the provider's record (IPDR) and the data card
- **Internet providers must keep CDR/IPDR for at least two years (was one year).** VERIFIED (primary).
  DoT, Access Services Wing, letter No. 20-271/2010 AS-I (Vol.-III), 21.12.2021, to all Unified Licensees, amending the
  Unified Licence: Part-II, Chapter IX (Internet Service), clause 7.1 — "The Licensee shall maintain CDR/IPDR for Internet
  including Internet Telephony Service for a minimum period of two years." (earlier "one year"); clause 7.2 (log-in/log-out
  details) also two years; clause 39.20 records archived for at least two years.
  Source: https://dot.gov.in/sites/default/files/21122021%20UL%20CDR%20two%20years.pdf?download=1
  Reputable second source (verified in EP07's sources, 26 Nov 2026, and not re-opened this run: the page needed a
  permission that was not available): Communications Today, 24 Dec 2021; Deccan Herald.
- **The fields on the mock IPDR screen** (subscriber name, contact number, source IP and port, destination IP and port,
  start/end time) follow DoT's "Revised IPDR format" (16 Nov 2021), as verified in EP07's sources.md (26 Nov 2026). Every value on
  screen is masked or invented; MOCK tag on screen.

## Myth 2 — deleted means gone
- **"Delete for me" removes your copy only; the recipient's chat keeps it.** VERIFIED (primary: WhatsApp Help Center).
  WhatsApp FAQ, "How to delete messages" (Android): "You can delete your copy of messages you've sent or received from your
  phone." / "This has no impact on your recipients' chats." / "Your recipients will still see the messages in their chat
  screen." Delete for everyone: "Recipients might see your message before it's deleted or if deletion wasn't successful."
  / "You won't be notified if deleting for everyone wasn't successful." / iOS recipients "might still have media you sent
  saved to their Photos". Time limit: two days.
  Source: https://faq.whatsapp.com/1370476507114859/?cms_platform=android
  - Script: "भेजी हुई photo उनके phone में रह सकती है" (can stay) — true for Delete for me, and possible even after
    Delete for everyone (seen before deletion / failed deletion / saved media).
- **Google Photos keeps deleted items in the bin/trash for 30 days** (backed-up items, and items not backed up on
  Android 11+). VERIFIED (primary). "If you delete a photo or video that's backed up in Google Photos, it will stay in your
  trash for 30 days." Same sentence on the en-US, en-GB and en-IN pages (an older search snippet said 60 days; the live
  pages say 30). Deleted items "aren't automatically removed from" Blogger, Drive, Gmail, YouTube (not used on screen).
  Sources: https://support.google.com/photos/answer/6128858?hl=en ; …?hl=en-GB ; …?hl=en-IN
  - Used only on the screenshot card.

## Myth 3 — apps can't see my contacts
- **An app you give the Contacts permission can read your contacts (the whole list), unlike the new picker that shares
  only the contacts you choose.** VERIFIED (primary: Android Developers).
  Android Developers blog, "Contact Picker: Privacy-First Contact Sharing" (26 Mar 2026): apps "relied on the broad
  READ_CONTACTS permission. While functional, this approach often granted apps more data than necessary"; the new Contact
  Picker (Android 17) "allows users to grant apps access only to the specific contacts they choose."
  Source: https://developer.android.com/blog/posts/contact-picker-privacy-first-contact-sharing
  Google Play Console Help, "Understanding Restricted Permissions with minimum scope alternatives": apps targeting Android
  17+ "may only request the READ_CONTACTS permission if the Android Contact Picker is not sufficient"; compliance from
  27 Jan 2027 (not on screen). Source: https://support.google.com/googleplay/android-developer/answer/16935362?hl=en
  - Script: "एक Allow, और app पूरी list पढ़ सकता है" (can read) — not "uploads it". The mock shows the contacts landing in a
    "What Torch+ can read" panel, not on a server. "Torch+" is an invented app (DRAMATISED tag).
- **"An app asking for permissions it doesn't need is a red flag."** VERIFIED (reported advisory).
  Free Press Journal, 12 Mar 2026: Mumbai Cyber Police advisory on flashlight, cleaner, free VPN and keyboard apps — "If an
  app asks for permissions it doesn't logically need, that's a red flag."; a flashlight app asking for contacts,
  microphone, location and storage is named as a warning sign.
  Source: https://www.freepressjournal.in/mumbai/mumbai-cyber-alert-police-warn-against-flashlight-cleaner-free-vpn-and-keyboard-apps-misusing-mobile-permissions
  - On screen paraphrased, attributed "Mumbai Cyber Police advisory, Mar 2026".

## The one-minute check — Permission manager → Contacts
- **Path and options.** VERIFIED (primary: Android Help). "Change app permissions on your Android phone": Settings →
  Security & Privacy → Privacy → Permission manager → tap a permission type (e.g. Contacts) → tap an app → Allow / Don't
  allow. Per app: Settings → Apps → the app → Permissions. Pixel-oriented; menu names vary by phone maker (said on screen).
  Source: https://support.google.com/android/answer/9431959?hl=en

## The law card — privacy is a fundamental right
- **K.S. Puttaswamy (Retd.) v. Union of India, decided 24 Aug 2017: a nine-judge bench unanimously held that privacy is a
  fundamental right, within Article 21 (life and personal liberty) and Part III; M.P. Sharma and Kharak Singh overruled.**
  VERIFIED (two reputable sources).
  Supreme Court Observer: "In a historic decision delivered on August 24th 2017 … the Bench unanimously recognised a
  fundamental right to privacy of every individual guaranteed by the Constitution, within Article 21 in particular and Part
  III on the whole." / "The decisions in M.P. Sharma and Kharak Singh were overruled."
  Source: https://www.scobserver.in/court-case/fundamental-right-to-privacy
  Columbia Global Freedom of Expression: Date of decision August 24, 2017; "A nine-judge bench of the Supreme Court of India
  held unanimously that the right to privacy was a constitutionally protected right in India"; "the Constitution guaranteed
  the right to privacy as an intrinsic part of the right to life and personal liberty under Article 21."
  Source: https://globalfreedomofexpression.columbia.edu/cases/puttaswamy-v-india
  - NOT opened: the Supreme Court's own judgment PDF (main.sci.gov.in needed a permission that wasn't available;
    digiscr.sci.gov.in refused automated reading). So the card paraphrases the holding and quotes nothing; no court
    quote card. Article 21's heading "Protection of life and personal liberty" is the Constitution's own title.
  - Scope note: the right binds the State; the card says what the Court held and does not claim that it lets a viewer
    sue an app.

## Trend-scan and background pages (not on screen)
- IFF, 28 Nov 2026, Astrotalk code analysis (787 apps checked): https://internetfreedom.in/astrotalk-checks-your-phone-for-787-other-apps-we-read-the-code-to-find-out-how/
- FPJ, 26 Nov 2026, Astrotalk's response: https://www.freepressjournal.in/tech/astrotalk-says-it-checks-users-installed-apps-for-security-not-behavioural-profiling
- The420 cyber-crime listing, 5 Dec 2026: https://the420.in/category/cyber-crime/

## Dropped
- "Only rich people get targeted" (planned myth 5): no single primary source states it cleanly — dropped.
- "Deleted chats can be recovered forensically": true in many cases but depends on the device; EP09 covered extraction —
  not used (one idea; no how-to).
- RBI Digital Lending Directions (contacts ban for lending apps): left for EP28 (Mon 7 Dec, 8 PM) so it isn't repeated.
