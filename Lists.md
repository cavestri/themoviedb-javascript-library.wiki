	theMovieDb.lists
## Methods

**getById(options, parameter1, parameter2)**

This method allows you to get a list by id, it accepts three parameters, the first one must be an object that must have a list id, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#lists).

Call the method:

	theMovieDb.lists.getById({"id":"509ec17b19c2950a0600050d" }, successCB, errorCB)

**getStatusById(options, parameter1, parameter2)**

This method allows you to check if a movie ID is already added to a list, it accepts three parameters, the first one must be an object that must have a list id and a movie_id, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#lists).

Call the method:

	theMovieDb.lists.getStatusById({"id":"509ec17b19c2950a0600050d", "movie_id":76203 }, successCB, errorCB)

**addList(options, body, parameter1, parameter2)**

//TODO

**addItem(options, body, parameter1, parameter2)**

//TODO

**removeItem(options, body, parameter1, parameter2)**

//TODO

**clearList(options, parameter1, parameter2)**

//TODO

**removeList(options, body, parameter1, parameter2)**

//TODO