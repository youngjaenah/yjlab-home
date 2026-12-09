# Explorer for Mac Privacy Policy

{% if page.appstore %}**Effective date: 2026-12-17**
**Last updated: 2026-12-10**

This policy is for the Mac App Store edition of Explorer for Mac (**Explorer: File Manager** on the App Store).

{% else %}**Effective date: 2026-12-17**
**Last updated: 2026-12-10**

> **Notice of changes (announced 2026-12-10, effective 2026-12-17)** — Explorer 1.7.0 adds connecting to servers you add yourself (SFTP, FTP, WebDAV, S3-compatible storage) and Android phones over USB. Section 2 says what the App connects to, what it stores on your Mac, and that nothing is sent to the Operator. The summary now says the App also connects to a server when you add and open one. Until 2026-12-17, the [previous version](https://github.com/youngjaenah/yjlab-home/blob/3d666fd/_includes/explorer/privacy_en.md) applies.

{% endif %}나영재 (Youngjae Nah), doing business as YJLAB (the "Operator") provides the macOS app **Explorer for Mac** (the "App") and its paid upgrade **Explorer Pro** ("Pro"), and processes personal information in accordance with the Personal Information Protection Act of the Republic of Korea and other applicable laws.

{% if page.appstore %}> **Summary** — The App collects no data. There is no account, no analytics, and no advertising, and nothing about you or your files is sent to the Operator. Purchases are made through Apple's App Store and processed by Apple. The App connects only to servers you add yourself, and only when you open them. Network shares such as a NAS are reached through macOS when you open them.

{% else %}> **Summary** — The App does not collect your files, folders, or usage history, and contains no analytics or tracking (telemetry). The only time the App goes online by itself is to check for updates; it connects to a server only when you add and open one (section 2). Network shares such as a NAS are reached through macOS when you open them. Minimal information is processed only when you buy Pro and get your license, through our payment provider.

{% endif %}## 1. Information handled by the App

1. **Files and folders**: Information about the files and folders the App shows and manages is processed only on your Mac and is never sent to the Operator.
2. **Settings and history**: Tabs, Favorites, recent paths, view settings, saved searches, and similar data are stored only on your Mac.
{% if page.appstore %}3. **Purchases and the free trial**: Explorer Pro and the free 15-day trial are obtained inside the App through Apple's App Store with your Apple Account, and are processed by Apple. The App learns from macOS only whether Pro has been bought or the trial started, and keeps that on your Mac. It is checked on your Mac and is not sent to the Operator. The Operator receives no payment details and nothing from the App that identifies the buyer.
4. **File access**: The App's access to your files comes from the access you give it: the disk or folder you choose when you click **Grant Access**, and what you allow in the macOS privacy prompts. Your permission is kept on your Mac as a macOS bookmark (a system record of the folder you chose) and is not sent anywhere.
5. **Network connections**: The App makes no network connections of its own, apart from the App Store requests for the trial, the purchase, and Restore Purchase, which go to Apple through Apple's own frameworks. The only other connections are the ones you ask for: to a server you add (section 2). The App does not check for updates; updates come through the App Store.

{% else %}3. **License**: An imported license file (containing a name, email address, and order number) is stored on your Mac, and the App verifies it **offline**. It does not contact any server to do so.
4. **Update checks**: To see whether a new version exists, the App requests the update feed from `www.yjlab.io`. As with any web request, your IP address and the App version may reach the website host (GitHub). No system information is sent, and automatic update checks can be turned off in Settings.

{% endif %}## 2. Servers and phones you connect

### Connecting to servers (Explorer Pro)

The App can connect to a server you add yourself: SFTP, FTP, WebDAV or S3-compatible storage.

**What it connects to, and when.** Only the server whose address you entered, and only when you ask: when you click Connect, click the server in the sidebar, or open one of its folders. The App does not connect when it starts, does not reconnect by itself, and does not keep a connection open in the background. A connection that is no longer in use is closed after a few minutes. Your files travel between your Mac and that server and nowhere else. Over FTP without encryption, and over http, the password and the files are sent unprotected; the App warns you before you connect that way.

**What is stored, and where.** Everything stays on your Mac.

- The list of servers you chose to remember (type, address, port, user name, starting folder, display name) is kept in the App's support folder in your Library. It contains no password.
- Passwords, key-file passphrases and S3 secret keys are kept in the macOS Keychain and nowhere else. They are not synced to iCloud by the App and are never written to a settings file or a log.
- An SSH key file is not copied. The App only remembers where the file you chose is.
- The identity of a server you approved (an SSH host key, or a certificate you chose to trust) is kept in the same support folder, so the App can warn you if it changes.
- A server file you open or preview is downloaded to a temporary folder and removed when it is no longer needed. If you edited such a copy and did not upload it, the App keeps it and tells you where it is.

**What is sent to the Operator.** Nothing. The Operator does not receive server addresses, user names, passwords, file names, file contents or usage data. The App has no server of its own for this feature.

**How to remove it.** Right-click the server in the sidebar and choose Remove from Sidebar: the server's entry, its saved password and its saved identity are deleted from your Mac. Nothing on the server changes. To remove only the saved identity, choose Forget Saved Identity. You can also see and delete the saved passwords yourself in the Keychain Access app, under the name "Explorer: server password".

### Android phones over USB (Explorer Pro)

The App can show the storage of an Android phone or tablet plugged into your Mac with a USB cable. It reads and writes the phone's storage over the cable only, and only when you open the phone in the App; the contents of a phone you have not opened are not read. Nothing about the phone or its files is sent to the Operator or to anyone else.

The only things kept on your Mac are the phone's own name, stored in the App's settings together with the identifier macOS gives the device so that the phone is shown by that name the next time you plug it in, and temporary copies of the files you open or preview. A temporary copy is removed when it is no longer needed, at the latest when you quit the App. If you edited such a copy and did not upload it, the App keeps it and tells you where it is.

## 3. Personal information processed by the Operator

| Context | Items | Purpose | Retention |
|---|---|---|---|
{% unless page.appstore %}| Pro purchase | Name, email, country, order number, amount paid (the Operator never receives payment card details) | Order confirmation, license issuance, refunds and support, tax compliance | As required by law (e.g. 5 years for e-commerce payment records in Korea) |
| License issuance | License key, IP address | Verifying the purchase and generating the license file; abuse prevention | Not stored (discarded once the request is handled) |
| License delivery and re-sending by email | Email address, name, order number, IP address | Finding your purchase and emailing your license file; abuse prevention | Not stored, except a request counter per email address kept for 1 hour to prevent abuse |
{% endunless %}| Support requests | Email address, message content | Responding to inquiries | 1 year after the inquiry is resolved |
{% if page.appstore %}
The Operator processes personal information only when you write to support. Purchases are handled by Apple: the Operator does not receive your name, email address, Apple Account, or payment details.
{% else %}
The license file contains the name, email address, and order number from your purchase. It is delivered to you and is not kept separately on the Operator's servers.
{% endif %}
## 4. Sharing with third parties

The Operator does not provide your personal information to third parties, except where required by law.

## 5. Processors and international transfers

{% if page.appstore %}The Operator does not entrust personal information from the App to any processor and does not transfer it abroad, because the App sends the Operator nothing.

Purchases and the free trial are processed by Apple under Apple's own terms and privacy policy, as a service Apple provides to you directly.

This page (yjlab.io) is hosted by GitHub and uses Google Fonts to display text, so opening it may send your IP address to GitHub and Google.

{% else %}The following companies process personal information to provide the service. All are located outside Korea (in the United Kingdom or the United States). By purchasing, requesting a license, or contacting support, you consent to these transfers; if you do not, you cannot use those services (such as buying Pro). Using the free version is unaffected.

| Recipient | Country | Items | Purpose | When / how | Retention |
|---|---|---|---|---|---|
| Paddle.com Market Limited | UK | Name, email, country, payment information | Payment processing as Merchant of Record, taxes, invoices | At purchase, via the Paddle checkout | Per the provider's policy and applicable law |
| Lemon Squeezy, LLC (a Stripe company) | USA | Name, email, country, payment information | Payment processing as Merchant of Record, taxes, license key issuance (Lemon Squeezy purchases, until March 31, 2027) | At purchase, via the checkout page | Per the provider's policy and applicable law |
| Cloudflare, Inc. | USA | License key, email address, IP address | Running the license issuance server | When you request a license file or a re-send, over the network | Discarded after the request (except a 1-hour per-email request counter and the provider's short-lived security logs) |
| Resend, Inc. | USA | Email address, name, order number, license file | Sending license emails | When a license is issued or re-sent by email, over the network | Per the provider's policy |
| GitHub, Inc. | USA | IP address, App version | Hosting the website and update files | When you visit the website or the App checks for updates, over the network | Per the provider's policy |

The website (yjlab.io) uses Google Fonts to display text, which may send your IP address to Google.

{% endif %}## 6. Deletion

Personal information is deleted without delay once its retention period ends or its purpose is fulfilled. Electronic records are deleted in a way that cannot be recovered.

## 7. Your rights

You may request access to, correction of, deletion of, or suspension of processing of your personal information at any time by contacting us below, and we will act without delay. Information that must be retained by law{% unless page.appstore %} (such as payment records){% endunless %} may not be deleted until its retention period ends.

{% if page.appstore %}Information stored inside the App (settings, remembered servers, and so on) is on your Mac and can be deleted by you directly. Your purchase belongs to your Apple Account and is managed there.{% else %}Information stored inside the App (settings, license, and so on) can be deleted by you directly. To remove a license, go to Settings ▸ Explorer Pro ▸ Remove License.{% endif %}

## 8. Security measures

The Operator's principle is to process as little personal information as possible. {% if page.appstore %}The App sends nothing to the Operator, runs inside the macOS App Sandbox, and keeps server passwords in the macOS Keychain.{% else %}The App does not send your data anywhere, the license server stores no personal information beyond a 1-hour request counter per email address, and licenses are digitally signed to prevent forgery.{% endif %}

## 9. Children

The Operator does not knowingly collect personal information from children under 14.

## 10. Privacy officer

- **Officer**: 나영재 (Youngjae Nah)
- **Email**: support@yjlab.io

## 11. Changes to this policy

{% if page.appstore %}Changes to this policy will be announced on this page at least 7 days before they take effect.{% else %}Changes to this policy will be announced on the website at least 7 days before they take effect.{% endif %}
