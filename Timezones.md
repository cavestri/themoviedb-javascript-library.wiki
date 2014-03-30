**getList(options, parameter1, parameter2)**

This method allows you to get the list of supported timezones for the API methods that support them, it accepts two parameters that must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#timezones).

Call the method:

	theMovieDb.timezones.getList(successCB, errorCB)