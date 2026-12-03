# EP21 sources (opened 3 Dec 2026, evening build)

Every legal and factual point in the reel and caption, the page it was checked on, and what that page supports.
Quotes are short; long passages are paraphrased.

## Law (primary)

1. **Bharatiya Sakshya Adhiniyam, 2023 — official text (India Code, as on 6 Oct 2025)** —
   https://www.indiacode.nic.in/bitstream/123456789/20063/1/aa202347.pdf
   - s.2(1)(d), "document": the definition ends "and includes electronic and digital records"; illustration (vi) lists an
     electronic record on a "laptop or smartphone". → "“Document” includes electronic and digital records: BSA s.2(1)(d)".
   - s.61: "Nothing in this Adhiniyam shall apply to deny the admissibility of an electronic or digital record in the
     evidence on the ground that it is an electronic or digital record and such record shall, subject to section 63, have
     the same legal effect, validity and enforceability as other document." → the law card (Section 61), paraphrased:
     "An electronic or digital record — like your photo file — can't be refused as evidence just because it is digital. It
     has the same legal effect as other documents, subject to section 63." (The words "like your photo file" are our
     example, not the Act's.)
   - s.63(1), (4) and the Schedule: information in an electronic record is deemed a document if s.63's conditions are met;
     a certificate in the Schedule's form goes with it, and the Schedule asks for the record's hash value
     (SHA1/SHA256/MD5). → "A photo file can be evidence: BSA s.61, s.63" (screenshot card) and the caption. Not shown as a
     card (EP09, 27 Nov, did that).
2. **Supreme Court, Pune Bar Association v. Union of India, W.P.(C) 599/2026, order 22 May 2026** (CJI Surya Kant,
   Bagchi and Pancholi JJ.) — https://www.livelaw.in/pdf_upload/2026/05/27/pune-bar-association-v-union-of-india-676590.pdf ;
   report: https://www.livelaw.in/top-stories/supreme-court-rejects-challenge-to-s634-bsa-mandating-hash-value-disclosure-for-electronic-evidence-535950
   - Checked for a court quote card. Para 4: "Hash value of an electronic data is synonymous with an electronic
     fingerprint …". Not used: EP09 used this line on 27 Nov, and the order was disposed of at the admission stage with the
     question of law kept open (para 7) — so no "upheld" claim anywhere.
   - No Indian ruling on photo EXIF metadata as such was found (searches on LiveLaw / High Court sites), so **no court
     quote card** in this reel.

## Technology

3. **GPS.gov, "GPS Accuracy"** (U.S. government) — https://www.gps.gov/node/70 (canonical https://www.gps.gov/gps-accuracy)
   - "GPS-enabled smartphones are typically accurate to within a 4.9 m (16 ft.) radius under open sky"; "their accuracy
     worsens near buildings, bridges, and trees." → data card "≈ 5 m — Phone GPS, typically, under open sky. Less exact
     near buildings and trees."; voice "करीब पाँच मीटर तक"; "Under open sky: close enough to find the building." (the map
     is labelled ILLUSTRATION · not to scale).
4. **CIPA DC-008-2016, "Exchangeable image file format for digital still cameras: Exif Version 2.31"** —
   https://people.cs.umass.edu/~liberato/courses/2017-spring-compsci365/files/DC-008-Translation-2016-E.pdf
   - Tags Make (manufacturer), Model, DateTimeOriginal (date and time the original image was generated) and the GPS Info
     IFD (GPS attribute information). → "Exif standard (CIPA DC-008): date & time, make, model, GPS tags"; the TAKEN /
     PHONE / LOCATION rows.
5. **ExifTool, GPS tags** (last revised 14 Jun 2026) — https://exiftool.org/TagNames/GPS.html
   - GPSLatitude / GPSLongitude (with Ref tags), GPSAltitude, GPSTimeStamp, GPSDateStamp; "part of the EXIF standard,
     and are stored in a separate IFD within the EXIF information." → "GPS lat / GPS long" rows on the mock evidence screen.
