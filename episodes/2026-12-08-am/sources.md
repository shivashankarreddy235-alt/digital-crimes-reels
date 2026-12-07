# EP29 sources — Can police read your WhatsApp? (Forensics File)

Every legal section, technical claim and number in the reel and caption, with the pages opened (7 Dec 2026, evening
build). Quotes are short extracts.

## Technology — WhatsApp

**End-to-end encryption; WhatsApp can't read the messages** (scene 2, caption)
- WhatsApp Privacy Policy (non-EEA version, which covers India; "Effective January 4, 2021", page © 2026):
  https://www.whatsapp.com/legal/privacy-policy?lang=en — opened. "End-to-end encryption means that your messages are
  encrypted to protect against us and third parties from reading them."
- Meta Engineering, "Deploying key transparency at WhatsApp" (13 Apr 2023, updated 20 Nov 2025):
  https://engineering.fb.com/2023/04/13/security/whatsapp-key-transparency/ — opened. "Nobody – not even WhatsApp – has
  access to those private keys."; each contact has a security page with "a QR code and a 60-digit number".
  Supports: "locked on your phone, unlocked only on theirs"; WhatsApp's server sees only scrambled data.

**Delivered messages are deleted from WhatsApp's servers; undelivered ones kept encrypted up to 30 days** (data card, scene 3)
- WhatsApp Privacy Policy (above), "Your Messages": "We do not retain your messages in the ordinary course of providing
  our Services to you."; "Once your messages are delivered, they are deleted from our servers."; an undelivered message
  is kept "in encrypted form on our servers for up to 30 days as we try to deliver it."; "If a message is still
  undelivered after 30 days, we delete it." (The policy also says forwarded media may be stored "temporarily in
  encrypted form" — not mentioned in the reel.)

**What WhatsApp may share under legal process: account and log information, not chats** (masked mock record, scene 4)
- WhatsApp Privacy Policy (above): Account Information — "your mobile phone number and basic information (including a
  profile name of your choice)", optional "profile picture and "about" information"; Usage and Log Information —
  "whether you are online, when you last used our Services (your "last seen")"; Device and Connection Information —
  "IP address" among others. "Law, Our Rights, And Protection": "We access, preserve, and share your information" when
  it has "a good-faith belief that it is necessary to: (a) respond pursuant to applicable law or regulations, legal
  process, or government requests".
- EFF Surveillance Self-Defense, "How to: Use WhatsApp" (last reviewed 10 Mar 2026): https://ssd.eff.org/module/whatsapp
  — opened. Metadata is not covered by the encryption: "while that doesn't include the contents of messages, it does
  include other information" — "phone number, logs of how often you use WhatsApp, IP addresses, device identifiers".
  So the reel says "may share account details and logs — not your chats". The record on screen is a mock with masked,
  invented values.
- Not read: WhatsApp's own law-enforcement FAQ (faq.whatsapp.com/444002211197967) — the site refused automated
  fetching (robots), so its exact list ("basic subscriber records" etc.) is not quoted anywhere.

**The chats live on the phones: yours and the other person's** (scene 5)
- EFF SSD (above): "those you are chatting with can log or take screenshots of your conversation"; also "someone
  physically accessing your phone to see the messages on your device"; "anyone you chat with can also back up their
  chats". Backups are not discussed in the reel.

**The one-minute check: open a chat, tap the name, tap Encryption (QR code + 60-digit number)** (mock screen, scene 8)
- EFF SSD (above): "To verify, tap on their name (or phone number) at the top, then on the next screen, tap
  "Encryption.""; the screen is titled "Verify Encryption"; "scanning a QR code or comparing a 60 digit number";
  "End-to-end encryption was automatically verified." may show.
- Meta Engineering (above): "security code verification feature available under a user's contact info"; "a QR code
  and a 60-digit number". The 60 digits and the QR pattern on screen are invented.

## Law

