# test-purchase-certified-iots

**Independent test-purchase inspections of security-certified IoT products.**

Products that carry a security label are bought at retail, just like any consumer would, and then inspected to answer two questions with facts rather than assumptions:

1. **Is a certified product actually secure?**
2. **Does it reflect the *Security by Design* that the certification scheme promises?**

> [!NOTE]
> This repository reports observations and the evidence behind them. It does not rank vendors, and it is not an official conformity assessment. A finding here means "this is what we observed on a unit we purchased", nothing more and nothing less.

---

## Contents

- [Why test purchases?](#why-test-purchases)
- [Scope](#scope)
- [Methodology](#methodology)
- [Case studies](#case-studies)
- [Repository structure](#repository-structure)
- [Reading a report](#reading-a-report)
- [Ethics and responsible disclosure](#ethics-and-responsible-disclosure)
- [Legal disclaimer](#legal-disclaimer)
- [Contributing](#contributing)
- [References](#references)
- [License](#license)

---

## Why test purchases?

IoT security labelling schemes such as Japan's **JC-STAR**, the UK **PSTI** regime, Singapore's **Cybersecurity Labelling Scheme (CLS)** and the EU **Cyber Resilience Act** are built on baselines like **ETSI EN 303 645** and **NIST IR 8259 / 8425**. They are a big step forward: they give buyers a simple signal that a product meets a minimum level of security.

At the entry level, however, that signal often rests on **vendor self-assessment** and **document review**, without anyone testing the device itself. "Test purchase" is a long-standing practice in product safety and consumer protection: buy the product off the shelf and check whether it matches what is claimed.

This project applies the same idea to security labels. The goal is not to discredit certification. It is to give certification bodies, vendors and buyers a public, reproducible feedback loop on how well a label tracks real-world security.

## Scope

**In scope**

- Consumer and small-office IoT devices that carry a security label or certification 
- Units **purchased by the author or contributor**, through ordinary retail channels
- Interfaces exposed to the owner: web admin UI, companion apps, local network services, firmware published by the vendor, documentation and manuals
- Comparison of observations against the **published criteria** of the scheme the product is certified under

**Out of scope**

- Devices you do not own, or networks and cloud services you are not authorised to test
- Attacks on vendor infrastructure, cloud back-ends or other users
- Denial-of-service, destructive testing, or anything that could affect third parties
- Bypassing DRM or licence protections
- Publishing working exploits for unpatched issues

## Methodology

Each inspection follows the same steps so that results are comparable across products.

| Step | What is done | Output |
|---|---|---|
| 1. Acquire | Buy the product at retail; record date, channel, model, hardware revision and firmware version | Acquisition record |
| 2. Identify the claim | Identify the certification, the level, and the exact criteria that apply  | Requirement map |
| 3. Observe | Passive and static analysis first: read the admin UI's HTML/JavaScript, configuration defaults, manuals, and traffic on the owner's own network | Notes and evidence |
| 4. Verify | Confirm each observation on the actual device where possible; anything not yet confirmed is marked **unverified** | Verified findings |
| 5. Assess | Map each finding to the scheme's criteria and to the underlying baseline (ETSI EN 303 645, NIST, CRYPTREC), plus CWE / CAPEC and a CVSS v3.1 score where it is a vulnerability | Assessment tables |

Principles applied throughout:

- **Facts over opinions.** Every finding points to evidence (code excerpt, setting, document clause).
- **Separate the observation from the interpretation.** Conformity judgments are clearly labelled as the author's interpretation, not an official determination.
- **State the assumptions.** If the verdict depends on a configuration (for example HTTP versus HTTPS by default), both cases are shown.
- **Distinguish vulnerabilities from hardening issues.** A weak design is not automatically an exploitable vulnerability, and the reports say which is which.
- **AI assistance is disclosed.** Some analysis is performed with the help of an AI assistant. Reports say so, and all conclusions are reviewed by a human before publication.


## Ethics

- Only devices that the inspector **owns** are tested, on a network the inspector controls.
- No traffic of other people is intercepted, and no vendor service is attacked.

## Legal disclaimer

- All inspections were performed on devices **purchased by the author** (or by the contributor who submitted the report), for the purpose of understanding the security of equipment they own and use.
- The content is provided for **research, educational and consumer-information purposes**. It is provided "as is", without warranty of any kind.
- Conformity assessments are the **author's interpretation** of publicly available criteria. They are **not** official determinations by any certification body, evaluation laboratory or government agency.
- Findings describe the specific unit, hardware revision and firmware version examined. Other units or versions may behave differently.
- Nothing here is intended to harm the reputation of any vendor or certification scheme. Statements are limited to what was observed and what the cited documents say.
- Do not use the information in this repository to access or interfere with devices or systems you do not own or are not authorised to test. You are responsible for complying with the laws of your jurisdiction, including Japan's Act on the Prohibition of Unauthorized Computer Access.

## Contributing

Contributions are welcome, especially new case studies and corrections.

**To propose a case study**

1. Open an issue using the *Case study proposal* template. Include the product category, the certification and level, and how the unit was obtained. **Do not include vulnerability details in a public issue.**
2. Confirm that you own the device and that disclosure to the vendor has been, or will be, carried out as described above.
3. Write the report using [`docs/report-template.md`](docs/report-template.md) and submit a pull request once the disclosure period has ended.

**To suggest a correction**

- Open an issue or a pull request that points to the specific statement and the evidence or clause that contradicts it.

**Style**

- Neutral, factual language. Avoid words like "insecure product" or "fake certification". Describe what was observed instead.
- Cite the exact version and clause of each standard you rely on.
- Mark anything not confirmed on the device as *unverified*.
- If you used AI tools in the analysis, say so in the report.

## References

- IPA, *JC-STAR (Labeling Scheme based on Japan Cyber-Security Technical Assessment Requirements)*: ★1 conformance criteria and supplemental evaluation guidance
- ETSI EN 303 645, *Cyber Security for Consumer Internet of Things: Baseline Requirements*
- ETSI EN 18031-1, *Common security requirements for radio equipment*
- NIST IR 8259A, *IoT Device Cybersecurity Capability Core Baseline*; NIST IR 8425, *Profile of the IoT Core Baseline for Consumer IoT Products*
- CRYPTREC, *e-Government Recommended Ciphers List* and *Guidelines on Cryptographic Strength Requirements*
- UK Product Security and Telecommunications Infrastructure (PSTI) Act 2022
- Cyber Security Agency of Singapore, *Cybersecurity Labelling Scheme (CLS)*
- MITRE CWE and CAPEC; FIRST CVSS v3.1

## License

Reports and documentation: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code snippets and scripts: MIT, unless stated otherwise. Code excerpts quoted from vendor firmware remain the property of their respective owners and are reproduced in minimal form for the purpose of analysis and commentary.
