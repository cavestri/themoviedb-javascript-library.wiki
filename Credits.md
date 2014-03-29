	theMovieDb.credits
## Methods

**getCredit(options, parameter1, parameter2)**

This method allows you to get the detailed information about a particular credit record, it accepts three parameters, the first one must be an object that must have a collection id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: id (collection id - required) and language (ISO 639-1 code)

Call the method:

	theMovieDb.credits.getCredit({"id": 11}, successCB, errorCB)
