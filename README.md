<p align="center">
  <img src="assets/banner.svg" alt="Awesome ACA & Healthcare Compliance Software Banner" width="100%" />
</p>

# Awesome ACA & Healthcare Compliance Software <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> [![Awesome](https://awesome.re)](https://awesome.re) [![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-ACA-Healthcare-Compliance?style=social)](https://github.com/ishandutta2007/Awesome-ACA-Healthcare-Compliance/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing) <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

> **The definitive curated directory of open-source Affordable Care Act (ACA) compliance tools, HRIS & payroll benefits administration systems, IRS Form 1094-C / 1095-C e-filing & PDF/XML libraries, HL7 FHIR / HIPAA healthcare interoperability engines, policy microsimulation models, and commercial ACA compliance SaaS platforms (with pricing, free-tier/trial limits, and company scale comparisons).**

🌟 *Find this resource helpful for ACA reporting, ALE hours tracking, or healthcare regtech? [Star this repository](https://github.com/ishandutta2007/Awesome-ACA-Healthcare-Compliance/stargazers) to help others discover it!* 🌟

## 📑 Contents

- [🧭 Key ACA Compliance Workflows & Standards](#-key-aca-compliance-workflows--standards)
- [💻 Open-Source Software](#-open-source-software)
  - [🏢 Full-Featured HRIS, ERP & Payroll with Benefits & Hours Tracking](#-full-featured-hris-erp--payroll-with-benefits--hours-tracking)
  - [🏥 Healthcare Data Interoperability, Claims & Compliance Engines](#-healthcare-data-interoperability-claims--compliance-engines)
  - [📄 IRS Form 1094-C / 1095-C PDF, XML & E-File Libraries](#-irs-form-1094-c--1095-c-pdf-xml--e-file-libraries)
  - [📊 ACA Eligibility, Subsidy & Healthcare Policy Simulation Engines](#-aca-eligibility-subsidy--healthcare-policy-simulation-engines)
  - [⏱️ Employee Time & Hours-of-Service Tracking Tools](#️-employee-time--hours-of-service-tracking-tools)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🤝 Contributing](#-contributing)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [📜 License](#-license)

---

## 🧭 Key ACA Compliance Workflows & Standards

Organizations and engineering teams building or procuring **ACA & healthcare compliance software** typically address five core regulatory workstreams:

- ⏱️ **ALE & Full-Time Equivalent (FTE) Tracking:** Monitoring variable-hour, part-time, and seasonal employee hours against the 30 hours/week (130 hours/month) threshold across standard and look-back measurement/stability periods.
- 📄 **IRS Form 1094-C & 1095-C Generation and AIR E-Filing:** Populating Offer of Coverage (Line 14) and Safe Harbor (Line 16) codes, validating XML transmissions against official IRS ACA Information Returns (AIR) XSD schemas, and mitigating **IRS Letter 226J** penalties under Section 4980H.
- 💰 **Affordability Safe Harbors:** Modeling employee premium contributions using W-2, Rate of Pay, and Federal Poverty Level (FPL) safe harbors alongside ACA Premium Tax Credit (PTC) rules.
- 🏛️ **State Individual Mandate Filings:** Supporting parallel healthcare coverage filings required in **California (FTB), New Jersey, Massachusetts, Rhode Island, and Washington, D.C.**
- 🔐 **Healthcare Interoperability & Privacy:** Implementing **HL7 FHIR R4**, **HIPAA EDI X12** (270/271 eligibility, 834 enrollment, 837 claims), PHI de-identification, and CMS Transparency in Coverage data schemas.

---



## 💻 Open-Source Software

### 🏢 Full-Featured HRIS, ERP & Payroll with Benefits & Hours Tracking

* [Odoo HR & Payroll](https://www.odoo.com) [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers) - Modular open-source ERP and HR suite supporting full-time/part-time employee classification, employer-sponsored healthcare deductions, and compliance reporting. ([Source Code](https://github.com/odoo/odoo))
* [ERPNext](https://erpnext.com) [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers) - Full-featured open-source ERP platform integrating employee records, payroll structures, leave/attendance logs, and statutory benefit deductions. ([Source Code](https://github.com/frappe/erpnext))
* [Akaunting](https://akaunting.com) [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers) - Open-source online accounting and payroll platform supporting employee expense tracking, payroll tax deductions, and benefit cost reporting. ([Source Code](https://github.com/akaunting/akaunting))
* [Frappe HR](https://frappehr.com) [![GitHub_Stars](https://img.shields.io/github/stars/frappe/hrms?style=social&color=white)](https://github.com/frappe/hrms/stargazers) - Modern, open-source HR and payroll software for managing employee benefit plans, salary components, work hours, and eligibility tracking. ([Source Code](https://github.com/frappe/hrms))
* [Ever Gauzy](https://gauzy.co) [![GitHub_Stars](https://img.shields.io/github/stars/ever-co/ever-gauzy?style=social&color=white)](https://github.com/ever-co/ever-gauzy/stargazers) - Open-source business management platform (ERP/HRM/PM) with employee time tracking, payroll workflows, and workforce compliance reporting. ([Source Code](https://github.com/ever-co/ever-gauzy))
* [Dolibarr HRM](https://www.dolibarr.org) [![GitHub_Stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social&color=white)](https://github.com/Dolibarr/dolibarr/stargazers) - Open-source ERP and HR module for managing employee contracts, working hours, and social/healthcare contributions. ([Source Code](https://github.com/Dolibarr/dolibarr))
* [Horilla](https://www.horilla.com) [![GitHub_Stars](https://img.shields.io/github/stars/horilla/horilla-hr?style=social&color=white)](https://github.com/horilla/horilla-hr/stargazers) - Free, open-source Django HR and payroll software supporting employee attendance tracking and recurring health insurance allowance/deduction rules. ([Source Code](https://github.com/horilla/horilla-hr))
* [OrangeHRM](https://www.orangehrm.com) [![GitHub_Stars](https://img.shields.io/github/stars/orangehrm/orangehrm?style=social&color=white)](https://github.com/orangehrm/orangehrm/stargazers) - Comprehensive open-source Human Resource Management system featuring employee eligibility records, health benefits administration, and custom audit reports. ([Source Code](https://github.com/orangehrm/orangehrm))
* [Apache OFBiz HR](https://ofbiz.apache.org) [![GitHub_Stars](https://img.shields.io/github/stars/apache/ofbiz-framework?style=social&color=white)](https://github.com/apache/ofbiz-framework/stargazers) - Enterprise open-source automation suite with built-in payroll processing, employee benefit packages, and regulatory reporting. ([Source Code](https://github.com/apache/ofbiz-framework))
* [IceHrm](https://icehrm.com) [![GitHub_Stars](https://img.shields.io/github/stars/gamonoid/icehrm?style=social&color=white)](https://github.com/gamonoid/icehrm/stargazers) - Open-source HRIS platform supporting employee status tracking, payroll benefit deductions, and hours-of-service monitoring for ALE status. ([Source Code](https://github.com/gamonoid/icehrm))
* [Sentrifugo](http://www.sentrifugo.com) [![GitHub_Stars](https://img.shields.io/github/stars/sapplica/sentrifugo?style=social&color=white)](https://github.com/sapplica/sentrifugo/stargazers) - Free and open-source human resource management system with employee self-service, benefits management, and workforce analytics. ([Source Code](https://github.com/sapplica/sentrifugo))

### 🏥 Healthcare Data Interoperability, Claims & Compliance Engines

* [Lynis](https://cisofy.com/lynis/) [![GitHub_Stars](https://img.shields.io/github/stars/CISOfy/lynis?style=social&color=white)](https://github.com/CISOfy/lynis/stargazers) - Open-source security auditing tool assisting healthcare and HR infrastructure teams with HIPAA, ISO 27001, and PCI DSS compliance hardening. ([Source Code](https://github.com/CISOfy/lynis))
* [OpenMed](https://github.com/maziyarpanahi/openmed) [![GitHub_Stars](https://img.shields.io/github/stars/maziyarpanahi/openmed?style=social&color=white)](https://github.com/maziyarpanahi/openmed/stargazers) - Local-first open-source healthcare AI toolkit for clinical named-entity recognition and HIPAA PII/PHI de-identification on self-hosted hardware.
* [OpenEMR](https://www.open-emr.org) [![GitHub_Stars](https://img.shields.io/github/stars/openemr/openemr?style=social&color=white)](https://github.com/openemr/openemr/stargazers) - ONC-certified, open-source electronic health records and medical practice management solution with HIPAA compliance and EDI X12 billing support. ([Source Code](https://github.com/openemr/openemr))
* [CISO Assistant](https://intuitem.com) [![GitHub_Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers) - Open-source GRC platform for risk management, privacy, and audit tracking with built-in control mapping for HIPAA, SOC 2, and NIST CSF. ([Source Code](https://github.com/intuitem/ciso-assistant-community))
* [Synthea](https://synthetichealth.github.io/synthea/) [![GitHub_Stars](https://img.shields.io/github/stars/synthetichealth/synthea?style=social&color=white)](https://github.com/synthetichealth/synthea/stargazers) - Synthetic patient population and claims simulator generating realistic HL7 FHIR and C-CDA datasets for testing payer/ACA compliance pipelines. ([Source Code](https://github.com/synthetichealth/synthea))
* [Medplum](https://www.medplum.com) [![GitHub_Stars](https://img.shields.io/github/stars/medplum/medplum?style=social&color=white)](https://github.com/medplum/medplum/stargazers) - Open-source FHIR-native healthcare developer platform for building HIPAA-compliant clinical, payer, and benefits interoperability applications. ([Source Code](https://github.com/medplum/medplum))
* [HAPI FHIR](https://hapifhir.io) [![GitHub_Stars](https://img.shields.io/github/stars/hapifhir/hapi-fhir?style=social&color=white)](https://github.com/hapifhir/hapi-fhir/stargazers) - Complete open-source Java implementation of the HL7 FHIR standard for healthcare data exchange, payer-to-payer interoperability, and CMS/ACA compliance. ([Source Code](https://github.com/hapifhir/hapi-fhir))
* [OpenMRS](https://openmrs.org) [![GitHub_Stars](https://img.shields.io/github/stars/openmrs/openmrs-core?style=social&color=white)](https://github.com/openmrs/openmrs-core/stargazers) - Open-source electronic medical record platform supporting HL7 FHIR interoperability, patient coverage workflows, and regulatory reporting. ([Source Code](https://github.com/openmrs/openmrs-core))
* [Microsoft FHIR Server](https://github.com/microsoft/fhir-server) [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/fhir-server?style=social&color=white)](https://github.com/microsoft/fhir-server/stargazers) - Open-source .NET Core implementation of the HL7 FHIR standard designed for scalable payer and provider health data interoperability.
* [Firely .NET SDK](https://fire.ly) [![GitHub_Stars](https://img.shields.io/github/stars/FirelyTeam/firely-net-sdk?style=social&color=white)](https://github.com/FirelyTeam/firely-net-sdk/stargazers) - Official .NET SDK for HL7 FHIR parsing, profile validation, and healthcare payer/provider interoperability workflows. ([Source Code](https://github.com/FirelyTeam/firely-net-sdk))
* [CMS Price Transparency Guide](https://github.com/CMSgov/price-transparency-guide) [![GitHub_Stars](https://img.shields.io/github/stars/CMSgov/price-transparency-guide?style=social&color=white)](https://github.com/CMSgov/price-transparency-guide/stargazers) - Official CMS technical implementation guide and JSON schemas for ACA/tri-departmental Transparency in Coverage machine-readable files.
* [LinuxForHealth FHIR Server](https://linuxforhealth.github.io/FHIR/) [![GitHub_Stars](https://img.shields.io/github/stars/LinuxForHealth/FHIR?style=social&color=white)](https://github.com/LinuxForHealth/FHIR/stargazers) - Modular, high-performance open-source FHIR R4 server built to support healthcare payer and provider regulatory compliance. ([Source Code](https://github.com/LinuxForHealth/FHIR))
* [pyx12](https://github.com/azoner/pyx12) [![GitHub_Stars](https://img.shields.io/github/stars/azoner/pyx12?style=social&color=white)](https://github.com/azoner/pyx12/stargazers) - Open-source Python HIPAA X12 document validator and converter for healthcare eligibility (270/271), enrollment (834), and claims (837) files.
* [OpenHIM](http://openhim.org) [![GitHub_Stars](https://img.shields.io/github/stars/jembi/openhim-core-js?style=social&color=white)](https://github.com/jembi/openhim-core-js/stargazers) - Open-source Health Information Mediator providing secure interoperability, transaction logging, and audit trails across healthcare and insurance systems. ([Source Code](https://github.com/jembi/openhim-core-js))
* [CMS Beneficiary FHIR Data (BFD)](https://github.com/CMSgov/beneficiary-fhir-data) [![GitHub_Stars](https://img.shields.io/github/stars/CMSgov/beneficiary-fhir-data?style=social&color=white)](https://github.com/CMSgov/beneficiary-fhir-data/stargazers) - Official CMS API serving beneficiary demographic, enrollment, and claims data in HL7 FHIR format.
* [openIMIS](https://openimis.org) [![GitHub_Stars](https://img.shields.io/github/stars/openimis/openimis-dist_dkr?style=social&color=white)](https://github.com/openimis/openimis-dist_dkr/stargazers) - Open-source Insurance Management Information System for managing health insurance beneficiaries, claims, contributions, and policy compliance. ([Source Code](https://github.com/openimis/openimis-dist_dkr))

### 📄 IRS Form 1094-C / 1095-C PDF, XML & E-File Libraries

* [Documenso](https://documenso.com) [![GitHub_Stars](https://img.shields.io/github/stars/documenso/documenso?style=social&color=white)](https://github.com/documenso/documenso/stargazers) - Open-source electronic signature platform useful for collecting employee electronic consent for digital Form 1095-C delivery and HIPAA authorizations. ([Source Code](https://github.com/documenso/documenso))
* [pypdf](https://pypdf.readthedocs.io) [![GitHub_Stars](https://img.shields.io/github/stars/py-pdf/pypdf?style=social&color=white)](https://github.com/py-pdf/pypdf/stargazers) - Pure-Python PDF library for programmatically filling, merging, splitting, and encrypting IRS Form 1094-C and 1095-C recipient packages. ([Source Code](https://github.com/py-pdf/pypdf))
* [WeasyPrint](https://weasyprint.org) [![GitHub_Stars](https://img.shields.io/github/stars/Kozea/WeasyPrint?style=social&color=white)](https://github.com/Kozea/WeasyPrint/stargazers) - HTML/CSS-to-PDF rendering engine for generating batch employee healthcare coverage statements and Form 1095-C notices. ([Source Code](https://github.com/Kozea/WeasyPrint))
* [pdfcpu](https://pdfcpu.io) [![GitHub_Stars](https://img.shields.io/github/stars/pdfcpu/pdfcpu?style=social&color=white)](https://github.com/pdfcpu/pdfcpu/stargazers) - Go PDF processor and CLI for batch-filling AcroForms, validating, and merging official IRS ACA PDF returns. ([Source Code](https://github.com/pdfcpu/pdfcpu))
* [pdf-lib](https://pdf-lib.js.org) [![GitHub_Stars](https://img.shields.io/github/stars/Hopding/pdf-lib?style=social&color=white)](https://github.com/Hopding/pdf-lib/stargazers) - JavaScript library for programmatically populating official IRS Form 1094-C, 1095-C, and 1095-B PDF templates with Offer of Coverage (Line 14) and Safe Harbor (Line 16) codes. ([Source Code](https://github.com/Hopding/pdf-lib))
* [QPDF](https://qpdf.sourceforge.io) [![GitHub_Stars](https://img.shields.io/github/stars/qpdf/qpdf?style=social&color=white)](https://github.com/qpdf/qpdf/stargazers) - Structural C++ PDF transformation and encryption utility for securing employee Form 1095-C PDFs prior to electronic delivery. ([Source Code](https://github.com/qpdf/qpdf))
* [lxml](https://lxml.de) [![GitHub_Stars](https://img.shields.io/github/stars/lxml/lxml?style=social&color=white)](https://github.com/lxml/lxml/stargazers) - High-performance Python XML toolkit for building and validating IRS AIR (ACA Information Returns) XML schema transmissions against XSD definitions. ([Source Code](https://github.com/lxml/lxml))
* [xhtml2pdf](https://github.com/xhtml2pdf/xhtml2pdf) [![GitHub_Stars](https://img.shields.io/github/stars/xhtml2pdf/xhtml2pdf?style=social&color=white)](https://github.com/xhtml2pdf/xhtml2pdf/stargazers) - Python HTML-to-PDF generator built atop ReportLab for producing printable employee benefits and Form 1095-C disclosures.
* [xmlschema](https://github.com/sissaschool/xmlschema) [![GitHub_Stars](https://img.shields.io/github/stars/sissaschool/xmlschema?style=social&color=white)](https://github.com/sissaschool/xmlschema/stargazers) - Python library for validating generated 1094-C/1095-C XML manifest and form data files against official IRS AIR XSD schemas.
* [pdftk](https://gitlab.com/pdftk-java/pdftk) [![GitLab stars](https://img.shields.io/gitlab/stars/pdftk-java/pdftk?style=social&color=white)](https://gitlab.com/pdftk-java/pdftk/-/starrers) - Command-line tool for merging FDF/XFDF employee health coverage data directly into official IRS ACA PDF forms.
* [python-xmlsec](https://github.com/xmlsec/python-xmlsec) [![GitHub_Stars](https://img.shields.io/github/stars/xmlsec/python-xmlsec?style=social&color=white)](https://github.com/xmlsec/python-xmlsec/stargazers) - Python bindings for XML Security Library (XMLDSig/WS-Security) used to digitally sign IRS AIR A2A SOAP transmission envelopes.
* [ReportLab](https://www.reportlab.com) [![GitHub_Stars](https://img.shields.io/github/stars/MrBitBucket/reportlab-mirror?style=social&color=white)](https://github.com/MrBitBucket/reportlab-mirror/stargazers) - Open-source Python library for generating batch employee healthcare coverage statements and printable 1095-C recipient copies. ([Source Code Mirror](https://github.com/MrBitBucket/reportlab-mirror))

### 📊 ACA Eligibility, Subsidy & Healthcare Policy Simulation Engines

* [Tax-Calculator](https://taxcalc.pslmodels.org) [![GitHub_Stars](https://img.shields.io/github/stars/PSLmodels/Tax-Calculator?style=social&color=white)](https://github.com/PSLmodels/Tax-Calculator/stargazers) - Open-source US federal individual income tax simulation model useful for modeling ACA affordability safe harbors (W-2, Rate of Pay, FPL). ([Source Code](https://github.com/PSLmodels/Tax-Calculator))
* [OpenFisca Core](https://openfisca.org) [![GitHub_Stars](https://img.shields.io/github/stars/openfisca/openfisca-core?style=social&color=white)](https://github.com/openfisca/openfisca-core/stargazers) - Open-source rules-as-code engine framework for encoding statutory ACA Full-Time Equivalent (FTE) thresholds, look-back measurement periods, and affordability rules. ([Source Code](https://github.com/openfisca/openfisca-core))
* [PolicyEngine US](https://policyengine.org) [![GitHub_Stars](https://img.shields.io/github/stars/PolicyEngine/policyengine-us?style=social&color=white)](https://github.com/PolicyEngine/policyengine-us/stargazers) - Open-source microsimulation model of the US tax and healthcare benefit system (evolved from OpenFisca-US) including ACA Premium Tax Credits (PTC), Federal Poverty Level (FPL) thresholds, and Medicaid rules. ([Source Code](https://github.com/PolicyEngine/policyengine-us))
* [PolicyEngine App](https://app.policyengine.org) [![GitHub_Stars](https://img.shields.io/github/stars/PolicyEngine/policyengine-app?style=social&color=white)](https://github.com/PolicyEngine/policyengine-app/stargazers) - Interactive open-source web interface for computing household ACA Premium Tax Credit subsidies, Medicaid eligibility, and marginal tax impacts. ([Source Code](https://github.com/PolicyEngine/policyengine-app))
* [CMS Consent-Based Verification (Emmy)](https://github.com/DSACMS/iv-cbv-payroll) [![GitHub_Stars](https://img.shields.io/github/stars/DSACMS/iv-cbv-payroll?style=social&color=white)](https://github.com/DSACMS/iv-cbv-payroll/stargazers) - CMS Digital Service open-source prototype enabling benefit applicants to verify income directly through payroll providers.
* [USAGov Benefits Eligibility Estimator](https://github.com/GSA-TTS/usagov-benefits-eligibility) [![GitHub_Stars](https://img.shields.io/github/stars/GSA-TTS/usagov-benefits-eligibility?style=social&color=white)](https://github.com/GSA-TTS/usagov-benefits-eligibility/stargazers) - Federal GSA/TTS open-source eligibility screening tool for U.S. government healthcare and assistance programs.
* [MyFriendBen Benefits API](https://github.com/MyFriendBen/benefits-api) [![GitHub_Stars](https://img.shields.io/github/stars/MyFriendBen/benefits-api?style=social&color=white)](https://github.com/MyFriendBen/benefits-api/stargazers) - Open-source rules API evaluating household eligibility across ACA, Medicaid, SNAP, and tax credit programs.
* [OpenTaxSolver](https://opentaxsolver.sourceforge.net) [![GitHub_Stars](https://img.shields.io/github/stars/robertdigital/OpenTaxSolver?style=social&color=white)](https://github.com/robertdigital/OpenTaxSolver/stargazers) - Free, open-source program for calculating US Federal tax schedules including ACA health coverage reporting inputs. ([Official SourceForge](https://sourceforge.net/projects/opentaxsolver/) / [GitHub Mirror](https://github.com/robertdigital/OpenTaxSolver))

### ⏱️ Employee Time & Hours-of-Service Tracking Tools

* [ActivityWatch](https://activitywatch.net) [![GitHub_Stars](https://img.shields.io/github/stars/ActivityWatch/activitywatch?style=social&color=white)](https://github.com/ActivityWatch/activitywatch/stargazers) - Cross-platform, privacy-first automated time tracker for auditing employee work hours locally. ([Source Code](https://github.com/ActivityWatch/activitywatch))
* [OpenProject](https://www.openproject.org) [![GitHub_Stars](https://img.shields.io/github/stars/opf/openproject?style=social&color=white)](https://github.com/opf/openproject/stargazers) - Enterprise open-source project and workforce management suite with detailed employee time-tracking and reporting logs. ([Source Code](https://github.com/opf/openproject))
* [Invoice Ninja](https://invoiceninja.com) [![GitHub_Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social&color=white)](https://github.com/invoiceninja/invoiceninja/stargazers) - Open-source time-tracking and billing platform for recording staff hours, timesheets, and payroll export summaries. ([Source Code](https://github.com/invoiceninja/invoiceninja))
* [Solidtime](https://www.solidtime.io) [![GitHub_Stars](https://img.shields.io/github/stars/solidtime-io/solidtime?style=social&color=white)](https://github.com/solidtime-io/solidtime/stargazers) - Modern self-hosted open-source time tracker for monitoring team hours across weekly and monthly ACA look-back thresholds. ([Source Code](https://github.com/solidtime-io/solidtime))
* [Kimai](https://www.kimai.org) [![GitHub_Stars](https://img.shields.io/github/stars/kimai/kimai?style=social&color=white)](https://github.com/kimai/kimai/stargazers) - Web-based multi-user time-tracking application for accurately logging variable-hour employee hours of service (30+ hours/week threshold) across ACA measurement periods. ([Source Code](https://github.com/kimai/kimai))
* [TimeTagger](https://timetagger.app) [![GitHub_Stars](https://img.shields.io/github/stars/almarklein/timetagger?style=social&color=white)](https://github.com/almarklein/timetagger/stargazers) - Open-source, self-hosted time tracker with queryable reporting to audit monthly employee hours for Applicable Large Employer (ALE) determinations. ([Source Code](https://github.com/almarklein/timetagger))
* [Traggo](https://traggo.net) [![GitHub_Stars](https://img.shields.io/github/stars/traggo/server?style=social&color=white)](https://github.com/traggo/server/stargazers) - Tag-based self-hosted time tracker with queryable dashboards for auditing part-time and variable-hour work logs. ([Source Code](https://github.com/traggo/server))
* [Titra](https://titra.io) [![GitHub_Stars](https://img.shields.io/github/stars/titraio/titra?style=social&color=white)](https://github.com/titraio/titra/stargazers) - Open-source team time-tracking application supporting weekly/monthly hour audits across stability and measurement periods. ([Source Code](https://github.com/titraio/titra))
* [anuko Time Tracker](https://www.anuko.com) [![GitHub_Stars](https://img.shields.io/github/stars/anuko/timetracker?style=social&color=white)](https://github.com/anuko/timetracker/stargazers) - Open-source web-based time tracking system for monitoring part-time and seasonal employee hours across stability and measurement periods. ([Source Code](https://github.com/anuko/timetracker))



---



## ☁️ SaaS / Hosted Platforms

### 📈 Sector Overview & Market Dynamics

The dedicated global ACA compliance software niche is estimated at **~$300 million annually** (embedded within the multi-billion-dollar U.S. HR, payroll, and regulatory tax compliance market), driven by ongoing IRS Section 4980H enforcement, e-file threshold mandates, and state-level healthcare reporting (CA, NJ, MA, RI, DC). Rather than a winner-take-all market, the sector is **fragmented** across large HCM/payroll incumbents (ADP, Equifax), enterprise tax and benefits suites (Sovos, Benefitfocus), and specialized ACA point solutions (Trusaic, SyncStream, Greenshades, Integrity Data, BoomTax) competing by employer size, ERP ecosystem, and filing volume.

| Platform | Overview | Company Size (Revenue / Valuation) | Pricing | Free Tier Limits |
| :--- | :--- | :--- | :--- | :--- |
| [ADP Health Compliance](https://adp.com) | Integrated payroll, benefits, and ACA compliance solution automating monthly workforce eligibility monitoring, affordability alerts, and IRS reporting. | ~$20.56B FY2025 revenue (~$121B–$125B market cap; NASDAQ: ADP) | Starts ~$19–$23 PEPM (Workforce Now core; ~$23–$30+ PEPM with ACA/benefits modules, +10%–20% setup fee; Vendr median ~$51,000+/yr) | 0-day free trial (no free tier; requires custom sales demo and consultation) |
| [Equifax Workforce Solutions (ACA Management)](https://equifax.com) | Enterprise compliance platform integrating payroll, HR, and benefits data to manage ACA eligibility, affordability safe harbors, and IRS filings. | ~$6.07B FY2025 revenue ($2.58B Workforce Solutions segment; NYSE: EFX) | Mid-tier Workforce Solutions contracts start ~$10,000–$50,000+/yr (+$5,000–$50,000 onboarding; smaller self-serve I-9 HQ starts ~$8.50/mo) | 0-day free trial for B2B ACA Management (sales demo only; 7-day trial applies strictly to consumer credit tools) |
| [Sovos ACA Compliance](https://sovos.com) | Enterprise regulatory tax reporting software handling federal IRS AIR transmissions and state-level healthcare mandate reporting (CA, NJ, MA, RI, DC). | ~$350M–$475M+ est. annual revenue (~$2.5B–$3.0B PE valuation via Hg & TA Associates) | Enterprise suite starts ~$15,000–$60,000/yr (+$10,000–$40,000 setup); self-serve *eFileMyForms* starts at $3.49/form e-file or $4.74/form print/mail (1–10 forms), down to $0.62/form at 5,000+ (+$99/state + $1.49/form) | 0-day free trial for enterprise suite (eFileMyForms allows free account setup & data entry before checkout; 7-day trial only on separate ReportMyUP tool) |
| [Benefitfocus ACA Compliance](https://benefitfocus.com) | Cloud benefits administration platform featuring integrated ACA eligibility tracking, measurement period alerts, and 1094-C/1095-C e-filing. | ~$263.1M pre-acquisition revenue ($570M acquisition by Voya Financial, ~$8.8B–$9.0B market cap) | Core benefits admin starts ~$2–$4+ PUPM; standalone or bundled ACA compliance quoted by employee lives under management | 0-day free trial (no free tier; requires sales demo and SOC 2/PHI data scoping) |
| [Greenshades](https://greenshades.com) | Payroll and tax compliance platform supporting year-end 1094-C/1095-C preparation, employee self-service portal delivery, and federal/state e-filing. | ~$24.2M–$27.3M est. annual revenue (~153–173 employees) | HR Plus starts at $4 PEPM (basic ACA) and HR Complete at $6 PEPM (advanced ACA); Payroll & HR $7–$13+ PEPM; 1095-C hosting $0.99/form (+~18% setup fee) | 0-day free trial (no free tier; requires guided sales demo) |
| [Trusaic](https://trusaic.com) | Dedicated ACA compliance and regulatory reporting platform providing monthly workforce monitoring, IRS Letter 226J penalty mitigation, and AIR e-filing. | ~$15.8M–$25M est. annual revenue | Municipal/public-sector ACA tracking contracts start ~$1,000–$1,300/mo (~$12,000+/yr), scaling by headcount and tier (*ACA Essential* vs. *ACA Complete*) | 0-day free trial (no free tier; requires sales demo and penalty-risk assessment) |
| [SyncStream](https://syncstream.io) | Cloud-based ACA compliance and workforce reporting platform automating employee measurement periods, 1095-C generation, and state individual mandate filings. | ~$10M–$19.1M parent Selerix est. annual revenue (acquired Nov 2024; 40,000+ companies served) | Parent Selerix platform benchmarked at ~$3–$8 PEPM (+$1,000–$15,000+ implementation); SyncStream/HRlogics ACA quoted annually by headcount | 0-day free trial (no free tier; requires custom sales demo) |
| [Tango Health (Benefitfocus)](https://benefitfocus.com) | Full-service ACA compliance software and managed service offering automated data aggregation, line-code generation, and IRS penalty resolution. | ~$5M–$25M pre-acquisition est. revenue (acquired by Benefitfocus / Voya Financial, $570M buyout) | Core platform ~$2–$4+ PUPM via Benefitfocus; ACA managed services quoted by PEPY/per-form (legacy Decision Assist Standard had $0 baseline tier) | 0-day free trial (no free tier; requires sales demo and PHI/payroll data scoping) |
| [Integrity Data (ACA Compliance Solution)](https://integrity-data.com) | Comprehensive ACA tracking and reporting suite integrating with Microsoft Dynamics and standalone payroll systems for year-round compliance. | ~$5.5M est. annual revenue (~47 employees) | Starts at $1,500/yr (entry-level annual subscription); optional print-and-mail fulfillment ~$3.50/form | 0-day self-serve free trial (no free tier; offers free consultation and custom software demo) |
| [BoomTax](https://boomtax.com) | Cloud tax compliance platform for importing spreadsheet or payroll data to generate, distribute, and e-file Forms 1095-B and 1095-C with TIN matching. | Privately held, undisclosed revenue (lean boutique team founded 2015; 40,000+ business customers) | Volume-tiered pay-per-form starting as low as $0.69/form for 1095-B/1095-C e-filing (no annual subscription or setup fees) | Unlimited-day free-to-start tier (free account setup, Excel/XML/QuickBooks import & IRS validation; pay only to e-file, download, or print/mail) |

---

## 🤝 Contributing

Contributions are welcome! To add an open-source ACA compliance tool, HL7/FHIR engine, IRS Form 1094-C/1095-C library, or commercial SaaS platform:

1. Fork this repository and create a feature branch.
2. Add the project to the appropriate category—keep **open-source entries sorted descending by GitHub/GitLab stars** (with the `style=social&color=white` Stars_Badge linking to its stargazers page) and **SaaS entries sorted descending by company revenue/valuation** (with specific pricing and free-tier/trial limits).
3. Submit a pull request with a brief summary of the tool and verified links.

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=ishandutta2007/Awesome-ACA-Healthcare-Compliance&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-ACA-Healthcare-Compliance&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome ACA & Healthcare Compliance Software**! 🙏

If this curated directory helped you or your team with ACA reporting, HL7 FHIR interoperability, or healthcare compliance research, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new open-source tools or updated SaaS benchmarks
- 📢 **Sharing** it with your engineering, HR, or healthcare compliance network

☕ **[Buy me a coffee on GitHub Sponsors](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!

## 📜 License

This repository is licensed under the [MIT License](LICENSE).
