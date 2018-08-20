**getMovieList(options, parameter1, parameter2)**

This method allows you to get the list of genres for movies, it accepts three parameters, the first one must be an object that can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/genres/get-movie-list).

Call the method:

	theMovieDb.genres.getMovieList({}, successCB, errorCB)


**getTvList(options, parameter1, parameter2)**

This method allows you to get the list of genres for TV shows, it accepts three parameters, the first one must be an object that can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/genres/get-tv-list).

Call the method:

	theMovieDb.genres.getTvList({}, successCB, errorCB)


**getMovies(options, parameter1, parameter2)**

This method allows you to get the list of movies for a particular genre by id, it accepts three parameters, the first one must be an object that must have a genre id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

Call the method:

	theMovieDb.genres.getMovies({"id": 28}, successCB, errorCB)