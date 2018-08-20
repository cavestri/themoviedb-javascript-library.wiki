**getInformation(options, parameter1, parameter2)**

This method allows you to get the basic information for an account, it accepts three parameters, the first one must be an object that must have a session_id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/account/get-account-details).

Call the method:

	theMovieDb.account.getInformation({"session_id": <session_id>}, successCB, errorCB)

**getList(options, parameter1, parameter2)**

This method allows you to get the lists that you have created and marked as a favorite, it accepts three parameters, the first one must be an object that must have a session_id and userd id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/account/get-created-lists).

Call the method:

	theMovieDb.account.getList({"id":<user_id>, "session_id": <session_id>}, successCB, errorCB)

**getFavoritesMovies(options, parameter1, parameter2)**

This method allows you to get the list of favorite movies for an account, it accepts three parameters, the first one must be an object that must have a session_id and userd id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/account/get-favorite-movies).

Call the method:

	theMovieDb.account.getFavoritesMovies({"id":<user_id>, "session_id": <session_id>}, successCB, errorCB)

**getRatedMovies(options, parameter1, parameter2)**

This method allows you to get the list of rated movies (and associated rating) for an account, it accepts three parameters, the first one must be an object that must have a session_id and userd id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/account/get-rated-movies).

Call the method:

	theMovieDb.account.getRatedMovies({"id":<user_id>, "session_id": <session_id>}, successCB, errorCB)

**getWatchlist(options, parameter1, parameter2)**

This method allows you to get the list of movies on an accounts watchlist, it accepts three parameters, the first one must be an object that must have a session_id and userd id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/account/get-movie-watchlist).

Call the method:

	theMovieDb.account.getWatchlist({"id":<user_id>, "session_id": <session_id>}, successCB, errorCB)

**addFavorite(options, parameter1, parameter2)**

This method allows you to add or remove a movie to an accounts favorite list, it accepts three parameters, the first one must be an object that must have a session_id, a userd id, a movie_id and if is favorite or not, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/account/mark-as-favorite).

Call the method:

	theMovieDb.account.addFavorite({"id":<user_id>, "session_id": <session_id>, "movie_id": 76203, "favorite": true}, successCB, errorCB)

**addMovieToWatchlist(options, parameter1, parameter2)**

This method allows you to add or remove a movie to an accounts watch list, it accepts three parameters, the first one must be an object that must have a session_id, a userd id, a movie_id and if should be added to  the movie watchlist or not, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/account/add-to-watchlist).

Call the method:

	theMovieDb.account.addMovieToWatchlist({"id":<user_id>, "session_id": <session_id>, "movie_id": 76203, "movie_watchlist": true}, successCB, errorCB)