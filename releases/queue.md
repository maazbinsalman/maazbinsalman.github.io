# Release queue

One project goes live each week, oldest "ready" entry first. The scheduled weekly release reads this file.

For each entry:
- `status:` is `waiting` while the project is still being built, `ready` when it can go live, and `released YYYY-MM-DD` after it's been published.
- `image:` is a JPG screenshot about 1200px wide in `releases/assets/`, copied to `assets/` on release.
- `card:` is an `<article class="project">` block, in the same format as the existing ones in index.html. It goes right after the two take-home case studies.
- `profile_row:` is the row added at the top of the "Case studies" table in the profile README.
- `profile_note:` (optional) replaces the paragraph under the profile's case study table.
- `linkedin:` is a draft post for Maaz to edit and post himself.

<!-- entries below -->
