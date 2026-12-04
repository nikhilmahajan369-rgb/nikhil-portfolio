# Project memory

## Product intent & audience

- Portfolio website showcasing the user's work/projects, including the featured project card "VASQUEZ: Born Into A Legacy – Book One" and a new "AI Lead Response Automation System" card.
- Primary audience: visitors viewing project media and live demos, and recruiters/employers viewing/downloading the resume.
- Projects span creative work (book/video) and technical/AI automation work — portfolio presents both.

## Brand personality & voice

- Clean, consistent presentation; action labels are direct and task-specific ("Watch on Facebook", "Watch on YouTube", "Download Resume", "Test Live Form").

## Visual design & UX direction

- Projects section uses a reusable full-width featured-card pattern; new cards must match existing card styling, badges, and responsiveness exactly.
- External video links render as side-by-side buttons on the VASQUEZ card; both open in new tabs (`target="_blank"`).
- External links (buttons, forms, docs) open in new tabs; for documents use `target="_blank" rel="noopener noreferrer"` without a `download` attribute — avoids browsers saving blank `.htm` files for cross-origin assets.
- Resume button lives in the hero area; it is the only resume link on the site (header/footer have none).
- Project cards include tech-stack badges and a description; preserve existing layout, colors, and responsive styling when adding controls.

## Decisions, constraints & rationale

- VASQUEZ card links: Facebook https://www.facebook.com/share/v/1ESU6b9Kj7/ and YouTube https://youtu.be/MQ87E-zVlNM?si=Sq9N2mUR7EnQa2_Z (new tabs).
- Resume is served via Google Drive preview: https://drive.google.com/file/d/1xxb8bwclNyAuPQ3aFJabi_m394rhkSFK/view?usp=drive_link — replaces a prior local PDF whose `download` attribute produced empty `.htm` files (build pipeline likely doesn't copy attached PDFs).
- New featured card "AI Lead Response Automation System" placed directly beneath the VASQUEZ card; category "AI Automation & Workflow", 5 tech badges (Google Forms, Google Sheets, Make.com, Gemini 2.5 Flash, Gmail), "Test Live Form" button → https://docs.google.com/forms/d/e/1FAIpQLSdfJsTZavrE_eos4Gm2GIWU-Xnwd4oC_c4kUX7RfMLrxyTyqA/viewform (new tab).
- User mandate: existing layout, theme, colors, projects, and sections must remain completely unchanged when adding content.

## Open questions & assumptions

- Assumed the Google Drive resume file's sharing permissions allow public view; not verified.
- Not confirmed whether other project cards should also get multi-platform video buttons as a pattern.
- Not verified that the Google Form linked from the automation card is publicly accessible.