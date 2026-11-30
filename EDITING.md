# Editing your academic website

This site keeps the AcademicPages sidebar and the simple flow of Onat Gungor's website: a homepage followed by Publications, Mentoring, and a CV preview page.

## Start here

1. Replace every visible `[placeholder]` in `_pages/about.md` and `_pages/cv.md`. Confirm your M.S. completion status and add your PhD institution, department, and start date.
2. Edit `_config.yml`: `author.bio`, location, employer (university), email, and social profiles. Your existing photo and contact details are preserved. Blank profile fields are hidden. Restart Jekyll after configuration changes.
3. Add your headshot to `images/` and set its filename in `_data/profile.yml`. The current photo is `profile_photo.png`. Jekyll reloads this data file automatically; no server restart is needed for photo changes.
4. Add homepage news in reverse chronological order in `_pages/about.md`.
5. Update `_pages/mentoring.md` when you have mentoring experience to share.
6. Replace `files/cv/resume.pdf` with your latest PDF resume, keeping that exact filename. The CV page previews it and offers a download.

Teaching and course pages are unpublished (`published: false`) and are no longer linked from the menu or CV. Their source files are retained for your records.

Edit the final paragraph of `_pages/about.md` to update your hobbies and interests. The former Miscellaneous page is unpublished.

## Add publications

Edit `_data/publications.yml`. Each entry has `title`, `authors`, `venue`, `year`, and `status` (`accepted`). Add an optional `paperurl` when a public paper link is available. The Publications page displays accepted papers only. Add a paper after acceptance; do not store submitted manuscripts in this public data file.

The old `_publications/` demo collection remains excluded; do not enable those fictional entries.

## Navigation and unused examples

Edit `_data/navigation.yml` to change menu links. Clicking your name returns home. Starter blog posts, talks, portfolio items, and tutorial pages remain in the source but are excluded from the build. Replace their demo content before enabling them. Do not edit `_site/`; it is generated.

## Preview

With Ruby and the repository's Bundler version installed:

```sh
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000. To check a production build, use `bundle exec jekyll build`. Review all placeholders before committing and pushing to the branch configured for GitHub Pages. These source edits do not publish the site themselves.

## Updating the downloadable resume

Replace `files/cv/resume.pdf` with your latest PDF, keeping that filename. The CV page preview, open-in-new-tab link, and download button all use that file. No link changes are needed. Commit and push the replacement to update the live site. The old Word resume is retained as a legacy file but is no longer linked from the CV page.
