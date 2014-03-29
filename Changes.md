	theMovieDb.changes
## Methods

**getMovieChanges(options, parameter1, parameter2)**


This method allows you to get a list of movie that have been edited, it accepts three parameters, the first one must be an object that could be empty or have the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: page (Minimum 1, maximum 1000), start_date (YYYY-MM-DD) and end_date (YYYY-MM-DD)

Call the method:

	theMovieDb.changes.getMovieChanges({}, successCB, errorCB);

**getPersonChanges(options, parameter1, parameter2)**

This method allows you to get a list of personas that have been edited, it accepts three parameters, the first one must be an object that could be empty or have the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: page (Minimum 1, maximum 1000), start_date (YYYY-MM-DD) and end_date (YYYY-MM-DD)

Call the method:

	theMovieDb.changes.getMovieChanges({}, successCB, errorCB);
