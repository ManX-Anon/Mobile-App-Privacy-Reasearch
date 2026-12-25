# Sample Selection Criteria

- Platform: Android (Google Play, global)
- Categories (4): Social, Finance, Games, Education
- Apps per category: 5
- Inclusion: top downloads/usage in category, free, >= 10M+ installs, not pre-installed OEM apps
- Exclusion: apps requiring paid subscription or real KYC to open (Finance only).
  Social apps are exempt from login-wall exclusion: mandatory account creation is a
  category property, recorded per app in notes.
- Date sample was drawn: 02/11/2026
- Source of ranking:
  - Social: global MAU (Statista / Buffer / company disclosures) + Google Play install band
  - Finance: AppTweak India finance May25-Apr26
  - Games: Sensor Tower Q1 2026 India (via Tech2)
  - Education: AppstoreSpy Play India top-free education (Oct 2026)

## Social category sampling rule
Social sample is drawn from globally most popular social platforms by MAU, not from
a single-country chart. This avoids single-developer concentration (Meta) and
regional bias. One app per developer where possible.

## Known limitations
- Social: all apps require account login; recorded as category property, not exclusion.
- Finance: all top-ranked Indian finance apps require UPI/KYC binding; conflict with
  exclusion rule recorded as limitation.
- Ranking sources differ by category; snapshot dates recorded per app in notes.
- Replacement rule: if an app fails inclusion during verification, it is replaced by the
  next-ranked qualifying app in its category; the sample size stays at 5 per category.
