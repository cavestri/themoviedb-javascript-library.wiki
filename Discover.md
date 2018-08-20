**getMovies(options, parameter1, parameter2)**

This method allows you to discover movies by different types of data like average rating, number of votes, genres and certifications. It accepts three parameters, the first one must be an object that could have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/discover/movie-discover).

Call the method:

	theMovieDb.discover.getMovies({}, successCB, errorCB)

**getTvShows(options, parameter1, parameter2)**

This method allows you to discover TV shows by different types of data like average rating, number of votes, genres and certifications. It accepts three parameters, the first one must be an object that could have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/discover/tv-discover).

Call the method:

	theMovieDb.discover.getTvShows({}, successCB, errorCB)