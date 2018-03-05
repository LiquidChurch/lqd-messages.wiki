These files are found in the \includes\shortcodes folder.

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
* shortcodes-audio-player\class-shortcode.php = Multiple classes.
  - GCS_Shortcodes_Audio_Player, which extends GCS_Shortcodes_Base.
     - __construct = Constructor
  - GCS_Shortcodes_Audio_Player_Run, which extends GCS_Shortcodes_Run_Base.
     - shortcode = Returns gc_get_sermon_audio_player.
  - GCS_Shortcodes_Audio_Player_admin, which extends GCSS_Recent_Admin_Base.
     - js_button_data = Sets up the button.
     - fields = Adds fields to the button modal using CMB2.
* shortcodes-play-button\class-admin.php = GCSS_Play_Button_Admin which extends GCS_Shortcodes_Admin_Base.
  - js_button_data = Sets up the button.
  - fields = Adds fields to the button modal using CMB2.
* shortcodes-play-button\class-run.php = GCSS_Play_Button_Run which extends GCS_Shortcodes_Run_Base.
  - shortcode = Shortcode output.
  - most_recent_sermon = Returns most_recent_with_video.
  - get_inline_styles
  - get_extra_classes
  - do_scripts
  - video_modal