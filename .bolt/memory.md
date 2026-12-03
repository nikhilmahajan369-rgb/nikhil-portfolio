# Project memory

## Product intent & audience

- Portfolio website showcasing the user's work/projects, including a featured project card "VASQUEZ: Born Into A Legacy – Book One".
- Primary audience: visitors viewing project media (book trailers/videos) and recruiters/employers viewing/downloading the user's resume.

## Brand personality & voice

- Clean, consistent presentation; action labels are direct ("Watch on Facebook", "Watch on YouTube", "Download Resume").

## Visual design & UX direction

- External video links render as side-by-side buttons on the VASQUEZ card; both open in new tabs (`target="_blank"`).
- Resume button lives in the hero area; it is the only resume link on the site (header/footer have none).
- External-document links should open cleanly in a new tab (`target="_blank" rel="noopener noreferrer"`) without a `download` attribute — avoids browsers saving blank `.htm` files for cross-origin assets.
- Preserve existing layout, colors, and responsive styling when adding controls.

## Decisions, constraints & rationale

- VASQUEZ card links: Facebook https://www.facebook.com/share/v/1ESU6b9Kj7/ and YouTube https://youtu.be/MQ87E-zVlNM?si=Sq9N2mUR7EnQa2_Z (new tabs).
- Resume is now served via Google Drive preview: https://drive.google.com/file/d/1xxb8bwclNyAuPQ3aFJabi_m394rhkSFK/view?usp=drive_link — replaces the previous locally attached PDF, whose `download` attribute produced an empty `.htm` file for users.
- Prior inferred constraint (build pipeline not copying attached PDFs into published assets) motivated moving resume hosting to Google Drive rather than a local asset.

## Open questions & assumptions

- Assumed the Google Drive file's sharing permissions allow public view; not verified.
- Older local resume PDF versions may still exist in the repo; only the Drive link is current.
- Not confirmed whether other project cards should also get multi-platform video buttons as a pattern.