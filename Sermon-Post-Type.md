The sermon post type is the center of this plugin's functionality. The post-type has several associated taxonomies and custom fields for building out your sermon archive.

GC Sermons comes with a GCS_Sermon_Post WP_Post wrapper class specifically for posts in the Sermon post-type.

You can get an instance of this class using the `gc_get_sermon_post( $post_id )` helper function.

# Get the Sermon Object

`$sermon = gc_get_sermon_post( $sermon_identifier );`

- `$sermon_identifier` can use `$sermon->ID`, `$sermon->post_name`, `$sermon->post_date`, etc. All of these works as normal `WP_Post` parameters.

# Get Video (Wrapper)
`$video_player = $sermon->get_video_player( $args = array() );`

# Get Audio (Wrapper)
`$audio_player = $sermon->get_audio_player();`

# Get Permalink (Wrapper)
`$permalink = $sermon->permalink();`

# Get the Sermon Title (Wrapper)
`$title = $sermon->title();`

# Get the Excerpt (Wrapper)
`$excerpt = $sermon->loop_excerpt();`

# Get the Featured Image for Sermon
`$featured_image = $sermon->featured_image( $size = 'full', $attr = '' );

- $size - Optional. Image size to use; accepts any valid image size or an array of width and height values in pixels.
- $attr - Option. Query string or array of attributes.

# 

Wrapper for get_post_thumbnail_id

    Returns: Post thumbnail ID or empty string.

$featured_image_id = $sermon->featured_image_id();

Get the series image.

    $size Param: Optional. Image size to use. Accepts any valid image size, or an array of width and height values in pixels (in that order). Default 'full'.
    $attr Param: Optional. Query string or array of attributes. Default empty.
    Returns: The series image tag.

$series_image = $sermon->series_image( $size = 'full', $attr = '' );

Get single speaker for this sermon

    $args Param: to pass to GCS_Taxonomies_Base::get()
    Returns: Speaker term object.

$speaker = $sermon->get_speaker( $args = array() );

Get single series for this sermon

    $args Param: to pass to GCS_Taxonomies_Base::get()
    Returns: Series term object.

$series = $sermon->get_series( $args = array() );

Get other sermons in the same series.

    $args Param: Array of WP_Query arguments.
    Returns: WP_Query instance if successful.

$others_in_series = $sermon->get_others_in_series( $args = array() );

Get other sermons by the same speaker.

    $args Param: Array of WP_Query arguments.
    Returns: WP_Query instance if successful.

$others_by_speaker = $sermon->get_others_by_speaker( $args = array() );

Wrapper for get_the_terms for the series taxonomy

    Returns: Array of series terms

$series = $sermon->series();

Wrapper for get_the_terms for the speaker taxonomy

    Returns: Array of speaker terms

$speakers = $sermon->speakers();

Wrapper for get_the_terms for the topic taxonomy

    Returns: Array of topic terms

$topics = $sermon->topics();

Wrapper for get_the_terms for the tag taxonomy

    Returns: Array of tag terms

$tags = $sermon->tags();

Wrapper for get_post_meta

    $key Param: Meta key
    Returns: Value of post meta

$meta = $sermon->get_meta( $key );