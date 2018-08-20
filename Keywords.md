**getById(options, parameter1, parameter2)**

This method allows you to get the basic information for a specific keyword id, it accepts three parameters, the first one must be an object that must have a keyword id, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/keywords/get-keyword-details).

Call the method:

	theMovieDb.keywords.getById({"id": 1721}, successCB, errorCB);

**getMovies(options, parameter1, parameter2)**

This method allows you to get the list of movies for a particular keyword by id, it accepts three parameters, the first one must be an object that must have a keyword id, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/keywords/get-movies-by-keyword).

Call the method:

	theMovieDb.keywords.getMovies({"id": 1721}, successCB, errorCB);