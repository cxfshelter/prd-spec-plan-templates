# Plan: Import contacts from a CSV file

Status: agreed | Owner: Noor | Last changed: 2026-12-29

## Goal
New customers type their contacts in by hand, or send us a spreadsheet and wait.
After this change, an admin imports the file without our help.
Done when: a file with 5,000 rows is imported in under a minute, and support
no longer imports files for customers.

## Decisions
These are settled. Don't change them without asking.
- D1. Only admins can import.
- D2. The file has a header row with name, email, company and phone. Only name is required. Other columns are ignored.
- D3. A row whose email already exists in the workspace is skipped. An import never changes an existing contact.
- D4. Rows without an email are always added.
- D5. Good rows are saved even if others fail. The answer lists each row that was left out, with its line number and the reason.
- D6. At most 5,000 rows and 2 MB per file. A bigger file is refused before anything is saved.
- D7. The admin who imports becomes the owner of the new contacts.

## Not in this change
- Matching columns by hand, Excel files, undoing an import, a screen.

## Where it goes
- src/contacts.js: the rules, next to createContact, using the same checks
- src/server.js: POST /contacts/import, takes the file as text/csv
- No new packages

## Steps
- [ ] 1. Read CSV text into rows, with quotes, commas and line breaks inside a field. Check: tests for each.
- [ ] 2. Import rows by D2 to D5 and D7. Check: one test per decision.
- [ ] 3. Add the address, with D1 and D6. Check: a member gets an error, and a file with 5,001 rows saves nothing.
- [ ] 4. Run all tests. The three old ones pass unchanged.

## Open questions
Stop and ask before a step that depends on one of these.
- Q1. Files from Excel can use semicolons instead of commas. Do we accept both? Step 1.
- Q2. Without a screen, an admin has to call the API. Is that enough to end the imports by support? Step 3.

## Notes
Write here what turned out differently while building.
