	theMovieDb.companies
## Methods

**getCompany(options, parameter1, parameter2)**

This method allows you to get all of the basic information about a company, it accepts three parameters, the first one must be an object that must have a company id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: id (collection id - required) and append_to_response (Comma separated, any company method)

Call the method:

	theMovieDb.companies.getCompany({"id": 5}, successCB, errorCB);
