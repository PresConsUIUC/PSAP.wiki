# Development

## SCM Workflow

This project uses the "Gitflow" git workflow, described at:
* [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)
* [https://www.atlassian.com/git/workflows#!workflow-gitflow](https://www.atlassian.com/git/workflows#!workflow-gitflow)

## Coding Standards

Ruby indentation is two spaces; JavaScript, 4 spaces. Spaces are used instead
of tabs. 80-character margins are aimed for but sometimes exceeded, especially
in the view templates.

## Format ID Guide

The Format ID Guide was originally authored as a bundle of standalone HTML files linking to each other and to images. This was so that authors could make changes without needing to set up and run the PSAP application or be fluent in ERB. When a change needs to be made, it should be made to this bundle. To then import the changes into the application:

1. Delete the current bundle in `db/seed_data/FormatIDGuide-HTML`.
2. Copy the bundle to the path above.
3. Run the following command to generate derivative images at the necessary sizes and update the `<img>` tags appropriately: `$ bundle exec rake psap:process_fidg`
4. Re-seed the database with the following command: `$ bundle exec rake psap:update_fidg`

## Assessment Questions

The assessment questions were originally authored in an Excel spreadsheet. They are initially seeded by the `db:seed` rake task, but there is no provision for updating them at this time.
