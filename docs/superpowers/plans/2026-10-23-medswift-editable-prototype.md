# MedSwift Editable Prototype Implementation Plan

> **For agentic workers:** Implement inline in this thread. The workspace is not a Git repository, so do not attempt a commit.

**Goal:** Build a local editable patient-record prototype with the five MedSwift sections and browser-local persistence.

**Architecture:** One standalone `index.html` contains semantic markup, responsive styling, the sample record, tab rendering, and editing behavior. A namespaced `localStorage` key stores the saved record; the page needs no server or dependencies.

**Tech Stack:** HTML, CSS, and vanilla JavaScript.

---

### Task 1: Build the standalone record prototype

**Files:**
- Create: `index.html`

- [ ] Create a MedSwift header, patient summary, and keyboard-accessible tab navigation for Overview, Vitals, Medications, History, and Emergency.
- [ ] Add the demo fields from the reference prototype, organized by section and rendered as labeled values.
- [ ] Implement Edit, Save, and Cancel with a draft record so Cancel leaves the saved record unchanged.
- [ ] Load the saved record from `localStorage` on startup and save it only after Save is selected.
- [ ] Open the page in the collaborative preview and review desktop/mobile layout and the core edit/save/reload flow.
