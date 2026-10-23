# MedSwift Editable Prototype Design

## Goal

Create an editable version of the old MedSwift patient-record demo, with the same five sections and sample record details. Users can move a saved demo record between browsers and devices with a shareable URL, without a backend.

## Design

- Keep the compact, centered patient-card layout with a MedSwift header, patient banner, and horizontal tabs: Overview, Vitals, Medications, History, and Emergency.
- Use clearly labeled placeholders as starter content. Every displayed field in each section can be edited.
- Provide Edit, Save, and Cancel actions. Save writes the record to this browser's `localStorage` and updates a shareable URL snapshot. Cancel discards unsaved edits.
- Add a Copy share link action. The record is encoded in the URL fragment (`#record=...`), which the page reads on open and prioritizes over `localStorage`.
- Use a single dependency-free HTML page with inline CSS and JavaScript, suitable for opening locally from the project folder.
- Keep the page responsive and usable from keyboard controls; use visible labels and native form fields.

## Scope and limits

This is a UI prototype. A share link carries a snapshot; it does not provide live synchronization. Each new save needs a new link to transfer later edits. The link contains the full record and anyone with it can read the contents. The app itself must be hosted at a URL the other device can open; a local `file://` path only works on that machine. Keep records fictional. Do not use this for real patient information.

The URL fragment keeps record data out of the HTTP request to the app host, but the link still exposes the record to anyone who receives it. Long records may make impractically long URLs; a backend is the upgrade path if that limit matters.

The prototype does not provide accounts, secure authentication, RFID/NFC scanning, offline card access, hospital-system integration, or live cloud synchronization.

## Review checks

- All five tabs render the corresponding starter fields.
- Editing and saving a field updates the displayed value and retains it after reload.
- Cancel returns to the last saved value.
- Opening a copied share link in another browser loads the saved snapshot; saving there produces a new share link.
- The layout remains usable at phone and desktop widths.
