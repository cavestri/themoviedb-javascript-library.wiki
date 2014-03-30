**getById(options, parameter1, parameter2)**

This method allows you to get the primary information about a TV episode by combination of a season and episode number, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvseasons).

Call the method:

	theMovieDb.tvEpisodes.getById({"id":3572, "season_number": 1, "episode_number": 1}, successCB, errorCB)

**getCredits(options, parameter1, parameter2)**

This method allows you to get the TV episode credits by combination of season and episode number, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvseasons).

Call the method:

	theMovieDb.tvEpisodes.getCredits({"id":3572, "season_number": 1, "episode_number": 1}, successCB, errorCB)

**getExternalIds(options, parameter1, parameter2)**

This method allows you to get the external ids (imdb_id, freebase_mid, freebase_id, tvrage_id) for a TV episode by comabination of a season and episode number, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvseasons).

Call the method:

	theMovieDb.tvEpisodes.getExternalIds({"id":3572, "season_number": 1, "episode_number": 1}, successCB, errorCB)

**getImages(options, parameter1, parameter2)**

This method allows you to get the images (episode stills) for a TV episode by combination of a season and episode number (since episode stills don't have a language, this call will always return all images), it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvseasons).

Call the method:

	theMovieDb.tvEpisodes.getImages({"id":3572, "season_number": 1, "episode_number": 1}, successCB, errorCB)