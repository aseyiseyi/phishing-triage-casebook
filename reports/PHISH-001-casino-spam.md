# PHISH-001: Casino Bonus Spam from Disposable Domains

| Field | Value |
|---|---|
| Date analyzed | 2026-12-04 |
| Analyst | Paul Olayide |
| Sample | phishing_pot `email/sample-10041.eml` (received 2026-04-18 19:02 UTC) |
| Type | **Malicious spam (gambling scam)**, not credential phishing |
| Severity | Low |
| Status | Closed |
| Verdict | **Malicious. Block infrastructure, no escalation.** |

## Summary
An email impersonating "Kaleo Casino" offered a "350% up to C$2000 + 1000 free spins" bonus. Header analysis, link extraction and enrichment show a spam campaign built on cheap, disposable infrastructure: three domains from the same registrar, created around the same time, sent from a rented cloud server. Microsoft's filter scored it SCL 8 and delivered it to Junk.

## Email details
| Field | Value |
|---|---|
| From | "Kaleo Casino" `Kaleo@nevysballfly[.]com` |
| Subject | Unlock 350% up to C$2000 + 1000 FS and supercharge your play from the very first spin! |
| Return-Path | `<>` (empty) |
| Sending IP | 66.228.58.220 |
| SPF / DKIM / DMARC | pass / pass / pass |
| Spam Confidence Level | 8 (delivered to Junk) |

## Indicators of Compromise (defanged)
| Type | Value | Role |
|---|---|---|
| Domain | nevysballfly[.]com | Sending domain |
| Domain | woondsplay[.]com | Click destination and tracking pixel |
| Domain | imgprom[.]com | Image hosting for the email |
| IP | 66.228.58.220 | Sending server (Linode, AS63949) |
| URL | hxxps[://]woondsplay[.]com/index[.]php?... | Main call to action (6 buttons) |
| URL | hxxp[://]woondsplay[.]com/track/index[.]php?... | Open tracking pixel |

## Enrichment
| Indicator | VirusTotal | Other findings |
|---|---|---|
| nevysballfly[.]com | 0/92 | Registrar Namecheap, created about 1 year ago. Whois lookup now fails. |
| woondsplay[.]com | **9/92** (phishing, malicious, malware, spam) | Registrar Namecheap, created about 1 year ago. URLScan: last seen 5 months ago, domain **no longer resolves**. |
| imgprom[.]com | 0/92 (community score -1) | Registrar Namecheap, created about 1 year ago |
| 66.228.58.220 | n/a | AbuseIPDB 0%, no reports. Linode cloud server, hostname `66-228-58-220.ip.linodeusercontent[.]com` |

## Evidence
**VirusTotal: woondsplay[.]com flagged by 9 of 92 vendors**
![VirusTotal result for the click domain](../screenshots/phish-001-vt-woondsplay.png)

**URLScan.io: the landing domain no longer resolves**
![URLScan DNS error for the click domain](../screenshots/phish-001-urlscan-dns-error.png)

**AbuseIPDB: the sending IP has no reports (a clean Linode cloud server)**
![AbuseIPDB result for the sending IP](../screenshots/phish-001-abuseipdb-sender-ip.png)

## Red flags
1. **Display name and domain don't match:** "Kaleo Casino" sends from a random-looking domain.
2. **Empty Return-Path:** the sender doesn't want bounces back.
3. **Forged X-Mailer:** claims "Gmail," but the email came from the sender's own server.
4. **Split infrastructure:** different domains for sending, links and images, so blocking one doesn't stop the campaign.
5. **Shared fingerprint:** all three domains use the same registrar and were created around the same time, which points to one operator.
6. **Tracking IDs in links** (`lm=`, `zxjoj=`) that can confirm which recipient clicked.
7. **Too good to be true offer** with urgency.

## Analysis
* **Authentication passed, but that only proves the email was not spoofed.** The spammer owns nevysballfly[.]com and configured SPF, DKIM and DMARC correctly. Passing authentication does not mean the sender is trustworthy.
* **The sending IP has a clean reputation.** Spammers rotate through freshly rented cloud servers, so IP reputation alone would have missed this. The domains and the content carried the evidence.
* **The landing domain is now dead,** which is typical of disposable spam infrastructure. Because the page could not be loaded, there is no evidence of a credential harvesting form, so the email is classified as malicious spam rather than credential phishing.
* **Analyst safety:** the URL was scanned on URLScan.io with tracking parameters removed, so the recipient's ID was not sent to the attacker's server.

## Actions (as a SOC would take them)
1. Block the three domains at the email gateway and web proxy.
2. Search all mailboxes for the same sender domain or subject, and purge matching messages.
3. Check proxy and DNS logs for any user who visited woondsplay[.]com. If anyone did, follow up with that user.
4. Block the sending IP temporarily (cloud IPs get reassigned, so not permanently).
5. Report the abuse to Linode (`abuse@linode.com`, from Whois).

## Lessons Learned
* "Pass" on SPF, DKIM and DMARC means "not spoofed," not "safe."
* A clean IP does not clear an email. Check the domains and the links.
* Defang every IOC, and strip tracking parameters before scanning a URL.
