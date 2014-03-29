	theMovieDb.genres
## Methods

**getList(options, parameter1, parameter2)**

This method allows you to get the list of genres, it accepts three parameters, the first one must be an object that can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#genres).

Call the method:

	theMovieDb.genres.getList({}, successCB, errorCB)

**getMovies(options, parameter1, parameter2)**

This method allows you to get the list of movies for a particular genre by id, it accepts three parameters, the first one must be an object that must have a genre id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#genres).

Call the method:

	theMovieDb.genres.getMovies({"id": 28}, successCB, errorCB)