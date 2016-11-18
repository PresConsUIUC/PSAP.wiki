# Collection ID Guide, Advanced Help, User Manual

See [HTMLBundles](HTMLBundles).

# Other HTML pages within the application

The application contains a number of mostly-but-not-entirely-static HTML pages that live outside of a bundle. ([Simple Help](https://psap.library.illinois.edu/simple-help) is one example.) These are a little more awkward to edit, because they are written using a superset of HTML called ERB. [(Here is the simple help page in ERB.)](https://github.com/PresConsUIUC/PSAP/blob/develop/app/views/help/simple_index.html.erb) ERB files contain tags that look like `<% %>`. The application will replace these tags with dynamic value when the page is loaded. When ERB files are loaded in a web browser outside of the application, the ERB tags won't look right.

To edit these files, the main options are:

1. Copy the ERB code of the file you want to edit into an HTML file, and edit the HTML parts. Ignore the ERB tags. When finished, pass it on to @adolski for re-insertion into the application.
2. Use git to clone the application. Edit the ERB files directly, previewing them in the application as you go, commit your changes and push them back to the repository.

# Assessment Questions

Once they have been deployed into the production environment, assessment questions are generally not editable. @adolski can make isolated tweaks, but these should be limited and should not be anything that would change the meanings of the questions.