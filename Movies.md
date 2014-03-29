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

**getTranslations(options, parameter1, parameter2)**

This method allows you to get the translations of a movie, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#movies).

Call the method:

	theMovieDb.movies.getTranslations({"id":76203 }, successCB, errorCB)

**getSimilarMovies(options, parameter1, parameter2)**

This method allows you to get similar movies of a movie, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#movies).

Call the method:

	theMovieDb.movies.getSimilarMovies({"id":76203 }, successCB, errorCB)

**getReviews(options, parameter1, parameter2)**

This method allows you to get reviews for a movie, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#movies).

Call the method:

	theMovieDb.movies.getReviews({"id":76203 }, successCB, errorCB)

**getLists(options, parameter1, parameter2)**

This method allows you to get the lists that the movie belongs to, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#movies).

Call the method:

	theMovieDb.movies.getLists({"id":76203 }, successCB, errorCB)

**getChanges(options, parameter1, parameter2)**

This method allows you to get the changes for a specific movie id, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#movies).

Call the method:

	theMovieDb.movies.getChanges({"id":76203 }, successCB, errorCB)