# Brightside — Week 4 Performance & Accessibility

A lightweight, responsive, semantic landing page prepared for the Week 4 task.

## Project files
- `index.html` — semantic and accessible page structure
- `styles.css` — responsive, consolidated stylesheet
- `REPORT.docx` — technical report in Word format

## Run locally
Extract the ZIP and open `index.html` in a modern browser. No build process, JavaScript dependency, or external image is required.

## Performance improvements
- Removed unnecessary JavaScript because the page does not require interactive scripting for this task.
- Removed external font imports and uses system font stacks to avoid additional font network requests.
- Uses CSS-generated decorative artwork instead of large image downloads.
- Uses a single stylesheet with grouped, reusable custom properties and responsive rules.
- Uses efficient class-based selectors and avoids redundant style declarations.
- Keeps the page lightweight and dependency-free.

## Accessibility improvements
- Declares the document language and viewport.
- Uses semantic header, nav, main, section, article, ordered list, and footer elements.
- Includes a skip link to the main content.
- Uses a logical heading hierarchy and descriptive navigation label.
- Provides visible keyboard focus indicators using `:focus-visible`.
- Provides an accessible name for the decorative dashboard illustration.
- Marks decorative symbols as hidden from assistive technology.
- Uses strong text/background contrast and a reduced-motion media query.
- Uses descriptive link text and meaningful page landmarks.

## Recommended verification
Run Google Lighthouse in Chrome DevTools (Performance and Accessibility), WAVE, and axe DevTools. Test keyboard-only navigation and browser zoom. Record actual tool scores from your own test run; no Lighthouse/WAVE/axe score is claimed in this sample project.
