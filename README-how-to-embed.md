# Confluence HTML Widgets — Embedding Guide

These files are self-contained HTML widgets that embed directly into Confluence
pages using the HTML macro. Each file has zero external dependencies — everything
is inline CSS and vanilla JS.

---

## Files

| File | Widget | Page to embed on |
|---|---|---|
| `01-svn-current-workflow.html` | Current SVN release flow (static) | Master Plan → Section 1 |
| `02-github-three-tracks.html` | Future state — 3 independent pipelines (static) | Master Plan → Section 2 |
| `03-developer-journey.html` | Developer ticket journey (interactive step-through) | Developer Workflow page |
| `04-hf-strategy-selector.html` | HF strategy selector — A/B/C with timeline (interactive) | Master Plan or separate HF page |
| `05-roles-responsibilities.html` | Roles & responsibilities visual (static) | Roles & Responsibilities page |

---

## Step 1 — Enable the HTML macro (admin required, one-time)

The HTML macro is disabled by default in Confluence for security reasons.
A Confluence admin needs to enable it once.

1. Go to **Confluence Admin → Security → HTML Macros**
2. Set to **"Render HTML macros for trusted users"** or **"Render HTML macros for all users"**
3. Save

If you can't enable it globally, ask your Confluence admin or use the
**Gliffy / Miro** embed approach described at the bottom of this guide.

---

## Step 2 — Open the Confluence page you want to embed on

Navigate to the target page and click **Edit**.

---

## Step 3 — Insert the HTML macro

In the Confluence editor:

1. Type `/` to open the macro picker
2. Search for **HTML**
3. Select the **HTML** macro (not "HTML Include")
4. A code editor will appear

---

## Step 4 — Paste the widget content

Open the `.html` file in a text editor, copy **all the content between the `<body>` tags**
(not the `<!DOCTYPE>`, `<html>`, or `<head>` — just the body content), and paste it
into the HTML macro editor.

Example: for `03-developer-journey.html`, copy from:
```
<h2>Developer ticket journey</h2>
```
...through to...
```
</script>
```

Click **Insert** and then **Publish** the page.

---

## Step 5 — Set the macro width (optional)

After inserting, click on the macro in the editor and set:
- Width: `100%` for full-width widgets
- Height: auto (the widgets size themselves)

---

## Recommended page placement

### Master Plan page

Replace the Mermaid code blocks in sections 1 and 2 with:
- Section 1 (Current SVN): embed `01-svn-current-workflow.html`
- Section 2 (Future state): embed `02-github-three-tracks.html`
- Add a new section after Section 3 for: `04-hf-strategy-selector.html`

### Developer Workflow page

Add the interactive journey widget near the top:
- Embed `03-developer-journey.html` after the intro paragraph

### Roles & Responsibilities page

Replace the responsibility table with:
- Embed `05-roles-responsibilities.html`

---

## Alternative: Gliffy or Miro embed (if HTML macro not available)

If your Confluence admin won't enable the HTML macro, the static diagrams
(01, 02, 05) can be exported as PNG screenshots and embedded as images.
The interactive ones (03, 04) would need to be hosted on an internal server
or tool like Gliffy/Miro.

To screenshot a widget:
1. Open the `.html` file in a browser
2. Press `Cmd+Shift+4` (Mac) or `Snipping Tool` (Windows) to capture
3. Upload as an image attachment in Confluence

---

## Security note

These widgets contain no external network calls, no cookies, no tracking,
no CDN dependencies. All CSS and JS is inline. They are safe to embed in
Confluence under the standard HTML macro security model.
