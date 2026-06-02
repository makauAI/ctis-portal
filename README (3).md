# ICT / IS Manager Assessment Portal

A self-hosted, zero-cost competency assessment portal for interviewing senior ICT and information security candidates. Runs entirely in the browser. No backend, no server, no database, no subscription.

## What it does

- Presents each candidate with a **random selection** of questions per focus area (default: 10 per area, drawn from a larger bank).
- **Guarantees at least N diagram questions** per focus area (default: 2) — these are randomly drawn from a separate diagram-flagged pool, then merged with the rest.
- Includes a built-in **drawing canvas** with pen, line, arrow, rectangle, ellipse, text, and eraser tools — adequate for network diagrams, architecture sketches, IAM flows, RACI matrices, etc.
- Auto-saves answers as the candidate types or draws.
- Includes a **timer** with low-time warning and automatic submission on expiry.
- On submission, generates two downloadable files: a readable **HTML report** (which the candidate emails to you) and a **JSON data file** (loaded into the included viewer for the panel).

## Files

| File | Purpose |
|------|---------|
| `index.html` | The candidate-facing assessment app. Single file, ~1,000 lines, no dependencies beyond Google Fonts. |
| `questions.json` | The question bank. **This is the only file you need to edit to customise content.** |
| `viewer.html` | The hiring-panel viewer. Drag a candidate's JSON submission onto it to review. |
| `README.md` | This file. |

## Hosting on GitHub Pages (recommended, free, no domain needed)

This is the simplest path. You get a public URL like `https://yourusername.github.io/ictis-portal/` that any candidate can open in any modern browser.

### One-time setup

