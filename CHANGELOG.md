# Changelog

All notable changes to this project are listed here.

## [1.0.0] - Unreleased

First public release.

### Fixed

- **2nd approver at Submit:** BC's API returns the 2nd Requisition Approval option as its caption (`Not Sent`), not `APPROVAL NOT SENT`, so a pending 2nd approval wasn't recognised when the 1st approver submitted. Their signature went on "Approved By:" instead of "Signed By:", and the 2nd approver was only emailed later by the cron sweep. Requisition approvals and card statements now both recognise it.
- **2nd approver on a re-sent invoice:** when an invoice was sent for requisition approval again, the 2nd approver's link from the earlier round was still open and marked emailed, so the new round sent no email and set 2nd Requisition Approval to Sent. An open 2nd-approver link older than the current 1st approval is now replaced with a fresh one and emailed.
- **Requisition approval page layout:** the G/L box now gets the full width of the panel (3/5 beside the amount when splitting), so the 13/13 counter no longer covers the code. "Don't know the G/L" sits on its own line underneath so its label isn't cut off.

- **Card statements:** BC uploads the statement PDF and the server lists its cardholders and charges. The issuer is recognized from the PDF; parsers for Huntington and U.S. Bank business cards are included. PDFs are read from their text layer first, and docTR (on the server) is only used for scanned pages.
- **Receipts portal:** managers sign in with Microsoft 365, upload a receipt per charge (photo, PDF or HEIC) and enter the G/L string. Charges coded to more than one G/L are listed on the Requisition Form with a total per G/L.
- **Receipt checking (optional):** with `OCR_READ_RECEIPTS=true`, each receipt is read and compared with the charge amount and date. Reading runs in a separate worker and stops after `OCR_TIMEOUT_SECONDS` (default 5); a receipt that times out is still attached and the user is asked to explain it. Off by default, so receipts are simply attached.
- **Write-back to BC:** invoice lines with dimensions, receipts as attachments, comments on anything that didn't match, and an e-signed `RequisitionForm-<no.>-signed.pdf`.
- **Requisition approval:** email link to the manager, optional 2nd approver, delegates, and an "Approved" email to the BC user who sent the statement or requisition.
- **Email through Microsoft Graph:** the server sends as one Microsoft 365 mailbox (`MAIL_FROM`) using the Entra app, with no mailbox password, so it isn't affected by Microsoft retiring password authentication for SMTP. Exchange RBAC for Applications limits the app to that one mailbox. SMTP (`MAIL_METHOD=smtp`) is available for non-Microsoft providers. Test with `python -m reqapproval.mailer you@example.com`.
- **Deployment:** systemd units, an nginx site, and an optional allow list that limits `/api/` to Business Central's published addresses (`deploy/update-bc-allowlist.py`). Install guide for Ubuntu 24.04 and Debian 13.
