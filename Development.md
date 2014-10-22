# Development

See also: [PreparingADevelopmentEnvironment](PreparingADevelopmentEnvironment)

## SCM Workflow

This project uses the "Gitflow" git workflow, described at:
* [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)
* [https://www.atlassian.com/git/workflows#!workflow-gitflow](https://www.atlassian.com/git/workflows#!workflow-gitflow)

## Coding Standards

Ruby indentation is two spaces; JavaScript, 4 spaces. Spaces are used instead
of tabs. 80-character margins are aimed for but sometimes exceeded, especially
in the view templates.

## Format ID Guide

The Format ID Guide was originally authored as a bundle of standalone HTML files linking to each other and to images. This was so that authors could make changes without needing to set up and run the PSAP application or be fluent in ERB, Git, etc.

### Making changes

When changing Format ID Guide content, **make changes only to the Format ID Guide bundle** (the `FormatIDGuide-HTML` folder). There are a few guidelines for authoring the Guide:

1. All image, video, and HTML filenames must be unique throughout the guide. The HTML filename will be the URI fragment: e.g. `opticalmedia.html` will appear at `http://...../format-id-guide/opticalmedia`.
2. Images should be placed in an `images` subfolder (like all the other images) and videos in a `videos` subfolder.
3. Full-sized images should be at least 3000 pixels on the longest side, if possible (or two times the width of the entry in `FormatIdGuide::PROFILES` whose `type` is `full`). There is no benefit to anything larger. If all you have is smaller, that's OK.
4. Reference only your full-sized images in `<img src="">` attributes. There is no need to add `height` or `width` tags, as they will be replaced.
5. Use semantic markup in step with the rest of the Guide.

### Getting changes into the application

1. Copy the bundle you just changed to `db/seed_data/FormatIDGuide-HTML`, overwriting the current copy.
2. Run the following command to generate derivative images/videos and update the `<img>` and `<video>` tags appropriately: `$ bundle exec rake psap:generate_fidg_derivatives`
3. Commit changes with git.
4. Re-seed the content in the database: `$ bundle exec rake psap:seed_fidg_content`. This command is safe to run in production. In development, `db:seed` will run it automatically.

## Assessment Questions

The assessment questions were originally authored in an Excel spreadsheet: `db/seed_data/assessment_questions.xslx`. The `db:seed` rake task parses this spreadsheet and ingests its content. There is no provision for updating the questions once they've been seeded.
