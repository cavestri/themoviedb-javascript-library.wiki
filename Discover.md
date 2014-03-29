	theMovieDb.discover
## Methods

**getMovies(options, parameter1, parameter2)**

This method allows you todiscover movies by different types of data like average rating, number of votes, genres and certifications. It accepts three parameters, the first one must be an object that could have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: 

page:	Minimum 1, maximum 1000.

language:	ISO 639-1 code.

sort_by:	Available options are vote_average.desc, vote_average.asc, release_date.desc, release_date.asc, popularity.desc, popularity.asc

include_adult:	Toggle the inclusion of adult titles. Expected value is a boolean, true or false

year:	Filter the results release dates to matches that include this value. Expected value is a year.

primary_release_year:	Filter the results so that only the primary release date year has this value. Expected value is a year.

vote_count.gte:	Only include movies that are equal to, or have a vote count higher than this value. Expected value is an integer.

vote_average.gte:	Only include movies that are equal to, or have a higher average rating than this value. Expected value is a float.

with_genres:	Only include movies with the specified genres. Expected value is an integer (the id of a genre). Multiple values can be specified. Comma separated indicates an 'AND' query, while a pipe (|) separated value indicates an 'OR'.

release_date.gte:	The minimum release to include. Expected format is YYYY-MM-DD.

release_date.lte:	The maximum release to include. Expected format is YYYY-MM-DD.

certification_country:	Only include movies with certifications for a specific country. When this value is specified, 'certification.lte' is required. A ISO 3166-1 is expected.

certification.lte:	Only include movies with this certification and lower. Expected value is a valid certification for the specificed 'certification_country'.

with_companies	Filter movies to include a specific company. Expected value is an integer (the id of a company). They can be comma separated to indicate an 'AND' query.

Call the method:

	theMovieDb.discover.getMovies({}, successCB, errorCB)
