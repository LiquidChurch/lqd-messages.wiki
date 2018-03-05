* class-shortcodes.php = GCS_Shortcodes Class
  - __construct = Constructor.
  - __get = Magic getter for our object.
* class-shortcodes-admin-base.php = GCS_Shortcodes_Admin_Base Class, which extends WDS_Shortcode_Admin.
  - __construct = Constructor.
  - maybe_remove_prefixes = If the shortcode has a prefix property, remote it from the shortcode attributes.
* class-shortcodes-base.php = GCS_Shortcodes_Base.
  - __construct = Constructor.
  - hooks = Initialize hooks.
* class-shortcodes-recent-admin-base.php = GCSS_Recent_Admin_Base, which extends GCS_Shortcodes_Admin_Base.
  - __construct = Constructor.
  - enqueue_js
  - maybe_remove_recent_attribute = Removes 'recent' shortcode attribute when it isn't applicable.
* class-shortcodes-run-base.php = GCS_Shortcodes_Run_Base, which extends WDS_Shortcodes.
  - __construct = Constructor
  - get_sermon
  - get_most_recent_sermon
  - get_inline_styles