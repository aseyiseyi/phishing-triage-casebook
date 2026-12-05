# Phishing Triage Casebook

A SOC (Security Operations Center) Tier 1 project: investigate real phishing and spam emails using **only free, browser based tools**, then document each one as an incident ticket.

Samples come from [phishing_pot](https://github.com/rf-peixoto/phishing_pot), a public collection of real phishing emails captured by honeypots, and from the analyst's own Spam folder (with personal details redacted).

## Workflow
1. **Headers:** trace the `Received` chain (bottom up) to find the real sending server, and compare From, Return-Path and Reply-To.
2. **Authentication:** check SPF (Sender Policy Framework), DKIM (DomainKeys Identified Mail) and DMARC (Domain based Message Authentication, Reporting and Conformance) results.
3. **Extract IOCs** (Indicators of Compromise): pull URLs, domains and IPs from the body with CyberChef, then defang them.
4. **Enrich:** VirusTotal, AbuseIPDB, Whois and URLScan.io.
5. **Classify and decide:** credential phishing, malware delivery, BEC (Business Email Compromise) or spam, then recommend response actions.
6. **Document** the case in `reports/`.

## Tools
| Tool | Used for |
|---|---|
| MXToolbox Email Header Analyzer | Reading headers |
| CyberChef | Extracting and defanging URLs |
| VirusTotal | Domain and URL reputation |
| AbuseIPDB | Sending IP reputation |
| ARIN Whois / who.is | Network and domain ownership |
| URLScan.io | Safely viewing landing pages without visiting them |

## Cases
| Case | Subject | Type | Verdict |
|---|---|---|---|
| [PHISH-001](reports/PHISH-001-casino-spam.md) | Casino bonus offer from disposable domains | Malicious spam | Block infrastructure |
| [PHISH-002](reports/PHISH-002-family-impersonation.md) | Family member impersonation from a compromised university account | Display name spoofing | Malicious, reported |

## Analyst safety rules
* Never click links or open attachments from samples.
* Defang every IOC in reports (`hxxps[://]example[.]com`).
* Strip tracking parameters before scanning URLs, so the recipient is not confirmed to the attacker.
* Use unlisted or private scans when a URL could expose a real victim.
* Redact personal details of the recipient, family members and third party victims (such as the owners of compromised accounts).
