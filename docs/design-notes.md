# Stock Track — Design Notes

## Student Information

- **Name:** Paul James Cabrido
- **Major:** BSIT (Bachelor of Science in Information Technology)
- **Section:** IDA-3
- **Project:** Stock Track
- **Document:** Design Notes

## 1. Website Overview

Stock Track is a multi-page stock-market tracking and financial information website. The supplied pages include a home/landing page, stock listings, market news, account and account-connection screens, login and sign-up forms, a More page with FAQ/support/contact content, a legal-information page, and a video page.

The interface presents market-style information such as stock symbols, prices, percentage movements, market summaries, and currency pairs. Navigation gives visitors access to the main sections and account-related actions.

## 2. Target Audience

The following audience is an informed design estimate based on the website's content and features; it is not the result of user interviews or analytics.

- **Primary audience:** People interested in following stock-market movements and financial news, including beginner and casual investors, students learning about markets, and more experienced market watchers.
- **Likely age range:** Older teenagers and adults who can understand basic financial information. The supplied website does not specify an age restriction.
- **User goals:** Check stock movements, browse gainers and losers, read market news, review currency information, create or access an account, and find help or contact information.
- **Likely devices:** Desktop and laptop computers as well as smartphones and tablets. The CSS includes responsive breakpoints and a mobile navigation treatment.
- **Likely context of use:** Short visits to check market information, or longer visits to compare listed information and read news.
- **Accessibility considerations:** Users may have low vision, color-vision differences, motor limitations, or rely on keyboard navigation and assistive technology. Clear text, visible focus, understandable labels, and information that does not rely on color alone are important.

### How the audience affects the design

Financial information can be dense and time-sensitive. The dark interface, grouped panels, ticker, clear page navigation, and distinct positive/negative market colors help organize information and support quick scanning. Responsive layouts help keep navigation and content usable on smaller screens.

## 3. Overall Theme and Visual Direction

- **Theme name:** Dark Financial Dashboard / Modern Market Terminal
- **Mood words:** modern, focused, data-driven
- **Overall appearance:** A dark, high-contrast interface with layered panels, subtle grid and gradient effects, compact market summaries, and restrained accent colors.
- **Why it fits:** A dashboard-like visual language is familiar for financial information and helps market figures stand out from the background. The restrained dark palette also gives the interface a focused, technology-oriented appearance.

### Typography

- **Body font:** Inter, with system sans-serif fallbacks.
- **Display font:** Poiret One, with Century Gothic, Avenir Next, and system sans-serif fallbacks.
- **Design purpose:** Inter is used for readable interface and body text. Poiret One provides a more distinctive display treatment for prominent headings and branding.

## 4. Color Palette and Contrast

The shared CSS tokens found in the supplied pages define the following palette:

| Token / role | Color | Use |
|---|---|---|
| `--bg` | `#06080c` | Main near-black page background |
| `--sheet` | `rgba(6, 8, 12, .95)` | Dark sheet / overlay surface |
| `--panel` | `rgba(16, 21, 31, .86)` | Translucent content panels |
| `--panel-2` | `#161d29` | Secondary panel surface |
| `--line` | `rgba(255, 255, 255, .09)` | Subtle separators and borders |
| `--line-2` | `rgba(255, 255, 255, .18)` | Stronger separators |
| `--text` | `#eef2f7` | Main text |
| `--muted` | `#9aa6b8` | Secondary text |
| `--green` | `#3cb371` | Green market indicator |
| `--red` | `#e5533d` | Red market indicator |
| `--gain` | `#3ddc97` | Positive movement / gains |
| `--lose` | `#ff7561` | Negative movement / losses |
| `--blue` | `#2962ff` | Primary blue accent and selection |
| `--blue-2` | `#7ea4ff` | Lighter blue accent and keyboard focus |

### Contrast observations

Approximate WCAG contrast ratios calculated from the solid token colors:

