# LinkedIn posts: Daniyal (theniyal)

Post graphics and the posting schedule (Dec 6, 2026 to Jan 4, 2027) for linkedin.com/in/theniyal.
`posts.json` lists all 84 posts in order with time (Pakistan time, +05:00), caption, image, alt text and background color.

From Dec 9 there are three posts a day, timed for US audiences:
10:00 AM, 1:00 PM and 4:00 PM US Eastern (8:00 PM, 11:00 PM and 2:00 AM Pakistan time).
Christmas Day and New Year's Day have one post each.
Backgrounds rotate lime, black and white so no two posts in a row share a color. Entries marked "native" are LinkedIn polls scheduled directly on LinkedIn, not through Buffer.
Current graphics are in `images/v3/`.


## Carousels and case studies (Dec 9)
- `docs/carNN.pdf`: LinkedIn document carousels, four running series (dashboards, landing pages, onboarding, forms), one every other day. In posts.json they have `type: "carousel"`, `format: "document"`, `document` (PDF URL) and `docTitle`. Post them with the PDF attached as a document, not an image.
- Case studies (`type: "case"`) are back, twice a week (Mondays and Thursdays).
- Every graphic is checked for text contrast (WCAG AA: 4.5:1, or 3:1 for large text) at render time.
