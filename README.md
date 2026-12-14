# threads-job-scam-screening
Screening Threads profiles for possible job scams in Indonesia with Python

# Job Scam Profile Screening on Threads (Indonesia)

A Python (pandas) script that screens public Threads profiles for
possible job scams targeting Indonesian job seekers.

## How it works
1. Scans each profile's bio and bio links for Indonesian keywords
   common in suspicious job offers (e.g. "hubungi", "WA", "daftar",
   "gratis", "lolos").
2. Labels each profile by the number of keywords matched:
   High Risk (3 or more), Suspicious (1 to 2) or Low Risk (0).
3. Raises a profile to High Risk if its link matches a suspicious
   pattern, such as a fake-looking "register now" domain.

## Results
208 profiles found with the search terms "rekrutmen" (77),
"karir" (66) and "HRD" (65):

| Risk level | Profiles |
|---|---|
| High Risk | 12 |
| Suspicious | 22 |
| Low Risk | 174 |

**Key learning:** keywords alone missed words joined together in web
addresses (e.g. "daftarsekarang"), so I added a separate link check.

## Limitations
- Flags are for manual review and do not prove an account is a scam.
- Results have not yet been verified by hand.
- 72 of 208 profiles have an empty bio.
- Link rules were built from this dataset and may miss new domains.

## Privacy
The raw data is not included, to protect account owners.

## Next steps
- Manually review a sample to measure accuracy.
- Test the rules on new data.
