# Phishing investigation and reporting

**PH-001 · Simulated mailbox warning** · Abdi Tadese Alemu · 22 December 2026

**Verdict — likely phishing, high confidence.** A message claiming to be from Kijani’s IT Service Desk said the mailbox was 99% full. It arrived at 09:12 and threatened to stop incoming mail at 11:00. The reply address and storage link led outside Kijani, and the message failed DMARC.

**Severity — medium, provisional.** The sample showed one recipient. I had no click or sign-in logs, so I could not establish whether the recipient followed the link, entered credentials or lost control of the account.

[Incident report (PDF)](./004-%20Report/PH-001-Phishing-Incident-Report.pdf) · [Simulated email](./001-%20Evidence/PH-001-Simulated-Email.txt) · [Investigation log](./003-%20Analysis/PHISHING%20INVESTIGATION%20LOG.txt) · [Five indicators (CSV)](./003-%20Analysis/PH-001-IOC-TABLE.Csv)

## Why an SPF pass still looked suspicious

I reviewed the message in Notepad, inspected the disabled link as text and checked the indicators in Excel. The [authentication results and From address](./001-%20Evidence/PH-001-Simulated-Email.txt#L5-L9) explain the apparent contradiction.

| Evidence | What I found | How I interpreted it |
| --- | --- | --- |
| [01 · Sender](./002-%20Screenshots/01-Email%20Headers.png) | The visible sender used `kijani[.]example`. Replies went to `box-review[.]example`. | An authorized support vendor could explain the mismatch. The sample contained no vendor record. |
| [02 · Authentication](./002-%20Screenshots/02-Email%20-%20Authentication-Results.png) | SPF passed for `box-review[.]example`. DKIM was absent. DMARC failed. | The SPF domain did not align with the visible From domain. There was no aligned DKIM signature either. |
| [03 · Request](./002-%20Screenshots/03-Suspicious-Email-Content.png) | The link used `portal.box-review[.]example`. | The link and reply address shared the same parent domain. The deadline gave the recipient less than two hours to check the request. |
| [04 · Indicators](./002-%20Screenshots/04-IOC-TABLE.png) | One domain, one URL, two email addresses and one IP address. | I would use the URL and Message-ID to look for other copies. All indicators in this exercise are fictional. |

## Tracing reference `4812` with PowerShell

On 29 December, I checked where the reference appeared in the original sample. To repeat the check, run this command in PowerShell from the project’s top folder.

```powershell
Select-String -LiteralPath '.\001- Evidence\PH-001-Simulated-Email.txt' -Pattern '4812' | Select-Object LineNumber, Line
```

[05 · PowerShell results](./002-%20Screenshots/05-PowerShell-Reference-4812.png) show six matches on lines **1, 3, 11, 13, 23 and 29**. I found the number in the Return-Path, mail queue ID, Reply-To, Message-ID, message body and URL.

All six matches came from the same email. To establish whether `4812` was a genuine ticket, I would need an independent record from the help desk.

## What I would do next

1. Preserve the email and search for other recipients using the Message-ID and URL.
2. Contact the recipient through a trusted channel. Ask separately whether they opened the link and whether they submitted credentials.
3. If they submitted credentials, escalate to the identity team for a password reset, session revocation and a review of sign-ins, MFA methods and mailbox rules.

These are recommendations. I took no live response actions.

## PH-002 · Testing for a possible false positive

**My decision was to investigate further.** I considered a fictional help desk update to see how a rule that flags every external Reply-To address would perform. Both messages would trigger it.

| What I compared | PH-001 · Mailbox warning | PH-002 · Help desk update |
| --- | --- | --- |
| Reply address | External | External |
| Authentication | DMARC failed, DKIM absent | DMARC and DKIM passed |
| Ticket context | Reference `4812` appears within the email | The ticket number matches an existing request with an approved provider |
| Requested action | Follow an external link before 11:00 | Read a status update with no link, attachment or sign-in request |

The second message looks plausible, but a matching ticket number leaves two questions open. Is the exact reply address on the approved vendor record? Does the ticket belong to this recipient and describe the same request? I would check both through the internal help desk portal.

| If the independent check shows… | My decision |
| --- | --- |
| The address, recipient and request all match, with no other warning signs | Close the alert as a likely false positive. |
| The ticket is for a different person or request | Keep the alert open and verify with the help desk. |
| The address differs from the vendor record | Escalate the mismatch for review. |

PH-002 is a hypothetical comparison. The report, screenshots and PowerShell results cover PH-001 only.

[Microsoft email authentication guidance](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-troubleshoot) · [Phishing investigation playbook](https://learn.microsoft.com/en-us/security/zero-trust/security-operations-playbook-phishing)
