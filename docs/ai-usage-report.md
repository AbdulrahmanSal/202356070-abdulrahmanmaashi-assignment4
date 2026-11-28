# AI Usage Report

## Usage Log

One row per AI conversation (`C`) or AI-generated artifact (`A`). All AI use in this assignment was with Claude (Anthropic) in a single conversation, so C01 is the conversation and the A rows are what it produced.

| ID | Tool (model) | Date | Purpose | Files affected | What you changed and how you verified it |
|----|--------------|------|---------|----------------|------------------------------------------|
| C01 | Claude (Sonnet 5.5) | 2026-11-28 | Plan and build the Assignment 4 additions (command palette, polish), test them, write the documentation, and produce the presentation slides and speaker script | All files below | Full conversation is in the AI Evidence ZIP under `conversations/`. Changes made by me to the AI output: none so far |
| A01 | Claude (Sonnet 5.5) | 2026-11-28 | Page markup for the command palette, Quick jump button, confirmation message, and theme colour | `index.html` | No edits of mine. Verified with the automated browser test (99 checks, `artifacts/site_test4.py`) |
| A02 | Claude (Sonnet 5.5) | 2026-11-28 | Styles for the palette, shortcut hint, confirmation message, and hidden-text helper | `css/styles.css` | No edits of mine. Verified with the automated test and screenshots at desktop and 375 px width |
| A03 | Claude (Sonnet 5.5) | 2026-11-28 | `setUpCommandPalette()`: command list, matching, keyboard handling, clipboard copy | `js/script.js` | No edits of mine. Verified with the automated test (opening, closing, filtering, running commands, copy success and failure, no `<dialog>` support) |
| A04 | Claude (Sonnet 5.5) | 2026-11-28 | Write the README | `README.md` | No edits of mine |
| A05 | Claude (Sonnet 5.5) | 2026-11-28 | Update the technical documentation (palette, deployment, user guide, testing limits) | `docs/technical-documentation.md` | No edits of mine |
| A06 | Claude (Sonnet 5.5) | 2026-11-28 | Draft this report | `docs/ai-usage-report.md` | No edits of mine |
| A07 | Claude (Sonnet 5.5) | 2026-11-28 | Presentation slides: content, layout, and PDF export from an HTML file, using real screenshots of the site | `presentation/slides.pdf` | No edits of mine. Page images checked for layout |
| A08 | Claude (Sonnet 5.5) | 2026-11-28 | Speaker script for the 5–7 minute presentation (not in this repository; included in the AI Evidence ZIP) | None in the repository | No edits of mine |
| A09 | Claude (Sonnet 5.5) | 2026-11-28 | Headless-browser test script and screenshot script (not in this repository; included in the AI Evidence ZIP) | None in the repository | Run against the site; 99 of 99 checks passed |

**Presentation video, voice-over and editing:** no AI tool was used for the voice-over, the screen recording, or the video editing of `presentation/demo-video.mp4`.

## Declaration

> I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.

**Name:** Abdulrahman Saleh Maashi
**ID:** 202356070
**Date:** 2026-11-28

## 1. Tools Used & Use Cases

Claude (Anthropic) was the only AI tool used. I gave it the Assignment 4 brief and my existing portfolio site. It chose and wrote:

- **Innovation:** a quick-jump command palette (Ctrl+K) that drives the existing controls
- **Testing:** a headless-browser test with a mocked GitHub API, extended with palette checks
- **Documentation:** the README, the technical documentation with a user guide, and this report
- **Presentation:** the slides (exported to PDF) and a speaker script that follows the required structure

The rest of the site (the GitHub list, filter and sort, form checks, visitor name, timer, image optimization) comes from the earlier assignment and was written with the same tool under the earlier assignment's declaration.

## 2. Benefits & Challenges

**Benefits**
- The palette was written, tested, and documented in one pass, with the same style as the existing code.
- The test caught a wrong assumption about how matching words behave: typing `sort z` matches both sort commands, because "A–Z" also contains a Z. The test was changed to use an unambiguous word.
- Screenshots for the slides came from the real site, so the slides show real behaviour.

**Challenges**
- The live GitHub API was not called during testing, so no real repository data appears in the slides; the failure screenshot is labelled as a simulated failure.
- Only Chromium was available for testing, so Firefox and Safari behaviour is not verified, and this is stated in the slides and the documentation.
- Lighthouse was not run, so no performance score is claimed.
- A demo video cannot be produced honestly by AI: it must show the live site and my own narration, so it is recorded separately.
- The AI chose the feature and the slide content; the personal motivation on slide 2 is derived from the site's own tagline.

## 3. Learning Outcomes

The concepts in the new code and materials:

- **Reuse over duplication:** a command palette can drive existing buttons and menus instead of copying their logic, which keeps saved state and animations consistent.
- **Native `<dialog>`:** `showModal()` provides focus trapping, Escape handling, a backdrop, and focus return without extra code.
- **ARIA for a search list:** `role="combobox"`, `role="listbox"`, and `aria-activedescendant` let a screen reader follow the highlighted option while keyboard focus stays in the input.
- **Handling refused permissions:** the clipboard API can fail, so the page shows the address instead of failing silently.
- **Presenting honestly:** a deep-dive slide has to separate what is resolved, what is unresolved, and what is planned, and that includes limits such as Chromium-only testing.

## 4. Responsible Use & Modifications

- All AI-generated files and the presentation materials are listed in the Usage Log above, and the full conversation, the speaker script, and the test scripts are in the AI Evidence ZIP submitted on Blackboard (not committed to this repository).
- The commits that contain AI-assisted code carry an `Assisted-by: Claude (Sonnet 5.5)` line.
- The behaviour was checked by an automated test instead of being accepted untested, and the slide pages were checked as images.
- Claims that could not be verified (a Lighthouse score, other browsers, a live API call during testing) are stated as not done rather than assumed.
- The parts of the code I must be able to explain: how the palette matches and runs commands, why it clicks existing controls instead of duplicating logic, why `<dialog>` is used, how the GitHub list falls back from network to saved copy to error, why API text goes through `textContent`, and why stored values are validated before use.
