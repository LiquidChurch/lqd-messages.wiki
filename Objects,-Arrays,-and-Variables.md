# Base Class
Our base class is GC_Sermons_Plugin. An instance is created using $single_instance. To this instance we then attach a number of other objects, methods, and properties.

## Properties
* Version of Plugin: VERSION
* URL of Plugin Directory: $url
* Path of Plugin Directory: $path
* Plugin Basename: $basename
* Singleton of Plugin: $single_instance
* Plugin Requirements = $requirements
* Missed Requirements = $missed_requirements

## Attached Objects
* Instance of GCS_Sermons = $sermons
* Instance of GCS_Taxonomies = $taxonomies
* instance of GCS_Shortcodes = $shortcodes
* Instance of GCS_Async = $async

## Methods
* __construct
* activate
* get_instance
* deactivate
* hooks
* plugin_classes
* register_required_plugin
* init
* __get

# Sermon Class
Our sermon class inherits from GCS_Post_Types_Base which in turn inherits from CPT_Core.

## Properties
* Parent Plugin Class: $plugin
* Identifier of Object: $id
* Overrides Processed: $overrides_processed
* Bypass Temporary Cache: $flush
* Default WP_Query Args: $query_args

## Objects
* $sermon

## Methods
* __construct
* filter_values
* post_type
* hooks
* new_cmb2
* __get
* admin_hooks
* check_sermon_duplicate_video
* remove_default_boxes_for_sermons
* featured_image_fallback_to_series_image
* save_future_as_published
* label_coming_soon
* fields
* get_excerpt
* columns
* columns_display
* columns_sortable
* columns_sort_func
* admin_column_css
* most_recent_with_video
* most_recent
* most_recent_with_media
* get
* get_many
* most_recent_with_taxonomy
* find_sermon_with_taxonomy

* WP_Post = $post

For Message Posts:

* Media Data = $media
* Image Data = $images
* Series Terms = $series
* Scripture Terms = $scripture
* Single Series Term = $single_series
* Single Series Term = $single_series
* Speakers Term = $speakers
* Single Speaker Term = $speaker
* Topic Terms = $topics
* Tag Terms = $tags
