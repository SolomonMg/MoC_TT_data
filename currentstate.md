# Congressional TikTok Account Data Collection — Current State

## Goal
Collect TikTok accounts for all members of Congress and candidates running for Congress in 2026.

## Best Data Sources Identified

### 1. Candidata24 (TOP PRIORITY)
- **URL:** https://www.candidata24.org
- **What:** Research collaborative (ATI / National Conference on Citizenship) that catalogued ~10,000 social media accounts including TikTok across ~2,600 candidates in 2024
- **Status:** Handle-level data marked "Coming Soon" on their GitHub — not yet publicly released
- **GitHub org:** https://github.com/AlgorithmicTransparencyInstitute (has a `candidata` repo but it's a Rails app, not the handle data)
- **Data page:** https://www.candidata24.org/using-the-data
- **Contact:** info@candidata24.org
- **Key people (all former colleagues):** Jo Lukito (UT Austin), Maggie Macdonald (U Kentucky), Megan Brown (U Michigan), Cameron Hickey (NCoC CEO), Kaitlyn Dowling, Myra Miranda
- **Action:** Send casual email asking for the TikTok handles. Draft below.

### 2. GMF "TikTok Tactics" Report
- **URL:** https://www.gmfus.org/news/tiktok-tactics-2024-us-candidates-dance-around-security-risks
- **What:** German Marshall Fund / Alliance for Securing Democracy tracked 257 TikTok accounts from major-party candidates (Senate, House, Gov, SoS) for 2024
- **Authors:** Lindsay Gorman, Caitlin Goldenberg, Isabella Nieminen
- **Action:** Reach out for underlying candidate account list

### 3. Towner & Munoz (2026 paper)
- **Paper:** "Platform Politics in the U.S. Congress" — examines 118th Congress TikTok/Threads adoption
- **DOI:** https://journals.sagepub.com/doi/10.1177/08944393261421118
- **Status:** Published in Social Science Computer Review; unclear if dataset is public

### 4. unitedstates/congress-legislators
- **URL:** https://github.com/unitedstates/congress-legislators
- **What:** Maintains social media YAML for legislators — Twitter, Facebook, YouTube, Instagram, Mastodon
- **TikTok:** NOT included (only covers official/taxpayer-funded accounts)
- **Use:** Good baseline for current member list, but won't have TikTok

### 5. mvasiliou/Congressional-Social-Media-Tracker
- **URL:** https://github.com/mvasiliou/Congressional-Social-Media-Tracker
- **What:** Has `candidate_links.csv` with congressional candidate social media links
- **Status:** Unclear scope and currency — needs investigation

### 6. Other
- **Ballotpedia:** Tracks candidate social media, has API (paid) or scrapeable pages. Good for 2026 challengers.
- **CampaignView (Harvard Dataverse):** Campaign website content 2018-2022, not social handles
- **US2024PresElectionTikToks:** GitHub dataset of 3.14M TikTok videos about 2024 presidential election (not congressional)

## Draft Outreach Email (Candidata24)

**To:** Jo / Maggie / Cameron
**Subject:** TikTok handles from Candidata24?

Hey [name],

I'm putting together a dataset of congressional TikTok accounts for the 2026 cycle. Saw on the Candidata24 site that you all compiled ~10K social media handles including TikTok for 2024 candidates — exactly what I need as a starting point.

Looks like the GitHub release is still marked "Coming Soon." Any chance I could get the TikTok handles? Happy to share back whatever I build out for 2026.

[Your name]

## Recommended Pipeline
1. Contact Candidata24 for 2024 TikTok handles (best starting point)
2. Contact GMF for their 257-account list
3. Check Towner & Munoz for 118th Congress TikTok data
4. Use unitedstates/congress-legislators + Ballotpedia for 2026 candidate list
5. Fill gaps via TikTok search + campaign websites
6. Cross-validate against official .gov and campaign sites
