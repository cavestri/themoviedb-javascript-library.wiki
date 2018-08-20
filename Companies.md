**getDetails(options, parameter1, parameter2)**

This method allows you to get all of the basic information about a company, it accepts three parameters, the first one must be an object that must have a company id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/companies/get-company-details).

Call the method:

	theMovieDb.companies.getDetails({"id": 5}, successCB, errorCB);


**getAlternativeNames(options, parameter1, parameter2)**

This method allows you to get the alternative names of a company, it accepts three parameters, the first one must be an object that must have a company id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/companies/get-company-alternative-names).

Call the method:

	theMovieDb.companies.getAlternativeNames({"id": 5}, successCB, errorCB);
