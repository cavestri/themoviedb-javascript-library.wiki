	theMovieDb.configurations
## Methods
**getConfiguration(parameter1, parameter2)**

The **getConfiguration** method allows you to get the system wide configuration information, it accept two parameters that must be functions and will be used as callbacks for the request.

**Example:**

Define two callbacks, one for success and another for error:

	function successCB(data) {
		console.log("Success callback: " + data);
	};
            
	function errorCB(data) {
    	console.log("Error callback: " + data);
    };

Call the method to get the current configuration details:

	theMovieDb.configurations.getConfiguration(successCB, errorCB)

If all goes fine, the request will end calling the success callback and will return something like:

	{
		"images" : {
			"base_url" : "http://image.tmdb.org/t/p/",
			"secure_base_url" : "https://image.tmdb.org/t/p/",
			"backdrop_sizes" : ["w300", "w780", "w1280", "original"],
			"logo_sizes" : ["w45", "w92", "w154", "w185", "w300", "w500", "original"],
			"poster_sizes" : ["w92", "w154", "w185", "w342", "w500", "original"],
			"profile_sizes" : ["w45", "w185", "h632", "original"],
			"still_sizes" : ["w92", "w185", "w300", "original"]
		},
		"change_keys" : ["adult", "also_known_as", "alternative_titles", "biography", "birthday", "budget", "cast", "character_names", "crew", "deathday", "general", "genres", "homepage", "images", "imdb_id", "name", "original_title", "overview", "plot_keywords", "production_companies", "production_countries", "releases", "revenue", "runtime", "spoken_languages", "status", "tagline", "title", "trailers", "translations"]
	}