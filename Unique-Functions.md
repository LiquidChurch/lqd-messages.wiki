These are unique functions to the Liquid Messages plugin. This does not include wrapper functions (functions that wrap built-in WP functionality under a different name).

* series_image = Get the series image.
* get_speakers = Get all speakers for this message.
* get_speaker = Get single speaker for message.
* get_series = Get single series for message.
* get_scriptures = Get scriptures for this message.
* get_others_in_series = Return other messages in series.
* get_others_by_speaker = Return other messages by same speaker.
* init_taxonomy = Initiates the taxonomy.
* gc_get_sermon_post = Gets a GCS_Sermon_Post object from post object or ID.
* gc_get_sermon_series_info = Gets info for a series attached to the message.
* gc_get_sermon_speaker_info = Gets info for a speaker attached to the message.
* gc_get_sermon_related_links = Gets related links output for the message.
* gc_get_sermon_video_player = Gets video player for the message.
* gc_get_sermon-audio_player = Gets audio player for the message.
* gc_search_get_next_results_link = Gets next search results page link when using search widget.
* gc_search_get_previous_results_link = Gets previous search results page link when using search widget.
* gc__get_arg = Helper function for getting $E_GET values w/optional default value.
* gc_sermons = Wraps GC_Sermons_Plugin::get_instance(), essentially grabs the GC_Sermons_plugin object and returns it.