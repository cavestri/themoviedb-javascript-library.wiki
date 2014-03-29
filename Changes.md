	theMovieDb.changes
## Methods

**getMovieChanges(options, parameter1, parameter2)**


This method allows you to get a list of movie that have been edited, it accepts three parameters, the first one must be an object that could be empty or have the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#changes).

Call the method:

	theMovieDb.changes.getMovieChanges({}, successCB, errorCB);

**getPersonChanges(options, parameter1, parameter2)**

This method allows you to get a list of personas that have been edited, it accepts three parameters, the first one must be an object that could be empty or have the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#changes).

Call the method:

	theMovieDb.changes.getMovieChanges({}, successCB, errorCB);
