# Development

See also: [PreparingADevelopmentEnvironment](PreparingADevelopmentEnvironment)

## SCM Workflow

This project uses the "Gitflow" git workflow, described at:
* [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)
* [https://www.atlassian.com/git/workflows#!workflow-gitflow](https://www.atlassian.com/git/workflows#!workflow-gitflow)

## Coding Style

Ruby indentation is two spaces; JavaScript, 4 spaces. Spaces are used instead
of tabs. 80-character margins are aimed for but sometimes exceeded, especially
in the view templates.

Standard Rails idioms are used where possible.

## Assessment Questions

The assessment questions were originally authored in an Excel spreadsheet: `db/seed_data/assessment_questions.xslx`. The `db:seed` rake task parses this spreadsheet and ingests its content. There is no provision for updating the questions once they've been seeded; you'll have to manually go into the database.
