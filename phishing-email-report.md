# 📧 Phishing Email Analysis Report

## 📝 Sample Email Summary
- **Subject:** Urgent: Confirmation Required for Invoice & Down Payment Details
- **Date:** 12 May 2025
- **From:** cert@etsdc.com
- **Attachment:** Proforma Invoice

---

## 🚨 Phishing Indicators

| Indicator | Details |
|----------|---------|
| **Sender Spoofing** | From address is `cert@etsdc.com`, but SPF/DKIM fail |
| **SPF/DKIM/DMARC** | SPF: Softfail, DKIM: None, DMARC: Fail |
| **Urgency & Social Engineering** | “Please confirm... swift response” |
| **Attachment** | Invoice file — potential malicious payload |
| **Grammar** | Minor language issues |
| **Return-Path/IP** | `185.222.57.74` — not matching real ETSDC servers |
| **Header Action Recommended** | Reject |
| **Link** | http://secure-web.cisco.com/1fDCF4DaqSjUAy2RVmJk..... | Not a legitimate link

---

## 🔐 Risk Analysis
- **Risk Level:** High
- **Impact:** Victim may send real money to attacker.
- **Exploit Type:** Business Email Compromise (BEC), Invoice Scam.

---

## 🛡 Recommendations
- Do not open attachments from unknown sources.
- Confirm payment requests via official phone channels.
- Block IP `185.222.57.74` if malicious activity is confirmed.
- Configure proper SPF, DKIM, and DMARC policies.




## 📧 Sample Phishing Emails

### 🖼️ Screenshot 1

![Phishing Email ](screenshots/email_sample.png)

- Sender: suspicious domain
- Attachment: `.html` file
- Fake invoice with malware

---

### 🖼️ Screenshot 2

![Phishing Email 1](screenshots/Google-analyzer.png)

- Sender email: `cert@etsdc.com`
- Subject: `Urgent: Confirmation Required for Invoice & Down Payment Details`
- Issues:
  - SPF softfail with IP Unknown!
  - DKIM none
  - DMARC failed

