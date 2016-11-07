The Collection ID Guide, Advanced Help, and User Manual exist as folder-bundles of HTML files and images. This is so that authors can make changes in an HTML editor without needing to set up and run the PSAP application or be fluent in ERB, Git, etc. Changes are made directly to the bundles, and then the bundles are ingested into the application.

## Making changes

When changing Collection ID Guide Advanced Help, or User Manual content, **make changes only to the folder bundle** (the `CollectionIDGuide-HTML`, `AdvHelp`, or `UserManual` folders).

## Guidelines for authoring

1. All image, video, and HTML filenames must be unique throughout the bundle. The HTML filename will be the URI fragment: e.g. `something.html` will appear at `http://../collection-id-guide/something`, `http://../help/something`, etc. (depending on the folder it lived in).
2. Images should be placed in an `images` subfolder (like all the other images) and videos in a `videos` subfolder.
3. Full-sized images should be at least 3000 pixels on the longest side, if possible (or two times the width of the entry in [StaticPageImporter::PROFILES](https://github.com/PresConsUIUC/PSAP/blob/develop/app/models/static_page_importer.rb#L3) whose `type` is `full`). There is no benefit to anything larger. If all you have is smaller, that's OK.
4. Don't create web-ready images yourself. This will be done automatically.
5. Reference only your full-sized images in `<img src="">` attributes. There is no need to add `height` or `width` tags, as they will be replaced.
6. Use semantic markup in step with the rest of the content.

## Getting changes into the application

1. Copy the folder bundle you just changed into `db/seed_data`, overwriting the current copy.
2. Run the following command to generate derivative images/videos and update the `<img>` and `<video>` tags appropriately: `$ bundle exec rake psap:generate_derivatives`. Note that this will create a bunch of duplicate/identical derivatives that should be manually reverted with git.
3. Commit changes with git.
4. Re-seed the content in the database: `$ bundle exec rake psap:seed_static_content`. This command is safe to run in production. In development, `db:seed` will run it automatically.