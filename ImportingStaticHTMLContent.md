The Collection ID Guide, Advanced Help, and User Manual exist as folder-bundles of HTML files and images. This is so that authors can make changes in an HTML editor without needing to set up and run the PSAP application or be fluent in ERB, Git, etc. Changes are made directly to the bundles, and then the bundles are ingested into the application.

## Guidelines for authoring

When changing Collection ID Guide Advanced Help, or User Manual content, **make changes only to the folder bundle** (the `CollectionIDGuide-HTML`, `AdvHelp`, or `UserManual` folders). All image, video, and HTML filenames must be unique throughout the bundle.

### URLs

CIDG, advanced help, and user manual URLs look like:

* https://.../collection-id-guide/page#anchor
* https://.../help/page#anchor
* https://.../manual/page#anchor

These correspond to bundle HTML files of:

* CollectionIDGuide/folder/modulename/page.html
* AdvHelp/page.html
* UserManual/page.html

### Links

#### Within a bundle

To link within a bundle, use a tag like: `<a href="page.html#section">link</a>`.

This link will work when previewing the bundle HTML in a web browser, and it will be automatically modified to work in the application during ingest.

#### Bundle-to-bundle

To link from one bundle to another, add a slash before the component name, using a tag like: `<a href="/collection-id-guide/page#section">link</a>`.

This link **will not** work when previewing the bundle HTML in a web browser.

### Images

1. Images should be placed in an `images` subfolder (like all the other images) and videos in a `videos` subfolder.
2. Full-sized images should be at least 3000 pixels on the longest side, if possible (or two times the width of the entry in [StaticPageImporter::PROFILES](https://github.com/PresConsUIUC/PSAP/blob/develop/app/models/static_page_importer.rb#L3) whose `type` is `full`). There is no benefit to anything larger. If all you have is smaller, that's OK.
3. Don't create web-ready images yourself. This will be done automatically.
4. Reference only your full-sized images in `<img src="">` attributes. There is no need to add `height` or `width` tags, as they will be replaced.

## Getting changes into the application

1. Copy the folder bundle you just changed into `db/seed_data`, overwriting the current copy.
2. Run the following command to generate derivative images/videos and update the `<img>` and `<video>` tags appropriately: `$ bundle exec rake psap:generate_derivatives`. Note that this will create a bunch of duplicate/identical derivatives that should be manually reverted with git.
3. Commit changes with git.
4. Re-seed the content in the database: `$ bundle exec rake psap:seed_static_content`. This command is safe to run in production. In development, `db:seed` will run it automatically.