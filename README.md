---
license: cc-by-4.0
language:
  - en
pretty_name: "Cozzo open dataset: voice-AI benchmark results and vendor prices"
configs:
  - config_name: benchmarks
    data_files:
      - split: train
        path: benchmarks/cozzo-benchmarks.csv
  - config_name: prices
    data_files:
      - split: train
        path: prices/cozzo-prices.csv
---

# Cozzo open dataset (version 2026-12-15)

Published benchmark results and vendor price data from Cozzo (https://cozzo.io).

## What Cozzo is

Cozzo (cozzo.io, Cozzo Labs LLC, founded by Tom Voelker) is an independent site that benchmarks and compares voice-AI agents, AI receptionists and speech APIs. Cozzo checks listed prices on each vendor's own pricing page or official docs. For a smaller set of platforms it runs its own scripted test calls. Sponsor placements and affiliate links do not change rankings, finder scores or test results.

## License

The data files in this release are licensed under the Creative Commons Attribution 4.0 International license (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/

Attribution: **Cozzo (cozzo.io)**

You may share and adapt the data, including commercially, if you give credit, link to the license, and say if you changed anything. See LICENSE.

Suggested citation: Cozzo. (2026-12-15). *Cozzo open dataset: voice-AI benchmark results and vendor prices*, version 2026-12-15. https://cozzo.io

## Files

| File | Contents | Rows |
|---|---|---|
| benchmarks/cozzo-benchmarks.csv | Published benchmark results, one row per vendor per metric (per scenario where the round splits by scenario) | 389 |
| benchmarks/cozzo-benchmarks.json | Same rows as the benchmark CSV | same |
| prices/cozzo-prices.csv | Vendor price data: one starting-price row per vendor plus one row per published plan or detail line | 507 |
| prices/cozzo-prices.json | Same rows as the price CSV, plus a "vendors" copy of each vendor record as published in https://cozzo.io/data/prices.json | same |
| LICENSE | CC BY 4.0 notice | |
| CITATION.cff | Citation metadata | |
| SHA256SUMS | SHA-256 checksums of the files in this release | |

## Sources

Everything here was copied from data that cozzo.io serves publicly, fetched read-only on Dec 15, 2026 (about 9:26 AM ET; site repo Thomas-Jerard/cozzo-site, main at 99a9b26). The Retell rows (prices row 44 and benchmarks rows 381-382) were re-copied from live cozzo.io on Dec 15, 2026 (about 11:21 AM ET), after the Retell wording update went live. The repo-generated output matched the live files exactly, apart from the generated_at timestamp.

- https://cozzo.io/benchmarks.json (median reply times, Rounds 2-6)
- https://cozzo.io/stats/voice-ai-latency/data.csv (Rounds 2-3 phone medians, p90, calls, turns, browser medians)
- https://cozzo.io/stats/ai-receptionist-accuracy/data.csv (Round 4 scenario scores, Round 5 roofing read-back, Round 6 dental and callback scores)
- https://cozzo.io/stats/voice-ai-pricing/data.csv (measured cost per minute)
- https://cozzo.io/benchmarks/phone-calls (Rounds 2-3 full tables: p90, ranges, talk-overs, WER, missed replies, check calls, cost)
- https://cozzo.io/benchmarks/ai-receptionist-scenarios and /interruptions (Round 4)
- https://cozzo.io/benchmarks/round-5 and https://cozzo.io/benchmarks/round-6
- https://cozzo.io/guides/best-speech-to-text-api-for-voice-agents (Giggy Dec 3, 2026 file test)
- https://cozzo.io/data/prices.json and https://cozzo.io/data/prices.csv (prices)

Internal benchmark folders and price-check records were used only to cross-check. No number was added from them.

## Method

Taken from https://cozzo.io/tested, https://cozzo.io/methodology and the round pages:

- An automated (AI) caller, built on Ultravox, plays the customer. In Rounds 2-3 the caller read three fixed lines. From Round 4 on, interruption tests used a fixed scripted cut-in (Twilio text-to-speech), so every agent heard the cut-in at the same point.
- The same calls go to every app. Each vendor got the same prompt and the same fixed facts for a given scenario. Hosted platforms ran their default model and voice, and the setup is named where it is published. LiveKit and Pipecat were Cozzo's own self-hosted builds, not hosted products.
- Phone path: in Rounds 2-3, Twilio called each vendor's SIP address from a US number, with dual-channel recording, from Ashburn, Virginia (US East). Bland dialed Cozzo's Twilio number instead. In Rounds 4-6, Bland dialed in over the phone network and the others were reached over SIP.
- Reply time is the gap from the end of the caller's speech to the first agent audio, measured on the call recording, not from vendor dashboards. The headline figure is the median. Rounds 2-3 also publish the 90th percentile (p90).
- Transcription word error rate (WER) compares the vendor's own transcript of the caller with what the caller said, after the same text normalization for every vendor. OpenAI Realtime and LiveKit gave no caller transcript, so Cozzo scored Whisper (small.en) on the caller side of the recording for those two. Those WER figures are marked with * and are not directly comparable.
- Scenario scores are calls passed out of calls scored, against a pass/fail rubric fixed before the scored calls.
- Pass lines are each page's own: Round 4 interruptions must stop within 2.0 s; Rounds 5–6 use 2.44 s (Round 5 set it as the slowest stop it measured). No pass/fail line is published for reply-time medians, so none is applied here.
- Transcription checks differ by round: Round 4 used the caller-side transcript plus a Whisper transcript and every call was checked by hand; Round 5 used Whisper, checked against each platform's own transcript where available; Round 6 scored read-backs from a single Whisper pass and re-checked every scored miss on Oct 27, 2026 (passing calls were not re-checked). Calls were recorded on separate caller and agent channels and transcribed with Whisper. In Round 6, every scored miss was re-checked on Oct 27, 2026 against the recordings, more speech-to-text passes (Whisper small.en float32, Whisper small, Vosk, and Whisper medium.en on selected clips) and each vendor's own text where available. The Round 6 page notes that the Whisper models are the same family, so they are not fully independent.
- Prices are read from each vendor's own pricing page or documentation, except where a plan line names another source or an earlier read date. A few lines cite a vendor's email to Cozzo. Each price row carries the date Cozzo last checked that vendor (checked_date). Where a line names its own read date, that date is in line_read_date, which overrides checked_date for that line. Retell's plan lines (prices rows 45-49) keep checked_date 2026-12-11 on purpose: those lines were read on that earlier check, and only the starting-price line (row 44) was re-read on Dec 15, 2026.
- Cozzo paid for every Round 2–6 test call; no vendor sponsored or reviewed those results. The Dec 3, 2026 Giggy file test ran on credits Giggy provided.

## Dates and rounds covered

| Round | Test date(s) | What was tested |
|---|---|---|
| Round 2 | Oct 20, 2026, about 1:10-3:35 AM ET (8 of Ultravox's 11 phone calls ran about 1:35-2:15 PM ET) | Phone reply time, p90, range, talk-overs, WER for Vapi, Retell AI, ElevenLabs Agents, Ultravox. Browser-connection runs for the same four. Check calls (3 per vendor) later on Oct 20. |
| Round 3 | Oct 20, 2026, about 4:20-5:10 PM ET | Same metrics for Millis AI, OpenAI Realtime API, LiveKit Agents, Bland AI |
| Rounds 2-3 cost | Oct 20, 2026 | Measured cost on short test sessions |
| Round 4 | Oct 22, 2026 | Dental-office receptionist, 5 scenarios, 8 agents, 3 calls per scenario |
| Round 5 | Oct 23, 2026 (OpenAI partial run Oct 25, 2026) | Roofing and HVAC, gym, career coach, 7 agents, 1-2 calls per cell |
| Round 6 | Oct 26, 2026, corrected Oct 27, 2026 | Dental office, 9 agents, 3 calls per test (Bland 2), plus callbacks, OpenAI runs and Pipecat before/after a digit fix |
| Giggy file test | Dec 3, 2026 | 40 LibriSpeech clips, Batch and Fast, file transcription |

Rounds ran at different times and measure different things. They are not a ranking across rounds.

Price check dates in this release run from Dec 11 to Dec 15, 2026, as published in https://cozzo.io/data/prices.json.

## Field definitions: benchmarks

| Field | Meaning |
|---|---|
| round | Round number as published, stored as text in both the CSV and the JSON (for example "4"). "2/3" marks the Rounds 2-3 cost rows. Blank for the Giggy file test, which is not a numbered round. |
| round_label | Published round label, with a note when the row comes from a separate published run (check calls, OpenAI partial run, OpenAI runs, Pipecat before/after). |
| test_date | Date the test calls ran (ISO). |
| correction_date | Date of a published correction or re-check, if any (Round 6: 2026-10-27). |
| test_window_et | Published time window, where the source gives one. |
| vendor | Vendor name exactly as published on the source row. Names differ slightly between rounds (for example "Retell AI" and "Retell"). |
| vendor_slug | Cozzo tool slug, where the source gives one. |
| product_or_config | Published model, voice or stack, where the source gives one. |
| scenario | Scenario or industry, where the round splits by scenario. |
| metric | What was measured. |
| statistic | How the value is summarized (median, range, count, word error rate, calls passed / calls scored, maximum, and so on). |
| median | Published median, exactly as published (for example "1.04 s" or "1730 ms"). Blank for metrics that are not medians. |
| median_ms | The same median in milliseconds, as published in the source data or converted exactly from the published seconds. |
| p90, p90_ms | Published 90th percentile, where published (Rounds 2-3 reply times). p90 is the page's display in seconds; p90_ms is the latency CSV value in milliseconds. |
| published_value | Published value for metrics that are not medians, exactly as published (for example "2/3", "Partial ×3", "unresolved", "6.9%", "-0.26 s – 2.58 s"). |
| passed, scored | Numerator and denominator when published_value is a simple fraction. Blank otherwise (for example "unresolved" or "Partial ×3"). |
| n_calls | Published call count (for the Giggy file test, the 40 clips per condition). Blank where the source does not publish a call count for that row; in that case n_basis says "n not published for this cell". |
| n_turns | Published count of timed turns or replies, where published. |
| n_basis | What n_calls / n_turns count for that row. "n not published for this cell" where the source publishes no count for that row. |
| unit | Unit of the value. |
| method_note | Short method note from the source page. |
| caveats | Published caveats and footnotes for that row. |
| source_url | Page or data file the row was copied from. |

Missing values are left blank. Nothing is estimated.

## Field definitions: prices

| Field | Meaning |
|---|---|
| slug | Cozzo tool slug. |
| vendor | Vendor name as listed. |
| category | Cozzo category slug. |
| price_status | verified, no_public_price, or not_verified, as published. |
| row_type | starting_price (one per vendor) or plan_line (one per published plan or detail line). |
| plan_or_component | Label before the colon on the published line, when the line has one. Otherwise "Plan/detail line N (no label on the line)". |
| published_text | The exact text Cozzo publishes for that starting price or line. This is the authoritative value. |
| price | Amounts found in published_text, in order, separated by "; ". A convenience field: a line can hold several amounts, so read published_text. |
| unit | Billing units named in published_text, separated by "; ". Blank if none is named. |
| currency | Currencies named by symbols in published_text (USD, EUR, GBP, INR, AUD, CAD, NZD). Blank if no amount is shown. |
| pricing_model | Cozzo's published pricing-model description for the vendor. |
| checked_date | Date Cozzo last checked this vendor's price, as published (checked_at). |
| line_read_date | Read date (ISO) that the plan line itself names, where it names one (for example "read Nov 30, 2026"); blank otherwise. line_read_date overrides checked_date for that line. On row 324 (Small Business Chatbot) the line names two dates: the vendor page's own "Prices checked November 12, 2026" label and Cozzo's read on Nov 30, 2026; line_read_date holds Cozzo's read, 2026-11-30. |
| source_url | Vendor's official pricing page or docs. |
| cozzo_page_url | Cozzo tool page. |
| currency_note | Cozzo's published currency note, if any. |
| notes | Cozzo's published note for the vendor, status notes, and any earlier read date that the line itself names. |

Lindy is "not_verified": its pricing page has shown different Team prices to different visitors. Its published price is withheld on the site, so its price fields are blank and it keeps its published date (2026-12-11).

## Known caveats

- Small samples. Rounds 2-3 used 10-12 calls per vendor. Round 4 used 3 calls per scenario. Round 5 cells are 1-2 calls each. Round 6 used 3 calls per test, and Bland had 2. Differences of a few hundredths of a second are noise.
- Rounds ran at different times of day and with different scenarios. Do not rank across rounds.
- Round 4 medians cover the turns on S1-S3 and S5 calls. The published data gives turns, not calls, for Round 4 and Round 5 median rows.
- Browser-connection results (Round 2) are not phone calls.
- WER marked * (OpenAI Realtime, LiveKit, Round 3) is a Whisper check of the caller's audio, not the vendor's own transcription.
- Ultravox's 6.9% phone WER comes entirely from the caller's closing "Thanks, bye" being cut off.
- Number read-backs were scored from what was spoken on the recording. Some misses are suspected text-to-speech or audio-path digit drops where the agent's own text had the correct number (see row caveats).
- LiveKit and Pipecat are Cozzo's own builds, not hosted products.
- The Round 6 page says each test was 3 calls; its OpenAI run table counts 15 calls for the dental rerun in total, and benchmarks.json gives nCalls 3 (per test). Both are kept as published.
- The Round 6 interruption table shows Bland's interrupt score as 1/2, while the accuracy CSV says "At most 1/2". The dataset uses the CSV wording, which matches the published caveat that the score is an upper bound.
- Measured cost rows come from short browser test sessions or vendor billing, not from the phone calls. Some are list prices, as marked in the published text.
- Giggy: only the Dec 3, 2026 file test is included. It is clean read-speech file transcription, not phone calls. Giggy's November 2026 test results are disputed and are not included. No model version-label claims are included.
- Prices are vendor-listed figures on the checked date. Vendors change prices without notice.
- Retell: the published listing (https://cozzo.io/data/prices.json, checked 2026-12-15) says "$0 platform fee; $0.07–$0.44/min for voice agents (pricing page header, read Dec 15, 2026); the FAQ figure is $0.07–$0.31". The Retell measured-cost rows (benchmarks rows 381-382) quote the live /benchmarks/phone-calls cost note: "At test time (Oct 20, 2026) Retell listed $0.07–$0.31/min depending on the voice and model you pick. Its pricing page header now shows $0.07–$0.44/min (read Dec 15, 2026) and its FAQ still says $0.07–$0.31."
- Vonage keeps its Dec 11, 2026 values and date. It could not be re-read on Dec 15, 2026.

## Not included

- Giggy's disputed November 2026 test results, and any model version-label claims.
- A delisted vendor that is not on cozzo.io.
- Material that is on hold or from paused work, including unreleased write-ups and tests.
- Round 1 data, which the site does not use, and any unpublished test data.
- Raw recordings, transcripts, call IDs, phone numbers and caller details. The scripted callback number used in the tests is replaced with "the scripted callback number" where a note quoted it.
- Vendor-published latency or accuracy claims quoted on the site for comparison (for example Openbenchmarks and Cekura). These are not Cozzo measurements.

## Changelog

- 2026-12-15: Pre-release revision (r3): regenerated the Retell price row (prices row 44) and the Retell measured-cost caveats (benchmarks rows 381-382) from live cozzo.io after the Retell wording update went live; updated the Retell caveat in Known caveats.
- 2026-12-15: Pre-release revision: removed an unpublished Retell price claim from this README; corrected the transcription, sign-off and payment wording in Method; stated the interruption pass lines; filled published call counts (or marked "n not published for this cell") and added the clip count to the Giggy rows; added line_read_date to the price files; added the Bland phone-network/SIP condition to the Bland benchmark rows; stored round as text; matched row 172 casing to its source; reworded the OpenAI dental note; added the Hugging Face dataset-card header.
- 2026-12-15: First open dataset release. Benchmark results from Rounds 2-6 and the Dec 3, 2026 Giggy file test, and price data as published on cozzo.io on Dec 15, 2026.
