# JETTY & CLOVER V15.1.8.3 — Deployment & Acceptance

Release candidate · 2026-12-15

## Files
1. `index.html` — replace the GitHub Pages root file.
2. `CHANGELOG.md` — upload to the same repository root; the in-site Changelog is synchronized.
3. `profile-initializer-V15.1.8.3.tar.gz` — upload to the existing Appwrite Function. Do not extract it and do not put it in GitHub Pages.
4. `README.md` — repository/release notes.

## Important: prepare the existing profiles table first
Appwrite → Databases → Jetty & Clover → `profiles` → Columns/Attributes. Add three **optional** attributes:
- `show_stats`: Boolean, default `true`
- `show_timeline`: Boolean, default `true`
- `featured_post_id`: String, size 36, optional

Do not make these fields required. Existing rows without values are treated as visible by default. Do not change row security or table permissions.

## Deploy the existing Function
- Functions → existing `profile-initializer` (ID `6b20a5c7002d0b898fc0`) → Deployments → Create deployment → Manual.
- Upload `profile-initializer-V15.1.8.3.tar.gz` (not extracted).
- Entry point: `src/main.js`; Build command: `npm install`; Runtime: Node.js 24.
- Preserve existing execute permissions and scopes. Wait for the deployment to become Active. Keep the previous Active deployment available for rollback.

## Upload website
Upload `index.html`, `CHANGELOG.md`, and `README.md` to the GitHub Pages repository root. Suggested commit message:
`release: V15.1.8.3 personal space and public story timeline`

Suggested description:
`Add member activity statistics, featured stories, chronological public timelines and privacy controls while keeping saved-story counts private. Reuse the existing Appwrite Function and Storage bucket.`

## Acceptance checklist
1. Confirm anonymous visitors can still browse public pages.
2. Account A: open Profile; confirm published-story, received story Clover and private saved-story counts render.
3. Toggle public statistics and timeline off, save, then open A's public member page in a signed-out/incognito session; both sections should be hidden.
4. Turn visibility back on; confirm the timeline contains only A's published stories in newest-first order.
5. Set one of A's published stories as Featured; confirm it appears on A's public member page. Unfeature it and confirm the section disappears.
6. Account B must not be able to set a story owned by A as B's featured story.
7. Confirm A's saved-story count and bookmark list are never visible to B or signed-out visitors.
8. Test mobile layout, language switching, all four seasonal themes, existing likes/comments/notifications, Collections and Changelog.
9. Check Function Executions for successful requests. Do not share screenshots containing JWTs, API keys or session tokens.

## Rollback
Restore the previous `index.html` and matching `CHANGELOG.md`, then reactivate the previous Function deployment if needed. Do not delete profile rows or private bookmarks. The three added profile attributes can remain in place; older code ignores them.

## Verification status
Local JavaScript syntax checks and static integrity checks are required before release. Cloud deployment and real two-account acceptance must be completed by the site owner before calling this release fully verified.
