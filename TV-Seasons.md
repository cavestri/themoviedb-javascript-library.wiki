**getById(options, parameter1, parameter2)**

This method allows you to get the primary information about a TV season by its season number, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvseasons).

Call the method:

	theMovieDb.tvSeasons.getById({"id":3572, "season_number": 1}, successCB, errorCB)

**getCredits(options, parameter1, parameter2)**

This method allows you to get the cast & crew credits for a TV season by season number, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvseasons).

Call the method:

	theMovieDb.tvSeasons.getCredits({"id":3572, "season_number": 1}, successCB, errorCB)

**getExternalIds(options, parameter1, parameter2)**

This method allows you to get the external ids (imdb_id, freebase_mid, freebase_id, tvrage_id) for a TV season by season number, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvseasons).

Call the method:

	theMovieDb.tvSeasons.getExternalIds({"id":3572, "season_number": 1}, successCB, errorCB)

**getImages(options, parameter1, parameter2)**

This method allows you to get the images for a TV season by season number, it accepts three parameters, the first one must be an object that must have a TV id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvseasons).

Call the method:

	theMovieDb.tvSeasons.getImages({"id":3572, "season_number": 1}, successCB, errorCB)