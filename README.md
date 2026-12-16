# JETTY & CLOVER — V15.1.10.6
**Discover · 探索新章** · 2026-12-16

> Every element has a purpose. Every interaction has a meaning.
> 每一个元素都有存在的意义，每一次交互都有实际的价值。

Cumulative V15.1.10.1–V15.1.10.6 release based on owner-accepted V15.1.9.5. This is an incremental release, not a replacement site.

## What changed
- Discover separates Stories and Members. Public story search supports title, content, display name, stable unique @username, topic, publication window (7/30 days), newest/oldest/all-time/weekly sorting and incremental results.
- In Bloom shows up to three positively scored weekly stories. Popularity is distinct non-author story Clover givers + twice distinct non-author commenters, per story; weekly uses interaction timestamps in the past seven days. All-time uses the same weighting without the window. Ties use publication date and story ID; no interaction data falls back to recent stories.
- Member discovery uses existing public profiles and handles; alphabetic or Community Pulse sorting. Weekly Pulse retains the original 3× stories + 2× distinct conversations + 1× distinct places lit formula. No ranking for members who disable public statistics; no email, IP, private bookmarks, age or private profile fields shown.
- Public member pages retain bio, avatar, handle and public story links; timelines load 12 cards at a time. Public-statistics setting also controls profile creation month (not verified account-join date) and Pulse. Hidden timelines do not reveal a featured story on that profile. Public stories remain independently visible.
- Original logo, Blue Hour + Christmas/New Year/Spring themes, tree/countdown, Stories, Collections, clovers, photo comments, nested threads, mentions, notifications and account features remain intact.

## Files and deployment
Use the four root website/docs files and the independent Function archive. The existing V15.1.9.5 function remains compatible: no server business logic changes; new archive contains identical server source, updated package metadata and regression tests. No new Appwrite resources/scopes. See DEPLOYMENT.md.

## Verification
Node syntax, backend service mocks, full frontend VM, actual Canvas theme switches and Discover tests passed. Local Chromium executable absent, so real browser/mobile visuals and live Appwrite/GitHub Pages remain unverified. No production access or deployment performed. Next: full V15.1 owner regression, then V15.2 feedback box and bulletin.