1. **Create a GitHub account** at https://github.com if you don't already have one. Free.
2. **Create a new repository.** Top-right + icon → New repository. Name it something like `ictis-portal`. Make it **Public**. (Private repos can't use the free GitHub Pages tier.) Don't add a README during creation; you already have one.
3. **Upload the four files** in this folder to the new repository. The easiest way: on the empty repo page, click "uploading an existing file", drag the four files in, then click "Commit changes" at the bottom.
4. **Enable Pages.** Go to the repo's **Settings → Pages** (left sidebar). Under "Build and deployment":
   - Source: **Deploy from a branch**
   - Branch: **main** / Folder: **/ (root)**
   - Click **Save**.
5. **Wait 1–2 minutes.** Refresh the Pages settings page. It will display your live URL, in the form:
   `https://<yourusername>.github.io/ictis-portal/`

That's your candidate-facing URL. The viewer is at the same URL with `/viewer.html` appended.

### Sending the link to candidates

Send the candidate the assessment URL (e.g. `https://yourusername.github.io/ictis-portal/`) along with:
- The email address they should send their completed submission to.
- A short note that they will download two files at the end and need to attach **both** to that email.

### Reviewing submissions

When a candidate emails you their `.html` and `.json` files:

- **Quickest review:** double-click the `.html` file to open it in any browser. Self-contained, prints cleanly to PDF.
- **For the panel:** open `https://yourusername.github.io/ictis-portal/viewer.html` and drop the candidate's `.json` file onto it. Same content, with section navigation tabs and a Print/Save-as-PDF button. The file never leaves your browser — viewing is fully local.

## Editing the question bank

Open `questions.json` in any text editor (Notepad, VS Code, anything). The structure:

```json
{
  "config": {
    "title": "ICT / Information Security Manager Assessment",
    "subtitle": "Competency Evaluation Portal",
    "totalTimeMinutes": 120,
    "questionsPerSection": 10,
    "minDiagramQuestions": 2,
    "warnAtMinutesRemaining": 15
  },
  "sections": [
    {
      "id": "grc",
      "name": "Governance, Risk & Compliance",
      "description": "Policy, frameworks, regulatory alignment, risk management",
      "questions": [
        { "id": "grc-001", "text": "...", "requiresDiagram": false },
        { "id": "grc-002", "text": "...", "requiresDiagram": true }
      ]
    }
  ]
}
```

Rules:
- Every question needs a unique `id`, the `text`, and `requiresDiagram` (true/false).
- Make sure each section has **at least `minDiagramQuestions` diagram-flagged questions**, otherwise the app falls back to fewer.
- For meaningful randomness, aim for at least **2× `questionsPerSection`** total per section (so 20+ if you keep the default 10 per).
- After editing, commit the file back to your GitHub repo (drag-drop replace). Pages auto-redeploys in ~1 minute.

The included sample bank has 12 questions per section across 6 focus areas with 4–5 diagram-flagged per section. That's a starting point — extend it with the real questions you want to use, ideally to 25–40 per section so candidates rarely see the same set.

## Alternative hosting options

If for any reason GitHub Pages isn't suitable:

- **Cloudflare Pages** (free, similar workflow): https://pages.cloudflare.com/
- **Netlify** (free, drag-drop deploy): https://app.netlify.com/drop — literally drag this folder onto the page.
- **Local-only (no hosting at all):** zip this folder and email it to the candidate. They unzip, double-click `index.html`, complete the assessment locally, email the two downloaded files back. Works fully offline (after the first page load fetches the Google Fonts, which can also be inlined if strict offline is required).
- **Internal company web server:** if you have an internal IIS or Apache server, drop this folder into a web-accessible directory. No backend processing required.

## Customisation

All visual customisation is in `index.html` (CSS at the top inside the `<style>` block). To rebrand:
- Change `--ink` (primary dark colour) and `--amber` (accent colour) in the `:root` CSS variables.
- Update the `<title>` and the `brand` div in the header.
- Replace `config.title` and `config.subtitle` in `questions.json`.

To change the time allocation, number of questions per section, or diagram-minimum, edit `questions.json` `config` — no code change needed.

To add or remove focus areas, add/remove entries in `sections` in `questions.json`. The app picks them up automatically.

## What it does and doesn't do

It does:
- Randomise question selection per section with a guaranteed diagram-question minimum.
- Capture written answers and freehand / shape-based diagrams.
- Run a timer with auto-submit on expiry.
- Generate clean, panel-ready output as both HTML (visual) and JSON (data).
- Work in any modern browser (Chrome, Edge, Firefox, Safari) on desktop or tablet.

It doesn't:
- **Authenticate candidates.** Anyone with the URL can take the assessment. For interview use, that's normally fine — you control who gets the link. If you need authentication, this would need a backend (Cloudflare Workers + KV is a free-tier option) or move to Power Apps.
- **Prevent cheating.** A determined candidate can open another tab, ask a friend, search the web. No client-side tool can prevent this; the only real defences are live invigilation (the candidate runs the assessment on a screen-share with you) or in-person assessment.
- **Persist progress server-side.** If a candidate closes the tab mid-assessment, their progress is lost. You can warn them in your invitation email.
- **Score automatically.** Scoring is for the panel to do based on the displayed answers.

## Security & data handling

- All data stays in the candidate's browser until they submit, at which point it becomes downloadable files only.
- The candidate must email those files to you — there is no automatic transmission.
- The viewer also runs entirely client-side; uploaded files are never sent anywhere.
- Hosting on GitHub Pages means the static HTML/JS is publicly readable (it's how the candidate's browser fetches it). No candidate data passes through GitHub.

For full data sovereignty, host the same files on an internal server inside your network — the application is identical.

## Browser support

Tested on current Chrome, Edge, Firefox, and Safari. Drawing on touchscreen devices works (mouse, touch, and stylus). For best diagram-drawing experience, recommend candidates use a desktop browser with a mouse or a tablet with a stylus.

## Troubleshooting

- **"Unable to load question bank":** the `questions.json` file isn't in the same folder as `index.html`, or the JSON is malformed. Validate the JSON at https://jsonlint.com/.
- **Drawing strokes are intermittent:** known limitation on some Windows touchpads. Use a mouse, a stylus, or a tablet.
- **Page loads with no styling:** the Google Fonts CDN is blocked. Either allow `fonts.googleapis.com` and `fonts.gstatic.com`, or remove the `<link>` tag in the head and the page will fall back to system fonts.
- **Candidate didn't send the HTML file, only the JSON:** open the viewer (`viewer.html`), drop the JSON onto it, print to PDF. You have everything you need from the JSON alone.

## Licence

Use, modify, and redistribute freely. No attribution required.