**Bharatiya Nagarik Suraksha Sanhita, 2023 — Section 105 (recording of search and seizure)** (the one law card)
- Bare Act, AdvocateKhoj: https://www.advocatekhoj.com/library/bareacts/bharatiyanagarik2023/105.php — opened.
  Recorded "through any audio-video electronic means preferably mobile phone"; covers the list of things seized and
  its signing by witnesses; "the police officer shall without delay forward such recording to the District
  Magistrate, Sub-divisional Magistrate or Judicial Magistrate of the first class".
- LiveLaw, Justice Narayana Pisharadi (former Kerala HC judge), 19 Jan 2025:
  https://livelaw.in/articles/recording-of-search-and-seizure-electronic-mode-section-105-bnss-281366 — opened; reproduces
  s.105 in full: "The process of conducting search of a place or taking possession of any property, article or thing
  under this Chapter or under section 185, including preparation of the list of all things seized in the course of such
  search and seizure and signing of such list by witnesses, shall be recorded through any audio-video electronic means
  preferably mobile phone and the police officer shall without delay forward such recording to the District Magistrate,
  Sub-divisional Magistrate or Judicial Magistrate of the first class". The article says s.105 applies to procedures
  "under Chapter VII or under Section 185". The law card carries that scope line.

**Bharatiya Sakshya Adhiniyam, 2023 — Section 63(4) and the Schedule certificate (hash value)** (scene 7 visual, caption; no second law card)
- Bare Act, The Schedule [See section 63(4)(c)], AdvocateKhoj:
  https://www.advocatekhoj.com/library/bareacts/bharatiyaaakshya2023/b.php — opened. Part A "(To be filled by the
  Party)", Part B "(To be filled by the Expert)"; both: "I state that the HASH value/s of the electronic/digital record/s
  is ____, obtained through the following algorithm:-" SHA1 / SHA256 / MD5 / Other; "(Hash report to be enclosed with
  the certificate)".
- LiveLaw, 28 May 2026, Pune Bar Association v. Union of India, 2026 LiveLaw (SC) 551 (order of 22 May 2026, CJI Surya
  Kant, Joymalya Bagchi J., Vipul M. Pancholi J.):
  https://www.livelaw.in/top-stories/supreme-court-rejects-challenge-to-s634-bsa-mandating-hash-value-disclosure-for-electronic-evidence-535950
  — opened. Upheld s.63(4); the Schedule requires "in Part A, details including the hash value of the electronic record,
  and in Part B, certification by an expert"; hash value "synonymous with an electronic fingerprint".
- SCC Online's report of the same ruling (scconline.com, 8 Jul 2026) could not be opened this run (fetch blocked); EP09
  (27 Nov) had opened it. Not relied on.

## Considered and left out
- **BNSS s.94** (summons or written order to produce a document or thing, including communication devices): the bare-Act
  pages (AdvocateKhoj, India Code PDF) could not be opened this run, and the Kerala High Court held on 24 Nov 2026
  (LiveLaw, https://www.livelaw.in/high-court/kerala-high-court/kerala-high-court-self-incriminate-section-94-bnss-mobile-phone-produce-559756,
  opened) that s.94 "cannot be invoked to compel an accused to produce documents or other things which would incriminate
  him" (Art. 20(3)). Too nuanced for 40 s and unverified against the bare text this run: not in the reel or caption.
- Whether police can make a person unlock a phone: contested; not in the reel.
- Meta's India government-request numbers: page not readable (needs scripts); no number used.
- Chat backups (cloud, end-to-end encrypted backup option): left out — one idea, and nothing in the reel suggests hiding
  or deleting anything.

## News (trend scan; not on screen)
- See `trends.md`: The420 (4, 6, 7 Dec 2026), Reuters via TimesLIVE (2 Dec 2026), LiveLaw (24 Nov and 23 Oct 2026),
  Bar & Bench (7 Apr 2026), The Wire (31 Oct 2025, SC directions on advocates' devices under s.94 BNSS — background only).
