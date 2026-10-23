# MedSwift Shareable Snapshot Links Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let users transfer a saved demo record between browsers or devices with a shareable URL, without adding a backend.

**Architecture:** Keep the existing localStorage save. Encode the saved record into a `#record=` URL fragment; prefer a valid fragment record on page load, with localStorage as fallback. Add a Copy share link button that copies the current record URL, with the URL left in the address bar if clipboard access is unavailable.

**Tech Stack:** Existing standalone HTML, CSS, and vanilla JavaScript; browser URL and Clipboard APIs.

---

### Task 1: Add portable record links

**Files:**
- Modify: `index.html`

- [x] Parse the `record` fragment on startup, applying only known string fields up to the existing 20,000-character field limit. If the fragment is missing or invalid, load the saved localStorage record as before.
- [x] Create a share URL from a record with this helper:

  ```js
  function shareURL(record) {
    const url = new URL(window.location.href);
    url.hash = "record=" + encodeURIComponent(JSON.stringify(record));
    return url.href;
  }
  ```
- [x] On Save, preserve the localStorage write, then update the URL fragment with the saved draft before exiting edit mode. If the URL update fails, keep the successful local save and report that sharing failed.
- [x] Add a non-editing Copy share link button. Put the generated URL in the address bar, attempt `navigator.clipboard.writeText`, and report that the user can copy the address bar if clipboard access is unavailable.
- [x] Update startup/save status and the footer to explain that links carry the full record, anyone with a link can read it, updates require sharing a new link, and cross-device links require a hosted app URL rather than `file://`.
- [x] Inspect the edited source against the approved spec. No tests were added or run, as none were requested.
