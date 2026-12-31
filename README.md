# LinkedIn posts: Daniyal (theniyal)

Post graphics and the posting schedule (Dec 6, 2026 to Jan 10, 2027) for linkedin.com/in/theniyal.
`posts.json` lists all 98 posts in order with time (Pakistan time, +05:00), caption, image, alt text and background color.

From Dec 12 there are three posts a day at 1:00 PM, 5:00 PM and 8:00 PM Pakistan time
(8 AM, 12 PM and 3 PM London; 3 AM, 7 AM and 10 AM US Eastern).
Dec 9 to 11 used 8:00 PM, 11:00 PM and 2:00 AM Pakistan time. Reach per post dropped,
and 2:00 AM was the weakest slot, so 1:00 PM (the best slot before Dec 9) came back.
Native polls keep the times they were scheduled for on LinkedIn, and the Buffer posts on those days are placed around them.
Christmas Day and New Year's Day have one post each.
Backgrounds rotate lime, black and white so no two posts in a row share a color. Entries marked "native" are LinkedIn polls scheduled directly on LinkedIn, not through Buffer.
Current graphics are in `images/v3/`.
Polls run at most once a week (Dec 17: last poll is n17 on Dec 24, 8:00 PM Pakistan time).

## Advanced posts (Dec 31)
- Jan 1 to 10 mixes advanced posts (type `adv`, graphics in `images/v4/li/`) with lighter tips, about one advanced post a day: adv01, adv12, adv02, adv03, adv04, adv05, adv06, adv08, adv09.
- The other 11 advanced posts are spread over Jan 11 to 31, about every other day, each replacing one lighter tip. The 11 tips they replaced are saved, unscheduled, in `light_backlog.json`.
- Kept as they were: reviews r07, r08, r04, day05, case studies day27 and day30, contact post c02. Dropped: the 98 posts recap (short30) and the old two tables tip (day17). The rest of Jan 10 to 31 (lj posts) are unchanged.

## Shareable tech and design posts (Dec 17)
- Five posts (`viral01` to `viral05`) on button states, AI dashboards, cancel flows, spacing scales and pricing tables, at 5:00 PM on Dec 21, 24, 27, 30 and 31.
- The five short posts they replaced, and the r04 review, moved to Jan 6 to 10. The recap post stays last, on Jan 10.


## Case studies and carousels (Dec 9)
- Case studies (`type: "case"`) run twice a week, Mondays and Thursdays.
- Carousels will be added as `type: "carousel"`, `format: "document"` with a PDF in `docs/`, at most twice a week, only after each design is approved.
- Every graphic is checked for text contrast (WCAG AA: 4.5:1, or 3:1 for large text) at render time.
