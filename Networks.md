**getById(options, parameter1, parameter2)**

This method allows you to get the basic information about a network, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/networks/get-network-details).

Call the method:

	theMovieDb.networks.getById({"id":49}, successCB, errorCB)

**getAlternativeNames(options, parameter1, parameter2)**

This method allows you to get the alternative names of a network, it accepts three parameters, the first one must be an object that must have a movie id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/networks/get-network-alternative-names).

Call the method:

	theMovieDb.networks.getAlternativeNames({"id":49}, successCB, errorCB)