| Foreground | Background | Approx. ratio | Observation |
|---|---|---:|---|
| `#eef2f7` main text | `#06080c` page background | 17.8:1 | Exceeds WCAG AA and AAA for normal text |
| `#9aa6b8` muted text | `#06080c` page background | 8.1:1 | Exceeds WCAG AA and AAA for normal text |
| `#9aa6b8` muted text | `#10151f` panel base | 7.4:1 | Exceeds WCAG AA and AAA for normal text |
| `#3ddc97` gain accent | `#06080c` page background | 11.3:1 | Strong contrast as a text color on this background |
| `#ff7561` loss accent | `#06080c` page background | 7.6:1 | Strong contrast as a text color on this background |
| `#7ea4ff` focus blue | `#06080c` page background | 8.3:1 | Clearly distinguishable on the page background |

Ratios above are calculations for the listed solid color pairs. The panels in the site use transparency, and the backdrop includes gradients, so the actual contrast can vary depending on what appears behind text. The final rendered pages should be checked in their real states, including hover, focus, ticker, and overlay states.

### Color-use guidance

- Keep main text on the dark background or a sufficiently opaque dark panel.
- Use green and red as supporting market cues, not as the only way to communicate gains and losses. Keep the plus/minus sign and percentage or another text label visible.
- Preserve the visible blue focus outline (`#7ea4ff`) and do not remove it.
- Check small text, placeholder text, thin borders, and text over gradient areas separately. Thin decorative borders are not a substitute for a visible focus indicator.

## 5. Accessibility Review — The Four POUR Principles

POUR stands for **Perceivable, Operable, Understandable, and Robust**. The notes below describe what is visible in the supplied HTML/CSS and identify improvements that should be verified. This is a design review, not a formal accessibility certification.

### 5.1 Perceivable

**Meaning:** Users must be able to perceive the information and interface, regardless of how they access the content.

**What the supplied design does well:**
- Uses a very dark page background with light main text and a lighter muted-text color.
- Uses green and red to distinguish positive and negative market movements.
- Uses headings, panels, labels, and page sections to create visual grouping.
- Defines a visible keyboard focus style with a 2px light-blue outline and offset.
- Includes responsive breakpoints for smaller screens.

**What should be checked or improved:**
- Do not communicate market direction by color alone. Include words, signs, or symbols such as “Gain,” “Loss,” “+,” and “−” with the figures.
- Verify that every meaningful image, chart, or video has an appropriate text alternative, caption, or transcript where needed. Decorative images should be ignored by assistive technology.
- Check contrast over translucent panels and animated gradients, not only against the base background.
- Ensure text can be enlarged and content can reflow without clipping or horizontal scrolling.
- The CSS uses animated background effects. The supplied pages do not show a `prefers-reduced-motion` rule, so add a reduced-motion option and avoid unnecessary movement for users who request it.

### 5.2 Operable

**Meaning:** Users must be able to operate the interface using different input methods, including a keyboard.

**What the supplied design does well:**
- Uses native links for navigation between pages.
- Includes a labeled primary navigation landmark (`aria-label="Primary"`).
- Defines a visible `:focus-visible` outline.
- Includes responsive navigation styling for smaller screens.

**What should be checked or improved:**
- Test every link, menu item, form control, and action using only Tab, Shift+Tab, Enter, and Space where appropriate.
- Make sure keyboard focus follows a logical order and is never hidden behind fixed headers, tickers, or mobile navigation.
- Give interactive controls clear accessible names and sufficiently large touch targets.
- Ensure any menu that expands or collapses communicates its state to assistive technology and can be operated by keyboard.
- Provide a way to pause, stop, or hide moving content when it is not essential. The ticker and animated background should not make the page difficult to use.
- Confirm that form errors are easy to find and that users can correct them without losing entered information.

### 5.3 Understandable

**Meaning:** Users must be able to understand the information and how to use the interface.

**What the supplied design does well:**
- Uses familiar navigation labels such as Home, Stocks, News, More, and Account.
- Separates account tasks into login, sign-up, and connect-account pages.
- Provides a More page containing FAQ, support, getting-started, and contact sections.
- Uses labels for the visible login and sign-up fields.

