	theMovieDb.movies
## Methods

**getById(options, parameter1, parameter2)**

This method allows you to get the basic movie information for a specific movie id, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#movies).

Call the method:

	theMovieDb.movies.getById({"id":76203 }, successCB, errorCB)

**getAlternativeTitles(options, parameter1, parameter2)**

This method allows you to get the alternative titles for a specific movie id, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#movies).

Call the method:

	theMovieDb.movies.getImages({"id":76203 }, successCB, errorCB)

**getKeywords(options, parameter1, parameter2)**

This method allows you to get the keywords for a specific movie id, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#movies).

Call the method:

	theMovieDb.movies.getKeywords({"id":76203}, successCB, errorCB)

**getReleases(options, parameter1, parameter2)**

This method allows you to get the releases of a movie, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#movies).

Call the method:

	theMovieDb.credits.getReleases({"id": 76203}, successCB, errorCB)

**getTrailers(options, parameter1, parameter2)**

This method allows you to get the trailers of a movie, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#movies).

Call the method:

	theMovieDb.movies.getTrailers({"id":76203}, successCB, errorCB)
