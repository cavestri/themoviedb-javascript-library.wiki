**getById(options, parameter1, parameter2)**

This method allows you to get the primary information about a TV series by id, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/tv/get-tv-details).

Call the method:

	theMovieDb.tv.getById({"id":1396}, successCB, errorCB)

**getCredits(options, parameter1, parameter2)**

This method allows you to get the credits about a TV show, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/tv/get-tv-credits).

Call the method:

	theMovieDb.tv.getCredits({"id":1396}, successCB, errorCB)

**getExternalIds(options, parameter1, parameter2)**

This method allows you to get the externals ids (imdb_id, freebase_mid, freebase_id, tvrage_id) about a TV show, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/tv/get-tv-external-ids).

Call the method:

	theMovieDb.tv.getExternalIds({"id":1396}, successCB, errorCB)

**getImages(options, parameter1, parameter2)**

This method allows you to get the images of a TV show, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/tv/get-tv-images).

Call the method:

	theMovieDb.tv.getImages({"id":1396}, successCB, errorCB)

**getTranslations(options, parameter1, parameter2)**

This method allows you to get the translations of a TV show, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/tv/get-tv-translations).

Call the method:

	theMovieDb.tv.getTranslations({"id":1396}, successCB, errorCB)

**getAiringToday(options, parameter1, parameter2)**

This method allows you to get the list of TV shows that air today (without a specified timezone, this query defaults to EST: Eastern Time UTC-05:00), it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/tv/get-tv-airing-today).

Call the method:

	theMovieDb.tv.getAiringToday({}, successCB, errorCB)

**getOnTheAir(options, parameter1, parameter2)**

This method allows you to get the list of TV shows that are currently on the air (this query looks for any TV show that has an episode with an air date in the next 7 days), it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/tv/get-tv-on-the-air).

Call the method:

	theMovieDb.tv.getOnTheAir({}, successCB, errorCB)

**getPopular(options, parameter1, parameter2)**

This method allows you to get the list of popular TV shows (this list refreshes every day), it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/tv/get-popular-tv-shows).

Call the method:

	theMovieDb.tv.getPopular({}, successCB, errorCB)

**getTopRated(options, parameter1, parameter2)**

This method allows you to get the list of top rated TV shows (by default, this list will only include TV shows that have 2 or more votes and is refreshed every day), it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/tv/get-top-rated-tv).

Call the method:

	theMovieDb.tv.getTopRated({}, successCB, errorCB)
