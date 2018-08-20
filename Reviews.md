**getById(options, parameter1, parameter2)**

This method allows you to get the full details of a review by ID, it accepts three parameters, the first one must be an object that must have a review id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/reviews/get-review-details).

Call the method:

	theMovieDb.reviews.getById({"id":"5013bc76760ee372cb00253e"}, successCB, errorCB)
