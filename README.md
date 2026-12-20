# Ella Etchandy

[ellaetchandy.com](https://www.ellaetchandy.com/) · [LinkedIn](https://www.linkedin.com/in/ella-etchandy-8b0150257/)

**About me**
- Biomedical engineer at Duke (class of 2027) and BME Design Fellow, which means two years of designing real medical devices with clinicians. Right now that's a head-worn wearable that logs wave-slam exposure for Coast Guard boat crews.
- Constantly self-teaching; right now that's applied AI. Most of the repos below started as a question I wanted to answer for myself.
- Co-founder of Duke Business Behind Health, a 300-member org I run like a startup. I built the software that automates it: the member portal, the chief of staff, and member database.
- I love learning about all things healthcare: who pays, who builds, who's actually in the room when a tool gets used.

**Recent builds**: what I've built recently, most of it in healthcare.
- **[trace](https://github.com/ellabellae/trace)** — helps the people who investigate manufacturing deviations at a pharmaceutical site. It finds similar past deviations, names what the affected batches have in common, and checks an investigation against 1,188 findings from real FDA warning letters. Tested on 47 held-out findings and a simulated site with planted problems. It came out of my summer in quality engineering at Merck.
- **[AI adoption and Medicare billing](https://github.com/ellabellae/AIAdoptionHospitals)** — insurers say AI coding tools add diagnoses to hospital bills without any change in care, and hospitals say the codes reflect sicker patients. We wanted to test that on public data. A random forest on 73,711 CMS inpatient records from 702 hospitals predicts whether a hospital sits in an AI-adoption hotspot (AUROC 0.744 on held-out hospitals), and a 2018-2024 comparison found sepsis coding intensity rose in hotspots and coldspots alike, with no clear difference between them.
- **[DBBHwebsite](https://github.com/ellabellae/DBBHwebsite)** — the DBBH site and member portal (Google Sheets → Apps Script → Supabase; events, RSVPs, points). 300+ members use it.
- **[DBBH-chief-of-staff](https://github.com/ellabellae/DBBH-chief-of-staff)** — runs the exec team of a 300-member student org: reads a live Google Sheet, calendar, and meeting notes; weekly briefings and 1:1 preps.

**Hardware and ML** (on [ellaetchandy.com](https://www.ellaetchandy.com/)): a rate-adaptive VVIR pacemaker (analog front end, Arduino, C++), U-Net mammogram segmentation, sleep EEG spectral analysis.

**Now (with teams)**
- **[Coast Guard exposure logger](https://ellabellae.github.io/gforce-logger/)** (BME 473, medical device design) — a head-worn band for boat crews that logs wave-slam head acceleration, so exposure can be tracked for each person over a career. The first two-sensor prototype has been through a drop test; the design report has the results, including what didn't work.
- **Bluetooth Low Energy vitals monitor** (BME 554, embedded medical devices) — firmware for an nRF52833 that reads ECG-derived heart rate, temperature (MCP9808 over I2C), and battery voltage (ADC), and reports them over BLE (Heart Rate, Battery, and Device Information services plus a custom temperature and error-code service). Written in C on Zephyr RTOS with its State Machine Framework: all behavior is event-driven (timers, kernel events, work queues, threads), and memory is fully static.

Co-founder, [Duke Business Behind Health](https://www.dukebusinessbehindhealth.org/)
