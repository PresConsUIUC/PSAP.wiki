The Format ID Guide and Advanced Help exist as bundles of standalone HTML files linking to each other and to images. This is so that authors can make changes in an HTML editor without needing to set up and run the PSAP application or be fluent in ERB, Git, etc.

## Making changes

When changing Format ID Guide or Advanced Help content, **make changes only to the folder bundle** (the `FormatIDGuide-HTML` or `AdvHelp` folders). There are a few guidelines for authoring:

1. All image, video, and HTML filenames must be unique throughout the bundle. The HTML filename will be the URI fragment: e.g. `something.html` will appear at `http://../format-id-guide/something` or `http://../help/something` (depending on the folder it lived in).
2. Images should be placed in an `images` subfolder (like all the other images) and videos in a `videos` subfolder.
3. Full-sized images should be at least 3000 pixels on the longest side, if possible (or two times the width of the entry in `StaticPageImporter::PROFILES` whose `type` is `full`). There is no benefit to anything larger. If all you have is smaller, that's OK.
4. Don't worry about creating web-ready images yourself. This will be done automatically.
5. Reference only your full-sized images in `<img src="">` attributes. There is no need to add `height` or `width` tags, as they will be replaced.
6. Use semantic markup in step with the rest of the content.

## Getting changes into the application

1. Copy the folder bundle you just changed into `db/seed_data`, overwriting the current copy.
2. Run one of the following commands to generate derivative images/videos and update the `<img>` and `<video>` tags appropriately: `$ bundle exec rake psap:generate_fidg_derivatives` or `generate_help_derivatives`
3. Commit changes with git.
4. Re-seed the content in the database: `$ bundle exec rake psap:seed_fidg_content` or `seed_help_content`. These commands are safe to run in production. In development, `db:seed` will run them automatically.