	theMovieDb.lists
## Methods

**getById(options, parameter1, parameter2)**

This method allows you to get a list by id, it accepts three parameters, the first one must be an object that must have a list id, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#lists).

Call the method:

	theMovieDb.lists.getById({"id":"1" }, successCB, errorCB)
