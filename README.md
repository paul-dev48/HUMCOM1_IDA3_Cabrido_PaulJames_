# Stock Track — Project Handoff

## 1. Student Information

- **Name:** Paul James Cabrido
- **Major:** BSIT (Bachelor of Science in Information Technology)
- **Course & Section:** BSIT — IDA-3
- **Project Title:** Stock Track
- **Root Folder Name:** HUMCOM1_IDA3_Cabrido_PaulJames_
- **Date of Week 1 Check:** Not provided
- **No-Switch Policy:** [ ] To be confirmed by the student.

## 2. UX Project Proposal

### 2.1 User Problem

People who want to follow stock-market activity need a convenient way to scan stock movements and find related market information. Stock Track brings stock listings, market news, currency information, and account-related pages together in one website so visitors can browse these sections from a consistent interface.

### 2.2 Target Audience

- **Primary audience:** People interested in stock-market information, including beginners, students learning about financial markets, casual investors, and regular market watchers.
- **Age range:** Older teenagers and adults; the supplied pages do not state a specific age restriction.
- **Who they are:** Visitors who want to check stock movements, browse gainers and losers, read financial news, or access account features.
- **Devices they use:** Desktop and laptop computers, smartphones, and tablets.
- **Internet access:** Not specified by the project files. The site should be tested on both stable and slower connections.
- **Accessibility needs:** Readable text, adequate contrast, keyboard-accessible navigation and forms, clear labels, reduced motion options, and alternatives for meaningful media.
- **How this affects the design:** A dashboard-style layout, grouped information panels, responsive navigation, visible focus indicators, and clear text labels help users locate information and operate the site.

### 2.3 Chosen Aesthetic Theme

- **Theme name:** Dark Financial Dashboard / Modern Market Terminal
- **3 mood words:** modern, focused, data-driven
- **Why this theme fits my users:** The dark dashboard style makes financial figures and market indicators stand out from the background. Panels and consistent navigation organize market information into sections that are easier to scan.

### 2.4 Interface Goals

1. Users can navigate between Home, Stocks, News, More, and Account pages using the shared navigation.
2. Users can browse stock information and distinguish positive and negative market movements using both color and text indicators.
3. Users can find account access, registration, support, FAQ, and contact information without searching through unrelated pages.
4. Users can use the main navigation and forms on desktop and mobile devices.

## 3. Design Tokens Summary

The supplied HTML pages contain the shared CSS tokens inside their own `<style>` blocks. The palette below reflects those values.

| Token Name | Value | Where I Use It |
|---|---|---|
| `--bg` | `#06080c` | Main page background |
| `--sheet` | `rgba(6, 8, 12, .95)` | Dark sheet / overlay surface |
| `--panel` | `rgba(16, 21, 31, .86)` | Main content panels |
| `--panel-2` | `#161d29` | Secondary panel background |
| `--line` | `rgba(255, 255, 255, .09)` | Subtle borders and separators |
| `--line-2` | `rgba(255, 255, 255, .18)` | Stronger borders and separators |
| `--text` | `#eef2f7` | Main text |
| `--muted` | `#9aa6b8` | Secondary text |
| `--green` | `#3cb371` | Green market indicator |
| `--red` | `#e5533d` | Red market indicator |
| `--gain` | `#3ddc97` | Positive movement |
| `--lose` | `#ff7561` | Negative movement |
| `--blue` | `#2962ff` | Accent and selection color |
| `--blue-2` | `#7ea4ff` | Focus outline and lighter blue accent |
| `--display` | `"Poiret One", "Century Gothic", "Avenir Next", system-ui, sans-serif` | Display headings |
| `--body` | `"Inter", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` | Body and interface text |

### Color Contrast Note

The main text color `#eef2f7` against the page background `#06080c` has an approximate contrast ratio of 17.8:1. The muted text `#9aa6b8` against the same background is approximately 8.1:1. Both exceed WCAG AA requirements for normal text. Actual contrast may differ over transparent panels and gradients, so the rendered pages still need to be checked.

