# Project memory

## Product intent & audience

- Portfolio website showcasing the user's work/projects, including a featured project card "VASQUEZ: Born Into A Legacy – Book One".
- Primary audience: visitors viewing project media (book trailers/videos) and recruiters/employers downloading the user's resume.

## Brand personality & voice

- Clean, consistent presentation; action labels are direct ("Watch on Facebook", "Watch on YouTube", "Download Resume").

## Visual design & UX direction

- External video links render as side-by-side buttons on the VASQUEZ card; both open in new tabs (`target="_blank"`).
- Resume is offered as a downloadable PDF button; the PDF asset must be included in the published/build output (not just linked).
- Preserve existing layout, colors, and responsive styling when adding controls.

## Decisions, constraints & rationale

- VASQUEZ card links: Facebook https://www.facebook.com/share/v/1ESU6b9Kj7/ and YouTube https://youtu.be/MQ87E-zVlNM?si=Sq9N2mUR7EnQa2_Z (new tabs).
- Resume download uses the user's newly attached updated PDF, replacing any prior resume link.
- Inferred constraint: build pipeline does not automatically copy attached PDFs into published assets — they must be placed in the site's asset/output folder and the site rebuilt.

## Open questions & assumptions

- Assumed only one resume file needs to be current; older resume versions may still exist in the repo.
- Not confirmed whether other project cards should also get multi-platform video buttons as a pattern.