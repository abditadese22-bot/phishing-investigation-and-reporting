# Phishing Investigation & Reporting

**Case PH-001** · Simulated incident · 22 December 2026 · Abdi Tadese Alemu

[Incident report (PDF)](./004-%20Report/PH-001-Phishing-Incident-Report.pdf) · [Simulated email](./001-%20Evidence/PH-001-Simulated-Email.txt) · [Investigation log](./003-%20Analysis/PHISHING%20INVESTIGATION%20LOG.txt) · [Indicator table (CSV)](./003-%20Analysis/PH-001-IOC-TABLE.Csv)

## Verdict

I assessed the email as **likely phishing** with **high confidence**. It appeared to come from Kijani’s IT Service Desk. Both the reply address and the mailbox review link pointed to a different domain, and the email failed DMARC.

I rated the severity **medium (provisional)**. The sample showed one recipient. Without click or sign-in logs, I could not determine whether the recipient followed the link or whether anyone gained access to the account.

## What I found

The numbers below match the [four investigation screenshots](./002-%20Screenshots/).

| Screenshot | Observation | Why it mattered |
| --- | --- | --- |
| **01** · Sender and reply address | The visible sender used `kijani[.]example`. Replies went to `box-review[.]example`. | An outside service could handle support tickets, but the sample gave no evidence that Kijani authorized this domain. |
| **02** · Email authentication | SPF passed for `box-review[.]example`. There was no DKIM signature. DMARC failed. | The SPF result applied to a different domain from the visible sender. No DKIM signature verified the visible domain either. |
| **03** · Message and link | At 09:12, the email claimed the mailbox was 99% full and warned that incoming mail would stop at 11:00. | The recipient had less than two hours to act. The link used `portal.box-review[.]example`, tying it to the reply domain. |
| **04** · Five indicators | I recorded one domain, one URL, two email addresses and one IP address. | The reference `4812` connected the link, message body and several headers. A legitimate ticketing system could also reuse a reference. |

## How I investigated

I reviewed the headers and message in Notepad, inspected the disabled link as text and checked the indicator table in Excel. I used PowerShell to verify the project file list. All indicators are fictional and should stay out of live blocklists.

## Recommended response

My first question for the recipient would be whether they opened the link or entered credentials. I would ask through a trusted channel, preserve the message and search for other copies using the Message-ID and URL.

If the recipient entered credentials, I would escalate to the identity team for a password reset, session revocation and a review of sign-ins, multifactor authentication methods and mailbox rules. I took no live response actions in this simulation.
