**getById(options, parameter1, parameter2)**

This method allows you to get the basic movie information for a specific movie id, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-details).

Call the method:

	theMovieDb.movies.getById({"id":76203 }, successCB, errorCB)


**getAccountStates(options, parameter1, parameter2)**

This method allows you to get the status of whether or not the movie has been rated or added to their favourite or watch lists, it accepts three parameters, the first one must be an object that must have a movie id and a session_id, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-account-states).

Call the method:

	theMovieDb.movies.getAccountStates({"session_id": <session_id>, "id": 76203}, successCB, errorCB)


**getAlternativeTitles(options, parameter1, parameter2)**

This method allows you to get the alternative titles for a specific movie id, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-alternative-titles).

Call the method:

	theMovieDb.movies.getAlternativeTitles({"id":76203 }, successCB, errorCB)


**getChanges(options, parameter1, parameter2)**

This method allows you to get the changes for a specific movie id, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-changes).

Call the method:

	theMovieDb.movies.getChanges({"id":76203 }, successCB, errorCB)

**getCredits(options, parameter1, parameter2)**

This method allows you to get the credits (casts and crew) of a movie, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-credits).

Call the method:

	theMovieDb.movies.getCredits({"id":76203 }, successCB, errorCB)


**getExternalIds(options, parameter1, parameter2)**

This method allows you to get the external ids for a specific movie id, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-external-ids).

Call the method:

	theMovieDb.movies.getExternalIds({"id":76203 }, successCB, errorCB)


**getImages(options, parameter1, parameter2)**

This method allows you to get the images for a specific movie id, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-images).

Call the method:

	theMovieDb.movies.getImages({"id":76203 }, successCB, errorCB)


**getKeywords(options, parameter1, parameter2)**

This method allows you to get the keywords for a specific movie id, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-keywords).

Call the method:

	theMovieDb.movies.getKeywords({"id":76203}, successCB, errorCB)


**getReleases(options, parameter1, parameter2)**

This method allows you to get the releases of a movie, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-release-dates).

Call the method:

	theMovieDb.movies.getReleases({"id": 76203}, successCB, errorCB)


**getVideos(options, parameter1, parameter2)**

This method allows you to get the videos of a movie, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-videos).

Call the method:

	theMovieDb.movies.getVideos({"id":76203}, successCB, errorCB)


**getTranslations(options, parameter1, parameter2)**

This method allows you to get the translations of the movie details for a specific movie id, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-translations).

Call the method:

	theMovieDb.movies.getTranslations({"id":76203 }, successCB, errorCB)


**getRecommendations(options, parameter1, parameter2)**

This method allows you to get the recommended movies for a specific movie id, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-recommendations).

Call the method:

	theMovieDb.movies.getRecommendations({"id":76203 }, successCB, errorCB)


**getSimilarMovies(options, parameter1, parameter2)**

This method allows you to get similar movies of a movie, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-similar-movies).

Call the method:

	theMovieDb.movies.getSimilarMovies({"id":76203 }, successCB, errorCB)


**getReviews(options, parameter1, parameter2)**

This method allows you to get reviews for a movie, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-reviews).

Call the method:

	theMovieDb.movies.getReviews({"id":76203 }, successCB, errorCB)


**getLists(options, parameter1, parameter2)**

This method allows you to get the lists that the movie belongs to, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-movie-lists).

Call the method:

	theMovieDb.movies.getLists({"id":76203 }, successCB, errorCB)


**getLatest(parameter1, parameter2)**

This method allows you to get the latest movie added, it accepts two parameters that must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-latest-movie).

Call the method:

	theMovieDb.movies.getLatest(successCB, errorCB)


**getNowPlaying(options, parameter1, parameter2)**

This method allows you to get the list of movies playing in theatres (this list refreshes every day), it accepts three parameters, the first one must be an object that can be empty or can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-now-playing).

Call the method:

	theMovieDb.movies.getNowPlaying({}, successCB, errorCB)


**getPopular(options, parameter1, parameter2)**

This method allows you to get the list of popular movies on The Movie Database (this list refreshes every day), it accepts three parameters, the first one must be an object that can be empty or can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-popular-movies).

Call the method:

	theMovieDb.movies.getPopular({}, successCB, errorCB)


**getTopRated(options, parameter1, parameter2)**

This method allows you to get the list of top rated movies, by default, this list will only include movies that have 10 or more votes (this list refreshes every day), it accepts three parameters, the first one must be an object that can be empty or can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-top-rated-movies).

Call the method:

	theMovieDb.movies.getTopRated({}, successCB, errorCB)


**getUpcoming(options, parameter1, parameter2)**

This method allows you to get the list of upcoming movies (this list refreshes every day), it accepts three parameters, the first one must be an object that can be empty or can have one (or more) of the allowed options, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/get-upcoming).

Call the method:

	theMovieDb.movies.getUpcoming({}, successCB, errorCB)


**rate(options, body, parameter1, parameter2)**

This method allows you to rate a movie, it accepts four parameters, the first one must be an object that must have a movie id and a session_id, the second parameter must be a rate value, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/rate-movie).

Call the method:

	theMovieDb.movies.rate({"session_id": <session_id>, "id": 76203}, 8, successCB, errorCB)


**rateGuest(options, body, parameter1, parameter2)**

This method allows you to rate a movie as guest, it accepts four parameters, the first one must be an object that must have a movie id and a guest_session_id, the second parameter must be a rate value, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/rate-movie).

Call the method:

	theMovieDb.movies.rateGuest({"guest_session_id": <guest_session_id>, "id": 76203}, 8, successCB, errorCB)


**removeRate(options, parameter1, parameter2)**

This method allows you to remove a rating for a movie, it accepts three parameters, the first one must be an object that must have a movie id and a session_id, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/delete-movie-rating).

Call the method:

	theMovieDb.movies.removeRate({"session_id": <session_id>, "id": 76203}, successCB, errorCB)


**removeRateGuest(options, parameter1, parameter2)**

This method allows you to remove a rating for a movie in a guest session, it accepts three parameters, the first one must be an object that must have a movie id and a guest_session_id, the other two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/movies/delete-movie-rating).

Call the method:

	theMovieDb.movies.removeRateGuest({"guest_session_id": <guest_session_id>, "id": 76203}, successCB, errorCB)
