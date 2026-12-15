# JETTY & CLOVER — V15.1.8.3

Personal Space & Story Timeline.

This release adds public member activity statistics (optional), one featured published story, a chronological public story timeline, and member-controlled visibility settings. The saved-story count and bookmark records remain private to the account owner.

## Release files
- `index.html` — website
- `profile-initializer-V15.1.8.3.tar.gz` — existing Appwrite Function source package
- `CHANGELOG.md` — synchronized repository and in-site update log
- `DEPLOYMENT.md` — database, Function, website deployment and acceptance steps

Read `DEPLOYMENT.md` before deploying. The existing `profiles` table needs three optional attributes: `show_stats` (Boolean, default true), `show_timeline` (Boolean, default true), and `featured_post_id` (String, size 36). No new Function, API key, Storage bucket or table is required.