6. **Apple, Personal Safety User Guide — "Manage location metadata in Photos"** —
   https://support.apple.com/guide/personal-safety/ips0d7a5df82
   - Location coordinates "are embedded into each photo and video"; people you share with "may be able to access the
     location metadata and learn where it was taken"; location metadata "can be collected only if your Camera app has
     access to Location Services"; "Go to Settings > Privacy & Security > Location Services > Camera, then tap Never";
     when sharing: Share → "Options" → "Turn off Location". → "only if camera location is ON"; the iPhone path on the check
     screen and the screenshot card; "The original file … can carry it".
7. **Google Photos Help — "Change your camera location settings"** — https://support.google.com/photos/answer/9921876
   - Steps: open your camera's settings, turn the setting off; the setting's name varies by maker — "Save location"
     (Google, Motorola, Sony), "Location tags" (Samsung), "Location tag" (Nokia), "Store location data" (OnePlus), and
     others. → "Android: camera settings → “Save location” (on some phones “Location tags”) → off"; the mock settings
     screen (generic, no brand).
8. **Pixel Camera Help — "Change your Camera app settings"** — https://support.google.com/pixelcamera/answer/2838995?hl=en
   - "Turn off photo & video location stamps": Camera → Settings → More settings → "Turn off Save location". → same.
9. **Google Photos Help — "Understand, find & edit your photos' locations"** —
   https://support.google.com/photos/answer/6153599?hl=en
   - "Your photo may have a location if your device's camera saves your location with the photo …"; camera-added
     location sharing "doesn't affect photos or videos you share outside of Google Photos, such as when you download and
     email them to someone." → "Email attachment — its data can go too"; "Not every app removes it."
10. **Google Photos Help — "How Google Photos protects your location data"** —
    https://support.google.com/photos/answer/11190100?hl=en
    - "Even if you don't include a location when you share with other people, they may be able to guess based on
      landmarks in your photo or video." → screenshot card row 6 "Landmarks in the photo can still give the place away."
11. **MacRumors, 4 Dec 2023, "WhatsApp Now Lets You Send Photos and Video in Original Quality"** —
    https://www.macrumors.com/2023/12/04/whatsapp-send-photos-video-original-quality/
    - Sharing as a file (Document → Photo or Video) "avoids compression altogether", "preserving their original quality".
      → "Sent as a “document”: its data can go too" (the original file is sent). Supporting, not official:
      https://flaviocopes.com/exif-metadata-privacy/ (12 Aug 2026: WhatsApp "send as document": preserved; email
      attachments: "full EXIF, untouched"). WhatsApp's own help pages don't say what happens to metadata, so the reel says
      "can go too" and never says that a normal WhatsApp photo is safe.

## Forensics

12. **SWGDE, Best Practices for Image Authentication, 18-I-001, Version 2.0 (3 Mar 2025)** —
    https://www.swgde.org/wp-content/uploads/2025/03/2025-03-03-Best-Practices-for-Image-Authentication-18-I-001-2.0.pdf
    - Section 7: authentication should "incorporate both image content and image structure"; structure includes "An
      examination of the metadata", listing "Camera make/model/serial number", "Date/time of creation or alteration",
      "Global Positioning System (GPS) coordinates/elevation" and "Exchangeable image file format (EXIF) information";
      metadata "can be limited, absent, or altered". Section 9: practitioners "should take care not to overstate results".
      → "Investigators read it"; "+ WHAT THE PHOTO SHOWS · + OTHER EVIDENCE"; "Read together, not alone"; voice "जाँच में
      यही data पढ़ा जाता है — बाकी सबूतों के साथ". The reel does not say how metadata could be changed (explain, never
      enable).

## Trend scan (see trends.md)
- The420 listing 30 Nov – 3 Dec 2026; Free Press Journal 2 Dec 2026; UNI India 30 Nov and 2 Dec 2026; Digit 17 Aug 2026.
  None used in the reel or caption.

## Dropped or not used
- Any claim that a normal WhatsApp photo or an Instagram upload strips location: only blog and forum sources; dropped.
- Stalking law (BNS s.78): not verified in this run and not needed for one idea; left out.
- The "electronic fingerprint" court card: repeat of EP09 (see 2).

## Masked and invented data
- The photo, its date and time, "Brand ●● · Model ●●●", "IMG_●●●●.jpg", the coordinates "1●.●●●●° N, 7●.●●●●° E" and the
  rooftop map are invented and masked; no real place, person, phone or file. The camera-settings screen is generic, with no
  brand or logo.
