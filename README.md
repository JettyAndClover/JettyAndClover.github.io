# JETTY & CLOVER

**Where little moments find their place.**

JETTY & CLOVER is a bilingual (English / Chinese) community-facing lifestyle website for sharing everyday moments, travel, photography, and campus life. Its visual direction is inspired by Icelandic Blue Hour: deep ocean blues, warm ivory light, and a quiet seasonal atmosphere.

## Live website

https://jettyandclover.github.io

## Current version

**V14 — Consistent Author Names**

The website is a static front end hosted with GitHub Pages and connected to Appwrite for authentication and data storage.

## Features

- Bilingual interface (English / Chinese).
- Home, Discover, Stories, Collections, About, and Changelog sections.
- Appwrite account registration and sign-in.
- Publish community stories with a category, title, and body.
- Browse published stories.
- Profile and My Stories areas.
- Edit and delete controls for a user's own stories, subject to the configured Appwrite permissions.
- Author attribution stored with story records.

Some planned community features, including profile-photo uploads, story-cover uploads, likes, and comments, may require additional Appwrite Storage buckets, database attributes, and permissions before they can be enabled.

## Project files

- `index.html` — the website front end, including page views, bilingual text, Appwrite integration, and interactions.
- `README.md` — project overview, features, and deployment notes.
- `CHANGELOG.md` — version history and notable changes.

## Appwrite configuration

The front end uses an Appwrite project and a TablesDB database. The project currently contains tables for:

- `profiles`
- `posts`
- `post_images`
- `comments`
- `likes`

The exact table and column IDs used by the deployed front end must match the Appwrite project configuration.

### Posts author fields

- `author_id` identifies the Appwrite account that created a story.
- `author_name` stores the author's display name so that all visitors can see the same attribution.

For V14, add the following column to the `posts` table before publishing new stories:

| Setting | Value |
| --- | --- |
| Key | `author_name` |
| Type | String (deprecated), if this is the String type offered by the current Appwrite console |
| Size | `80` |
| Required | No |
| Array | No |
| Default value | Empty |

V14 writes `author_name` when a story is created and displays the saved value to all visitors. Older records created before this field existed may not contain an author name; those records use a fallback label until their attribution is filled in.

Do not make `author_name` required: older records may not have a value.

## Deployment

1. Replace the repository's `index.html` with the latest tested version.
2. Confirm the Appwrite project endpoint, project ID, database ID, table IDs, and permissions in the front-end configuration.
3. Confirm that the `posts.author_name` column exists as described above before using V14 publishing.
4. Commit the updated files to the `main` branch.
5. Wait for the GitHub Pages deployment to finish, then refresh the live site.

## Important notes

- GitHub Pages hosts the static website; Appwrite handles authentication and database operations.
- Never publish Appwrite server API keys or other secret credentials in this repository. A browser client should use only the intended public project configuration.
- Database permissions should be reviewed in Appwrite. The website's UI alone is not a security boundary.
- Test publishing, author attribution, editing, and deletion with at least two separate test accounts after changing the schema or permissions.

## Design direction

Deep ocean blues, warm ivory, refined serif headings, generous whitespace, and a calm seasonal atmosphere.
