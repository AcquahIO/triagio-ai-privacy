---
title: Triagio AI — Privacy Policy
permalink: /privacy-policy/
---

# Triagio AI — Privacy Policy

Updated 13 December 2026 for Triagio AI 0.4.1. The extension is currently in testing.

## What Triagio does

Triagio is a Chrome extension that organises client requests on a ticket board. Users can create tickets manually, connect Gmail to import emails, and enable automatic acknowledgement replies. Simple rules suggest priority, deadlines and tags on the device. Optional Luna analysis sends email text to OpenAI.

The planned paid release requires Google sign-in and a £6.99 monthly subscription for app access. Stripe processes payments and holds customer, subscription and invoice records. The active Triagio backend has no separate application database or password accounts. Existing records held by an older service are not automatically erased by updating the extension. Contact us for help with an older account.

## Data accessed and stored on your device

When you connect Gmail, Triagio accesses message metadata (including senders, recipients, subjects, timestamps and message/thread IDs) and email snippets or bodies to create tickets. It stores tickets, email text, client mappings, activity, import markers and settings in Chrome local storage and IndexedDB. Settings are not synchronised through Chrome sync in this build.

Messages that do not match a client can leave a sender, subject, message and thread identifiers and retry status on this device. Triagio uses these to let you assign a message to a client. Chrome notifications can show ticket subjects and snippets. Automatic acknowledgements start off and require your opt-in. You can also send a reply yourself.

Your Gmail access token and connection information are stored in Chrome local storage to make authorised requests. A separate billing sign-in token and Google identity are also stored locally. Disconnecting Gmail removes its locally stored access token and stops importing. Signing out removes both local tokens. Account-specific workspaces, settings and account identifiers remain on this device. You can also [revoke access through your Google Account](https://myaccount.google.com/connections). OpenID and email identity scopes allow the backend to verify the connected Google user.

Removing the extension or clearing its browser data deletes the local workspace. Exported backups include email content and should be kept private. Backups exclude Gmail tokens, API keys and account credentials. Moving a ticket to Trash keeps it recoverable, including in backups. Choosing **Delete permanently** in Trash removes the local ticket, conversation, drafts, associated activity and cached analysis. We keep message identifiers to prevent repeat imports. A new message can create another ticket. These actions leave your original Gmail messages and previously exported files unchanged. Delete unwanted backups separately.

## Optional AI processing

Luna is off by default and currently disabled on the test service. When enabled in a connected build, the extension sends the client name, email subject and up to 12,000 characters of email text to the Triagio API, which forwards them to OpenAI GPT-6 Luna. When enabled, this can happen automatically during Gmail refresh for matched messages. Requesting a ticket summary can also send recent thread text.

The API temporarily processes requests without writing tickets or messages to an application database. It forwards a separate Google sign-in token to Google for verification. Gmail read and send credentials stay between the extension and Google. The service checks the subscription with Stripe, and uses a Google user identifier and network IP address for temporary rate limiting. The service keeps its OpenAI key private.

The API requests `store: false` so generated responses are not stored for later retrieval through the Responses API. This does not remove OpenAI's separate abuse-monitoring retention. See [OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data) for provider policies and retention.

## Third parties

- **Google** handles billing sign-in, Gmail access, authorised replies and Google token verification.
- **Cloudflare** provides hosting and temporary request rate limiting for the subscription and optional AI service.
- **Stripe** handles hosted payment collection, payment methods, customer email/name, Google subject binding, subscription status, invoices and email-delivery markers. Payment card details are entered on Stripe's hosted pages and are not stored in the extension.
- **Resend** handles delivery of transactional subscription emails, receiving the recipient email/name, relevant subscription or payment details and the rendered message. The template includes an attached logo and does not request an external image.
- **OpenAI** processes email text to generate AI suggestions and summaries when enabled.

These providers process information under their own policies. Hosting providers may process network metadata as part of providing their services. The Worker application does not deliberately log email text, access tokens or API keys. Billing records and provider logs have separate retention from the local workspace. Deleting local tickets does not delete those records. Contact us for a data request, including help with provider-held records and applicable retention.

## Subscription and billing messages

The backend links your verified Google subject/email to your Stripe customer and checks your current subscription. Hosted Checkout collects payment. The customer portal manages payment methods, invoices and cancellation at the end of the paid period. Signed Stripe events trigger subscription confirmation, renewal, payment-failure, scheduled-cancellation, cancellation-completion and resumption messages. Stripe receipts or invoices may also be delivered according to its settings. Signing out or uninstalling does not cancel a subscription.

## Your controls

- Use manual tickets and local rules without enabling AI. The paid app still requires a subscription.
- Enable or disable Luna in Settings. Turning it off prevents future AI requests. It does not erase information already processed by providers.
- Connect, reconnect or disconnect Gmail in Settings.
- Enable or disable automatic replies. They start disabled for new workspaces.
- Edit and delete tickets, and export or restore a workspace backup.
- Remove the extension and delete any exported backups to remove device copies.
- Manage or cancel a subscription through the billing portal. Signed-in inactive subscribers can still export their local workspace backup.

We do not sell your data or use it for advertising. We use email information only to provide the requested ticket, summary and reply features.

## Google API Limited Use

Triagio AI's use and transfer of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements.

## Security

Production service requests use HTTPS. The API checks the approved extension origin, verifies a Google access token for the configured OAuth clients and checks paid access before AI calls. Stripe webhook signatures are verified before processing. OpenAI, Stripe and mail-delivery keys are excluded from the extension and backups. Local workspace storage is not an encrypted vault. Protect access to your device and browser profile.

## Contact

For privacy questions, deletion requests or help with an older account, email [charles@acquah.io](mailto:charles@acquah.io).
