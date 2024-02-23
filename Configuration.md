**getConfiguration(parameter1, parameter2)**

This method allows you to get the system wide configuration information, it accepts two parameters that must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/configuration/get-api-configuration).

Call the method: 

	theMovieDb.configurations.getConfiguration(successCB, errorCB)


**getCountries(parameter1, parameter2)**

This method allows you to get the list of countries (ISO 3166-1 tags) for the API methods that support them, it accepts two parameters that must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/configuration/get-countries).

Call the method:

	theMovieDb.configurations.getCountries(successCB, errorCB)


**getJobs(parameter1, parameter2)**

This method allows you to get the list of jobs and departments of TMDb, it accepts two parameters that must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/configuration/get-jobs).

Call the method:

	theMovieDb.configurations.getJobs(successCB, errorCB)


**getLanguages(parameter1, parameter2)**

This method allows you to get the  list of languages (ISO 639-1 tags) for the API methods that support them, it accepts two parameters that must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/configuration/get-languages).

Call the method:

	theMovieDb.configurations.getLanguages(successCB, errorCB)


**getPrimaryTranslations(parameter1, parameter2)**

This method allows you to get the  list of the _officially_ supported translations for the API methods that support them, it accepts two parameters that must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/configuration/get-primary-translations).

Call the method:

	theMovieDb.configurations.getPrimaryTranslations(successCB, errorCB)

**getTimezones(parameter1, parameter2)**

This method allows you to get the list of supported timezones for the API methods that support them, it accepts two parameters that must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/configuration/get-timezones).

Call the method:

	theMovieDb.configurations.getTimezones(successCB, errorCB)