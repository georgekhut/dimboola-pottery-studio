# Leaving Zoho (decided 4 Dec 2026)

## Decision
Zoho CRM and Zoho Flow are no longer used. Reasons:
- Acuity already holds every client, their booking history and the marketing-consent answer, and exports them to CSV.
- The Workshop Manager app holds pots, firings and the "Ready to collect" list. Nothing in the app ever read from Zoho.
- Free CRM has no custom modules, so it cannot hold pots, and it cannot know when pots are ready.
- Flow 1 (Acuity → CRM Contact) copied contacts nobody used, and needed Flow Standard (US$ plan, renews 9 Dec 2026) plus upkeep after bad postcodes/emails stopped it on 20 Nov.

## Replacements
- **Contacts and consent:** Acuity (Reports → Import/Export → Export to Spreadsheet).
- **Pots-ready texts:** Workshop Manager → ⑥ Ready to collect → "Text" link per client, from your own phone. Wording is editable. Mac needs an iPhone with Text Message Forwarding to send SMS to non-Apple phones.
- **Marketing email:** Squarespace Email Campaigns (opt-in via an Acuity intake question). Past clients have no consent record, so send one "would you like to hear from us?" email first.
- **App changes:** the Zoho CSV export (added 4 Dec) was removed; Text link and wording box added.

## Shutdown checklist
1. Turn OFF both flows in Zoho Flow (copy flow and original). Confirm no new rows appear in CRM after a test booking.
2. Back up: CRM Contacts → Export (CSV) and Setup → Data Administration → Export/backup. Save in Dropbox, not the GitHub folder.
3. Cancel Flow Standard (Zoho Store → Subscribed Services) before the 9 Dec renewal.
4. Wait a week or two, then delete the CRM account (Setup → General → Company Settings → Company Details → Delete CRM account; needs Free edition and a single user).
5. Close the Zoho account (accounts.zoho.com → Settings → Close Account). Permanent: deletes data in all Zoho apps.
6. Tidy: delete exported CSVs when no longer needed; delete `zoho-contacts-past-clients-2026-12-04.csv` from Dropbox › to-import.

## Texting (built 4 Dec 2026): ⑧ Messages tab
- **Collection notice:** recipients = everyone with pots Ready. Enter availability once ({times}); message fills {first}, {class}, {made} (date the class was made), {n}. One text per mobile number. Text links open Messages on the Mac (needs iPhone with Text Message Forwarding); each click is logged ("texted 2 days ago", undo).
- **Early-bird notice:** filter = people who did a term course (class with 2+ sessions) / every class / class name contains. One text per mobile, most recent class. {next} and {link} entered once. "Reply STOP to opt out." is added automatically. CSV export of ticked clients for a bulk SMS service.
- **Do not text list:** numbers added by hand when someone replies STOP (the app cannot read replies). Stored in the data file under `messages.optOut`; the sent log is `messages.log`.
- **Consent (decision 4 Dec):** George chose to text past clients with an opt-out line (inferred consent from an existing relationship). ACMA says inferred consent is weaker than express consent and does not cover messages straight after a purchase. Express consent (Acuity consent question) is the safer route; revisit before a big early-bird send. Honour STOP within 5 working days.