**What should be checked or improved:**
- Explain financial abbreviations, market terms, and currency-pair notation for beginners.
- Use consistent labels for the same action throughout the site.
- Give form fields clear instructions, identify required fields, and explain validation errors in plain language.
- Make it clear whether market values are sample/demo values or live data, and show a timestamp or source where appropriate.
- Keep page titles and headings descriptive so users know where they are.

### 5.4 Robust

**Meaning:** Content should work reliably with different browsers, devices, and assistive technologies.

**What the supplied design does well:**
- Uses the HTML5 document structure and a language declaration (`lang="en"`).
- Includes a viewport meta tag for mobile rendering.
- Uses semantic page landmarks such as header, navigation, main, and footer on the main site pages.
- Uses native HTML links, labels, inputs, and buttons on pages that contain forms.
- Uses CSS rather than relying on a script-heavy interface for the shared visual system.

**What should be checked or improved:**
- Validate every HTML page and fix duplicate IDs, invalid nesting, missing attributes, and other markup errors.
- Check that each form label is programmatically associated with its input and that input types and autocomplete attributes are appropriate.
- Ensure dynamic feedback such as “Message sent” or “Order placed” is announced to screen readers when it appears.
- Use appropriate accessible names and states for controls, and avoid relying on visual styling alone to communicate meaning.
- Test with current browsers, keyboard-only navigation, and screen readers such as NVDA or VoiceOver.
- Confirm that every linked page exists and that navigation does not lead to broken or missing destinations.

## 6. Interface and Navigation Summary

The supplied project includes these pages and purposes:

| Page | Main purpose |
|---|---|
| `index(1).html` | Landing page with top market movers and calls to action |
| `home.html` | Website introduction and overview |
| `stocks.html` | Stock list and gainers/losers information |
| `news.html` | Market news and external market coverage |
| `more.html` | FAQ, support, getting-started guidance, and contact form |
| `login.html` | Existing-user login |
| `signup.html` | New-user registration |
| `connect.html` | Account connection options |
| `account.html` | Account-related content and actions |
| `video.html` | Video/media page |
| `legal.html` | Company information, terms, privacy, and accessibility information |

The pages share a consistent header/navigation system, market ticker, footer links, typography, and color tokens.

## 7. Design Strengths

1. Consistent dark visual identity across the supplied pages.
2. Strong contrast between the main text and the dark base background.
3. Clear separation of content into panels and page sections.
4. Familiar navigation labels and dedicated account pages.
5. Responsive CSS breakpoints and a mobile navigation treatment.
6. Visible keyboard focus styling.

## 8. Recommended Improvements

1. Add and test a `prefers-reduced-motion` stylesheet rule for animated backgrounds and moving ticker content.
2. Verify contrast on translucent panels and gradient backgrounds in the rendered website.
3. Pair all gain/loss colors with text, signs, or labels.
4. Audit all interactive elements for keyboard access, focus order, focus visibility, and touch-target size.
5. Check alternative text, captions, and transcripts for media.
6. Improve form instructions, validation feedback, and screen-reader announcements.
7. Clarify whether displayed market figures are live or sample data.
8. Run HTML validation and test the pages with a keyboard and screen reader.

## 9. Summary

Stock Track uses a modern dark financial-dashboard theme intended to make market information easy to scan. Its near-black background, light text, blue focus accent, and green/red market indicators create a recognizable visual system. The strongest accessibility foundation visible in the supplied code is its high-contrast main text, semantic page structure, responsive styling, and focus outline. The most important next steps are to test the rendered contrast on translucent surfaces, provide reduced-motion support, verify keyboard operation, and make sure market information and form feedback are understandable to all users.

---

*Prepared from the supplied Stock Track HTML files and their shared embedded CSS. Audience descriptions are design estimates; accessibility observations are based on source inspection and should be confirmed through testing.*
