# 0.9.0 - Changes Since Fork from GC-Sermons (0.1.6)
This includes changes made to Liquid Church Functionality plugin which will in the near future be integrated into this plugin.
* Adding Sermon
    * Show the most recent sermon series, speakers, and tags as expanded by default.
    * If an oembed video is added to a message that is already associated with another message, warn the user that they may be creating a duplicate message.
    * Added a Resource Language dropdown option to Additional Resources.
    * Under plugin options one can now set the list of options for Display Name and for Resource Language
* Options
    * Individual Message View
         * Checklist allows one to select which message fields display on front end (e.g., sermon image, title, speakers, series, date, etc.).
         * Added option to enable/disable the title being displayed over the message featured image for related messages.
         * Added ability to choose how image handles transitions: without overlay, transitions to overlay on hover; with overlay, transitions to no overlay on hover; no overlay
    * Individual Series View
         * Ability to choose which fields display on front-end (series image, title, description)
         * Also able to control which message fields display on this page
         * Choose which image should be displayed for each individual message in series (message featured or series featured)
    * Series List View
         * Provide option to display the title of the series over the series featured image.
         * Choose the transition type to utilize on hover for image.
         * Whether to fit an entire year of series on a single list page.
    * Search Options
         * Allows one to choose which fields are included when someone searches from front-end (e.g., title, author, topic, tag, summary, video, image, scripture references).
    * Search Results View
         * Provide option to display the title of the series over the series featured image.
         * Choose the transition type to utilize on hover for image.
         * Separate options for each of the above for messages.
    * Social Options
         * One can now enable/disable social share.
         * Allows for insertion of AddThis Script to handle social sharing.