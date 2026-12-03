# Awesome-Background-Screening-Verification

# Awesome Background Screening & Verification [![Awesome](https://awesome.re)](https://awesome.re)

Top Background Screening Verification (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source background screening & verification software, KYC / AML / Sanctions & PEP screening engines (OpenSanctions / Moov Watchman alternatives), identity document OCR, MRZ/NFC passport parsing & face liveness verification SDKs, verifiable credentials & decentralized digital identity wallets (Hyperledger Indy / Veramo / OpenID4VC), OSINT & court/public records aggregation tools, consent & FCRA-style e-signature workflows, and commercial SaaS background screening platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Sanctions, PEP, Watchlist & AML Screening Engines (OpenSanctions / Watchman)](#sanctions-pep-watchlist--aml-screening-engines-opensanctions--watchman)
  - [Identity Document OCR, Passport MRZ/NFC & Biometric Face Verification](#identity-document-ocr-passport-mrznfc--biometric-face-verification)
  - [Verifiable Credentials, Digital Identity Wallets & Employment Attestations](#verifiable-credentials-digital-identity-wallets--employment-attestations)
  - [OSINT, Public Records & Entity Resolution Engines](#osint-public-records--entity-resolution-engines)
  - [Candidate Consent Forms, E-Signatures & HRIS / ATS Screening Workflows](#candidate-consent-forms-e-signatures--hris--ats-screening-workflows)
  - [Compliance, Audit Trails & PII Data Privacy Toolkits](#compliance-audit-trails--pii-data-privacy-toolkits)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Sanctions, PEP, Watchlist & AML Screening Engines (OpenSanctions / Watchman)

* [OpenSanctions & Yente](https://opensanctions.org) - Open-source global database and high-speed entity-matching API (`yente`) combining international sanctions lists, Politically Exposed Persons (PEPs), and criminal watchlists for automated candidate and vendor screening. ([Source Code](https://github.com))
* [Moov Watchman](https://moov.io) - Open-source Go service and HTTP API for fuzzy-matching names against OFAC, EU, UN, and FinCEN sanctions and trade-compliance watchlists in real time. ([Source Code](https://github.com))
* [FollowTheMoney (OpenSanctions / OCCRP)](https://followthemoney.tech) - Open-source data model and Python toolkit for structuring people, companies, directorships, sanctions, and legal court records into searchable screening graphs. ([Source Code](https://github.com))
* [Zavod](https://github.com) - Open-source data ingestion and entity-resolution framework powering automated public registry, debarment, and watchlist crawlers.

### Identity Document OCR, Passport MRZ/NFC & Biometric Face Verification

* [IDAnalyzer / PassportEye](https://github.com) - Open-source Python package for extracting and validating Machine-Readable Zone (MRZ) data from passport and national ID scans using Tesseract OCR.
* [ReadID / JMRTD (Java Machine Readable Travel Documents)](https://jmrtd.org) - Open-source Java implementation of ICAO 9303 standards for reading and cryptographically verifying biometric ePassports and NFC identity cards. ([Source Code](https://github.com))
* [InsightFace](https://github.com) - State-of-the-art open-source 2D/3D deep face analysis library supporting identity face comparison, anti-spoofing liveness detection, and age/attribute estimation.
* [DeepFace](https://github.com) - Lightweight open-source Python face recognition and facial attribute analysis framework wrapping ArcFace, Facenet, and anti-spoofing models for selfie-to-ID matching.
* [PaddleOCR](https://github.com) - Multilingual open-source OCR toolkit widely used to extract text fields from driver's licenses, diplomas, tax IDs, and employment certificates.

### Verifiable Credentials, Digital Identity Wallets & Employment Attestations

* [Hyperledger Aries & Credo (OpenWallet Foundation)](https://openwallet.foundation) - Open-source decentralized identity infrastructure for issuing, holding, and cryptographically verifying tamper-proof employment, education, and background credentials. ([Source Code](https://github.com))
* [Veramo](https://veramo.io) - Modular, open-source TypeScript/JavaScript framework for creating and verifying W3C Verifiable Credentials and Decentralized Identifiers (DIDs). ([Source Code](https://github.com))
* [walt.id Identity Stack](https://walt.id) - Open-source end-to-end digital identity and wallet infrastructure supporting W3C Verifiable Credentials, OpenID4VC, and eIDAS 2.0 verification flows. ([Source Code](https://github.com))
* [SpruceKit (SpruceID)](https://spruceid.com) - Open-source libraries (`siwe`, `didkit`, `credible`) enabling privacy-preserving verification of academic degrees, professional licenses, and work history. ([Source Code](https://github.com))

### OSINT, Public Records & Entity Resolution Engines

* [Aleph (OCCRP)](https://occrp.org) - Open-source investigative data platform indexing corporate registries, court filings, gazettes, and public records for deep due diligence and background research. ([Source Code](https://github.com))
* [SpiderFoot](https://spiderfoot.net) - Open-source OSINT automation tool integrating 200+ public data sources to verify digital footprints, domain ownership, and leaked credentials. ([Source Code](https://github.com))
* [Senzing / Splink (UK Ministry of Justice)](https://github.io) - Fast, open-source probabilistic record-linkage and entity-resolution library in Python for deduplicating and matching individuals across massive public records datasets. ([Source Code](https://github.com))
* [Juriscraper (Free Law Project)](https://github.com) - Open-source Python library for scraping and parsing US federal and state court dockets, opinions, and public judicial records.

### Candidate Consent Forms, E-Signatures & HRIS / ATS Screening Workflows

* [Documenso](https://documenso.com) - Open-source DocuSign alternative for collecting signed FCRA background check disclosure and authorization forms with cryptographic audit trails. ([Source Code](https://github.com))
* [DocuSeal](https://docuseal.co) - Open-source fillable form and e-signature platform for streamlining candidate background intake forms, reference release authorizations, and identity uploads. ([Source Code](https://github.com))
* [Frappe HR & Sentrifugo](https://frappehr.com) - Open-source HRIS platforms featuring built-in candidate onboarding checklists, document verification tracking, and background check status modules. ([Source Code](https://github.com))
* [n8n](https://n8n.io) - Fair-code / open-source workflow automation platform with native ATS, webhook, OCR, email, and AI Agent nodes for orchestrating automated reference checks and screening pipelines. ([Source Code](https://github.com))

### Compliance, Audit Trails & PII Data Privacy Toolkits

* [Microsoft Presidio](https://github.io) - Open-source context-aware PII detection and anonymization SDK for redacting SSNs, passport numbers, and sensitive candidate data after screening completion. ([Source Code](https://github.com))
* [immudb](https://immudb.io) - Open-source immutable database with cryptographic verification engineered for tamper-evident candidate consent and screening compliance logs. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Gusto Background Checks](https://gusto.com) - Integrated pre-employment screening inside Gusto HR/Payroll allowing employers to order criminal background checks, track candidate progress, and sync onboarding automatically.
* [Checkr](https://checkr.com) - Modern, AI-powered background check platform offering fast criminal record searches, MVR driving checks, employment/education verification, continuous monitoring, and developer APIs.
* [Sterling (First Advantage)](https://sterlingcheck.com) - Global enterprise identity and background screening provider offering criminal checks, biometric identity verification, drug/health screening, and industry-specific compliance.
* [HireRight](https://hireright.com) - Global background screening, employment/education verification, drug testing, and Form I-9 compliance platform operating across 200+ countries and territories.
* [GoodHire (Checkr)](https://goodhire.com) - User-friendly employment background screening service tailored for SMBs featuring built-in FCRA adverse-action workflows, mobile candidate portals, and ATS integrations.
* [Certn](https://certn.co) - Global background screening and identity verification platform delivering fast criminal record checks, Softcheck™ credit reports, biometric ID verification, and automated reference checks.
* [First Advantage](https://fadv.com) - Enterprise human capital screening and digital identity company providing global background checks, continuous criminal monitoring, fleet/driver screening, and RightID.
* [Accurate Background](https://accurate.com) - Automated global workforce screening platform offering criminal background checks, employment/credential verification, drug testing, and continuous monitoring.
