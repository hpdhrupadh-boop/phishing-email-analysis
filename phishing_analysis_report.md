# Phishing Email Analysis Report

**Sample file:** `sample_phishing_email.eml` (fictional sample using reserved `.example` domains)
**Tools used:** Text editor, Google Admin Toolbox Messageheader
**Verdict:** Phishing (high confidence)

## 1. Summary

The email impersonates "PayPal Security Team" and claims the recipient's account is limited. It pressures the recipient to click a link and open an attachment within 24 hours. Header analysis, link inspection and content review all show clear phishing traits.

## 2. Indicators Found

| # | Category | Finding | Evidence |
|---|----------|---------|----------|
| 1 | Spoofed sender | Display name impersonates PayPal, but the address uses a lookalike domain (digit `1` replacing letter `l`) | `From: "PayPal Security Team" <service@paypa1-security.example>` |
| 2 | Mismatched Reply-To | Replies go to a different, unrelated domain | `Reply-To: <support-recovery@mail-helpdesk.example>` |
| 3 | Failed authentication | Sender cannot be verified | SPF = fail, DKIM = none, DMARC = fail |
| 4 | Suspicious mailer | Bulk-mail script sent from a cheap hosting server | `X-Mailer: PHPMailer 5.2.1`, `srv-4471.cheap-host.example` |
| 5 | Suspicious origin | Earliest hop is an unidentified server | Origin IP `203.0.113.57`, hop shows `unknown` |
| 6 | Mismatched URL | Link text shows one site, href goes to another over unencrypted HTTP | Text: `https://www.paypal.example/secure/verify-account` / Real: `http://paypa1-security.example/login/verify.php?id=88213` |
| 7 | Urgent/threatening language | Creates panic to prevent careful thinking | "URGENT", "within 24 hours", "permanently suspended", "funds may be lost", "legal action" |
| 8 | Spelling/grammar and generic greeting | Errors and no personalization | "on you account", "confirm you information", "for you cooperation"; "Dear Valued Customer" |
| 9 | Malicious attachment | Executable disguised with a double extension | `Account_Verification_Form.html.exe` (`application/octet-stream`) |

## 3. Header Analysis

- **Authentication-Results:** SPF fail, DKIM none, DMARC fail (policy p=reject)
- **Return-Path:** `bounce@paypa1-security.example` (same lookalike domain)
- **Delivery path:** unknown -> mail-gateway.victim-corp.example -> mx.victim-corp.example (delivered in 9 seconds)
- Screenshots: `screenshots/header_analysis.png`, `screenshots/received_hops.png`

## 4. Social Engineering Tactics Used

- **Authority:** poses as a trusted brand's security team
- **Urgency and fear:** 24-hour deadline, threats of suspension and legal action
- **Deception:** link text hides the real destination
- **Call to action:** click a link and open an attachment to "restore access"

## 5. Recommended Actions

1. Do not click the link, reply, or open the attachment.
2. Report it as phishing in the email client and to the impersonated brand's abuse address.
3. Delete the email.
4. If anything was clicked or opened, change passwords from a clean device, enable MFA, and run a malware scan.
5. Block the sender domain and notify the security team (in an organization).

## 6. Conclusion

Nine independent indicators across the sender, headers, links, content and attachment confirm this is a phishing attempt. No single sign is conclusive alone, but together they leave no reasonable doubt.