## 4. Folder and Page Structure

The supplied project currently contains multiple standalone HTML pages. Each page includes its own embedded CSS style block; a separate `css/style.css` file was not included in the supplied files.

```text
HUMCOM1_IDA3_Cabrido_PaulJames_/
├── index(1).html
├── home.html
├── stocks.html
├── news.html
├── more.html
├── login.html
├── signup.html
├── connect.html
├── account.html
├── video.html
├── legal.html
├── README.md
└── design-notes.md
```

**Page purposes:**
- `index(1).html` — Landing page
- `home.html` — Website overview
- `stocks.html` — Stock information
- `news.html` — Market news
- `more.html` — FAQ, support, and contact
- `login.html` — Login form
- `signup.html` — Registration form
- `connect.html` — Account connection
- `account.html` — Account content
- `video.html` — Video/media page
- `legal.html` — Legal and policy information

## 5. Progress Log

- [x] **Existing website files supplied:** Multiple HTML pages with a shared visual system are present.
- [ ] **Week 1:** Confirm the required folder naming, design tokens, and project proposal with the instructor.
- [ ] **Week 2:** Verify semantic HTML, navigation requirements, forms, and responsive layout against the assignment checklist.
- [ ] **Week 3:** Complete accessibility checks, test interactions, and document remaining fixes.

*The checkboxes above describe the current handoff status, not instructor approval or proof that a weekly requirement has been graded.*

## 6. Handoff Notes

### What is finished

- A multi-page Stock Track website structure is present.
- The supplied pages share a dark dashboard theme, typography, navigation, market ticker, and footer treatment.
- Main sections include Home, Stocks, News, More, Account, Login, Sign Up, Connect Account, Video, and Legal.
- Responsive CSS breakpoints are present.
- A visible `:focus-visible` outline is defined.

### What is not finished yet / needs verification

- Confirm that all page links point to the correct filenames. The supplied landing page is named `index(1).html`, while some navigation links may refer to `index.html`.
- Test every link, form, and account action in a browser.
- Confirm whether the market figures are demonstration values or connected to a live data source.
- Test the rendered color contrast on transparent panels and gradient backgrounds.
- Add and test reduced-motion behavior for animated effects and moving ticker content.
- Verify media alternatives, form labels, validation messages, and screen-reader announcements.
- Check keyboard-only operation and screen-reader behavior.
- Validate the HTML pages and check for broken destinations or markup errors.

### Known problems or risks

- The shared CSS is embedded separately in each HTML file rather than maintained in one external stylesheet, so a design change may need to be repeated across pages.
- The main page file is currently named `index(1).html`; check and standardize the landing-page filename and all links before submission.
- The source inspection did not find a `prefers-reduced-motion` rule in the supplied pages.
- Contrast calculations for solid token colors do not guarantee the same result over transparent panels and gradients.
- Functional behavior of forms and account actions must be tested; source appearance alone does not confirm that a backend or live account integration exists.

### Next steps

1. Open the website in a browser and test all page-to-page links.
2. Confirm the correct landing-page filename and update references consistently.
3. Test keyboard navigation, focus visibility, forms, and responsive layouts.
4. Add reduced-motion support and check contrast over the actual rendered backgrounds.
5. Confirm the data source and label any sample market figures clearly.
6. Complete the assignment checklist and update this handoff after testing.

## 7. Sources and Credits

- **Primary source:** The Stock Track HTML pages supplied for this project (`index(1).html`, `home.html`, `stocks.html`, `news.html`, `more.html`, `login.html`, `signup.html`, `connect.html`, `account.html`, `video.html`, and `legal.html`).
- **Design reference:** The shared CSS variables and page styles embedded in the supplied HTML files.
- **Accessibility framework:** WCAG POUR principles — Perceivable, Operable, Understandable, and Robust. The accessibility notes in `design-notes.md` are a source-code design review and are not a formal conformance audit.

---

**Prepared by:** Paul James Cabrido  
**Major and Section:** BSIT — IDA-3
