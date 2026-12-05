# PHISH-002: Family Member Impersonation Sent from a Compromised University Account

| Field | Value |
|---|---|
| Date analyzed | 2026-12-04 |
| Analyst | Paul Olayide |
| Source | Real email from the analyst's own Gmail Spam folder (received 2026-12-04 15:49 UTC) |
| Type | **Display name spoofing via a compromised third party account** (malicious link lure) |
| Severity | Medium |
| Status | Closed. Reported to Google as phishing. |
| Verdict | **Malicious** |

> Privacy note: the recipient's address, the family member's name and the compromised student's account ID are redacted. Indicators that identify the attacker's infrastructure are kept.

## Summary
An email appearing to come from the recipient's sister, with the subject "(3 pics) from [sister's name]", contained a single link and an emotional hook. Header analysis showed the sister's account was **not** involved: only the display name was set to her name. The email was actually sent from a **compromised student Microsoft 365 account at Mahasarakham University (Thailand)** through Microsoft's own mail servers. The link pointed to a domain registered only hours before the email arrived. The recipient reports receiving similar emails over a period of time.

## Email details
| Field | Value |
|---|---|
| Display name | [Sister's name] (spoofed) |
| From address | `[student ID]@o365.msu[.]ac[.]th` |
| Subject | (3 pics) from [sister's name] |
| Sending infrastructure | Microsoft 365, Asia Pacific (Japan East) outbound servers |
| Sending IP | 2a01:111:f403:c405::5 (Microsoft) |
| SPF / DKIM / DMARC | pass / pass (`mahasarakham.onmicrosoft.com`) / **fail** |
| Body encoding | Base64 |
| Gmail result | Delivered to Spam |

## Decoded body
> On Friday, December 04, 2026 08:42 AM, [sister's name] wrote:
> I just wanted to share those pictures but, I knew they might stir up the past `hxxps[://]ginrt[.]rjhoarsd[.]com/#e`
>
> *(hundreds of blank lines)*
>
> "Be content to act, and leave the talking to others." (quote attributed to Baltasar Gracián)

## Indicators of Compromise (defanged)
| Type | Value | Notes |
|---|---|---|
| URL | hxxps[://]ginrt[.]rjhoarsd[.]com/#e | Only link in the email |
| Domain | rjhoarsd[.]com | Registered through Namecheap **about 6 to 7 hours before the email arrived** |
| Sender domain | o365[.]msu[.]ac[.]th | Legitimate university tenant; one account compromised |

## Enrichment
| Indicator | Result |
|---|---|
| rjhoarsd[.]com (VirusTotal) | 0/92, tagged **dga**, created 11 hours before lookup, registrar Namecheap |
| ginrt[.]rjhoarsd[.]com (URLScan.io) | **Never seen:** no record of this hostname before this investigation |
| Sending IP | Microsoft outbound mail infrastructure, so IP reputation does not apply |

## Evidence
**Gmail authentication summary: SPF and DKIM pass, DMARC fails (personal details and the student ID redacted)**
![Gmail Show original summary](../screenshots/phish-002-gmail-auth-summary.png)

**CyberChef: Base64 body decoded and the link extracted (From Base64, Extract URLs, Defang URL)**
![CyberChef decoding the email body](../screenshots/phish-002-cyberchef-decoded.png)

**VirusTotal: rjhoarsd[.]com created hours earlier, 0 of 92 detections, tagged dga**
![VirusTotal result for the link domain](../screenshots/phish-002-vt-rjhoarsd.png)

**URLScan.io: hostname never seen before**
![URLScan showing the hostname was never seen](../screenshots/phish-002-urlscan-never-seen.png)

## Red flags
1. **Display name does not match the address:** a family member's name on a numbered university student account in Thailand.
2. **DMARC failed:** the signing domain (`onmicrosoft.com`) does not align with the From domain (`msu.ac.th`).
3. **Brand new domain:** registered hours before the email was sent. Newly registered domains are one of the strongest phishing signals.
4. **Random looking domain name:** VirusTotal tags it **dga** (Domain Generation Algorithm), meaning the name looks machine generated.
5. **Social engineering:** curiosity ("3 pics"), emotion ("stir up the past"), a trusted family name, and a fake reply chain.
6. **Filter evasion:** Base64 encoded body, hundreds of blank lines, and an unrelated quote added as "innocent" filler text to dilute spam signals.

## Analysis
* **The sister's account was not compromised.** This is display name spoofing. Only the name shown in the inbox was faked.
* **A real but unrelated account was compromised.** Because the email was sent through a legitimate Microsoft 365 tenant, SPF and DKIM passed and the sending IP belongs to Microsoft. Reputation checks on the IP or sender domain would show nothing wrong. DMARC alignment, the display name mismatch and the domain age exposed it.
* **0/92 on VirusTotal does not mean clean.** A domain that is only hours old has not been seen or scored by vendors yet. "Unknown" and "safe" are different things.
* **Attackers rotate fresh domains.** Disposable domains registered right before a send let the campaign stay ahead of blocklists, which matches the recipient's report of repeated similar emails.

## Actions
**Taken:**
1. Reported the email to Google using **Report phishing**.
2. Notified the family member that her name is being used, so relatives can be warned.

**As a SOC would handle it:**
1. Block `rjhoarsd[.]com` at the web proxy and DNS filter, and consider blocking newly registered domains (under 30 days old) by policy.
2. Search mailboxes for the same subject pattern or sender tenant, and purge matching messages.
3. Check proxy logs for any user who visited the domain.
4. Notify Mahasarakham University (via the abuse contact in its Whois or Microsoft's abuse reporting) that one of its accounts is compromised.

## Lessons Learned
* Always compare the display name with the **actual address**. Display name spoofing is the simplest and most common impersonation trick.
* A compromised legitimate account passes SPF and DKIM. **DMARC alignment** and **domain age** are what catch it.
* **Domain age is one of the most valuable checks in phishing triage:** a domain created hours ago with 0 detections is suspicious, not clean.
* Protect third party victims in reports. The student whose account was stolen is a victim too, so their ID is redacted.
